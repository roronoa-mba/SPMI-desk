# 06 — Non-Functional Requirements

> Aspek non-fungsional aplikasi: keamanan, kinerja, ketersediaan, offline support, storage discipline, observability.

---

## 1. Keamanan

### 1.1 Authentication

- **Mekanisme**: Username + password tradisional. Tidak ada SSO/OAuth.
- **Hashing**: PBKDF2-SHA256 dengan minimum 100.000 iterasi dan salt 16 byte (random per user). Format: `pbkdf2$<iterasi>$<salt_hex>$<hash_hex>`.
- **Implementasi**: Web Crypto API native di Cloudflare Workers (tanpa library tambahan).
- **Password policy**:
  - Minimal 8 karakter.
  - Tidak boleh sama dengan password sebelumnya saat ganti.
  - User harus ganti password saat login pertama (`must_change_password = 1`).
- **Throttling**: Maksimum 5 login gagal per username per 15 menit (in-memory KV atau cek `audit_log`). Lebih dari itu, 429 Too Many Requests.

### 1.2 Session

- **Token**: 32 byte random hex (256-bit entropy) via `crypto.getRandomValues`.
- **Storage**: Hanya `SHA-256(token)` disimpan di `sessions.token_hash`. Token plaintext hanya hidup di cookie browser.
- **Cookie attributes**:
  - `HttpOnly`: tidak bisa diakses JavaScript.
  - `Secure`: hanya HTTPS.
  - `SameSite=Lax`: melindungi dari CSRF cross-site sebagian besar kasus.
  - `Path=/`: berlaku untuk seluruh aplikasi.
  - `Max-Age=604800` (7 hari).
- **Rotation**: Tidak otomatis. Token diganti saat password berubah (semua sesi user di-invalidate).
- **Force logout**: Superuser dapat hapus semua sesi user → user harus login ulang.

### 1.3 Authorization

Lihat [docs/03-rbac-matrix.md](03-rbac-matrix.md). Prinsip:

- **Default deny**: Tanpa permission eksplisit, akses ditolak.
- **Defense in depth**: Cek backend selalu (frontend hanya untuk UX).
- **Least privilege**: User mendapat permission minimum yang dibutuhkan untuk tugasnya.
- **Audit on privileged action**: Semua aksi Superuser yang menggunakan kewenangan eksklusif (lock override, state override, reset password) tercatat di `audit_log`.

### 1.4 CSRF Protection

Karena cookie SameSite=Lax dan endpoint sensitif menggunakan POST/PUT/PATCH/DELETE, CSRF cross-site sebagian besar tertolak otomatis. Tambahan:

- Endpoint login hanya menerima `Content-Type: application/json` (bukan form-urlencoded), mempersulit submit lintas-situs naif.
- Origin check di middleware: jika `Origin` header ada dan ≠ origin app, tolak.

### 1.5 XSS Protection

- React secara default escape interpolasi. Hindari `dangerouslySetInnerHTML` kecuali dari Tiptap output yang sudah disanitasi.
- Tiptap content disanitasi saat save dengan whitelist tag/attr (gunakan `dompurify` atau Tiptap's built-in sanitizer).
- Comment & jurnal: simpan sebagai plaintext atau Markdown ringan, render dengan library aman (mis. `react-markdown` dengan whitelist).

### 1.6 SQL Injection

- Drizzle ORM menggunakan prepared statement secara default.
- Tidak ada raw SQL dengan interpolasi string user input.

### 1.7 File Upload Security

- Whitelist MIME type: `image/webp`, `image/jpeg`, `image/png`, `application/pdf`.
- Whitelist extension: `.webp`, `.jpg`, `.jpeg`, `.png`, `.pdf`.
- Size limit: image 500 KB, pdf 2 MB (dicek sebelum presigned URL diberikan).
- Server validasi MIME header pada `confirm` step (HEAD R2).
- Path R2 tidak menggunakan nama file user — gunakan nanoid + slug. Mencegah path traversal.
- File diserve via Worker dengan `Content-Disposition: inline; filename="..."` (sanitized) atau `attachment` untuk download.
- Tidak menyajikan file dari subdomain berbeda → hindari hosting konten berbahaya.

### 1.8 Rate Limiting

| Endpoint | Limit |
|---|---|
| `POST /api/auth/login` | 5 / 15 menit / username + 20 / menit / IP |
| `POST /api/files/presign` | 60 / menit / user |
| `GET /api/notifications/unread-count` | 120 / menit / user (polling 30s = 2/menit; longgar) |
| Default lainnya | 600 / menit / user |

Implementasi: Cloudflare Rate Limiting Rules (gratis) atau Workers KV counter. Untuk skala 5-6 user, tidak prioritas tinggi.

### 1.9 Secret Management

| Secret | Storage |
|---|---|
| `SESSION_SECRET` (untuk additional signing, opsional) | `wrangler secret put` |
| `RESEND_API_KEY` | `wrangler secret put` |
| `INITIAL_SUPERUSER_PASSWORD` | `wrangler secret put` (dipakai sekali saat seed; rotate setelahnya) |

Tidak ada secret di repository atau di environment variable plain text.

### 1.10 Logging Sensitif

- Tidak log password (plaintext maupun hash).
- Tidak log session token plaintext.
- IP address di-log untuk audit, tapi dapat di-anonimisasi (mask 2 octet terakhir) jika diperlukan kepatuhan.

---

## 2. Kinerja

### 2.1 Target Latency

| Operasi | Target p95 |
|---|---|
| Static asset (cached) | < 50 ms |
| API GET (D1 indexed) | < 200 ms |
| API POST/PUT (D1 single transaction) | < 300 ms |
| Login | < 500 ms (PBKDF2 dominasi) |
| File upload presigned generation | < 200 ms |
| File download (kecil <500KB) | < 1 s |
| LED PDF generation (client-side) | < 5 s |

### 2.2 Optimisasi Frontend

- **Code splitting**: Setiap modul (M1-M5) lazy load dengan `React.lazy` + `Suspense`.
- **Asset hashing**: Vite default. Cache 1 tahun.
- **Preload critical**: Font + main CSS via `<link rel="preload">`.
- **Image format**: WebP wajib untuk upload baru. Lazy load gambar dengan `loading="lazy"`.
- **Bundle size target**: First load JS ≤ 300 KB gzipped (excluding heavy modules yang di-lazy load).
- **Heavy modules** (lazy-loaded only when used):
  - React Flow (~120 KB) — hanya di RCA Workspace
  - @react-pdf/renderer (~450 KB) — hanya di LED page
  - Tiptap (~80 KB) — hanya di rich-text input

### 2.3 Optimisasi Backend

- **Indexed queries**: Setiap WHERE dan ORDER BY menggunakan kolom yang ter-index (lihat schema).
- **Batch operations**: Insert ratusan baris menggunakan `db.batch([...])` (D1 mendukung up to 1000 queries per batch dengan limit parameter ~100).
- **Avoid N+1**: Gunakan join atau in-memory map.
- **Prepared statement reuse**: Drizzle handles automatically.
- **Response payload**: Hanya kirim field yang dibutuhkan (jangan SELECT *).

### 2.4 D1 Specific

- Hindari transaksi panjang. Tiap batch sebaiknya selesai dalam < 100 ms.
- Gunakan `READ` query bila operasi tidak perlu konsistensi paling baru.
- Untuk dashboard berat, prefetch + cache di TanStack Query (staleTime 30s).

### 2.5 R2 Specific

- Upload langsung dari browser (presigned PUT) untuk menghindari Worker bandwidth.
- Set `Cache-Control: public, max-age=31536000, immutable` untuk file dengan content-hash di nama.
- Image transformation (jika diperlukan di masa depan) bisa pakai Cloudflare Image Resizing — tidak diaktifkan di Fase 1.

---

## 3. Ketersediaan & Reliabilitas

### 3.1 Uptime Target

- 99.9% per bulan (akumulasi: ~43 menit downtime). Target sebenarnya bergantung pada Cloudflare SLA.

### 3.2 Backup

- **D1 Time Travel**: 30 hari point-in-time recovery, gratis.
- **Backup manual**: Cron weekly export D1 ke R2 sebagai SQL dump (via wrangler command di GitHub Actions).
- **Backup metadata files (R2)**: R2 sudah ter-replikasi di Cloudflare. Untuk extra safety, replikasi mingguan ke bucket `spmi-files-backup` (opsional).

### 3.3 Recovery Procedure

| Skenario | Langkah |
|---|---|
| Data terhapus tidak sengaja | Pulihkan dari D1 Time Travel (CLI) atau dari SQL dump terakhir. |
| Database corruption | Cloudflare D1 menjamin durability; gunakan Time Travel. |
| File R2 hilang | Pulihkan dari backup R2. Jika tidak ada, file tidak dapat dipulihkan; record tetap di D1 dengan status `file_missing`. |
| Aplikasi down | Tidak ada SLA; biasanya pulih dalam <5 menit (Cloudflare scope). |
| Akun superuser dikuasai pihak tidak sah | Cloudflare Pages dashboard → revert ke deployment sebelumnya + force logout via D1 manual delete sessions. |

### 3.4 Health Check & Monitoring

- `GET /api/health` digunakan oleh uptime monitor (mis. UptimeRobot free).
- Cloudflare Workers Analytics dashboard → request count, error rate, p95 latency.
- Custom logging via `console.log` — terlihat di Workers tail (dev) atau Logpush (paid).

---

## 4. Locking & Concurrency

### 4.1 Optimistic Locking

Untuk resource yang sering diedit kolaboratif (RCA, Program), setiap update wajib menyertakan kolom `version`:

```typescript
// Pseudo-code Drizzle
async function updateRca(id: string, expectedVersion: number, payload: Partial<Rca>) {
  const result = await db.update(rcaWorkspace)
    .set({ ...payload, version: sql`version + 1`, updated_at: sql`datetime('now')` })
    .where(and(eq(rcaWorkspace.id, id), eq(rcaWorkspace.version, expectedVersion)));

  if (result.meta.changes === 0) {
    throw new HTTPException(409, { message: 'Versi data sudah berubah, silakan refresh' });
  }
}
```

Frontend menerima error 409 dan menampilkan modal:

> "Data telah diubah oleh pengguna lain. [Refresh dan Lihat Perubahan]"

### 4.2 Soft Lock (UX Hint)

Untuk mencegah dua user mulai edit bersamaan:

```typescript
async function acquireLock(rcaId: string, userId: string): Promise<LockResult> {
  const now = new Date();
  const ttl = 120; // 120 detik
  const lockUntil = new Date(now.getTime() + ttl * 1000);

  const current = await db.select().from(rcaWorkspace).where(eq(rcaWorkspace.id, rcaId)).get();

  // Lock kosong atau sudah expired
  if (!current.locked_until || new Date(current.locked_until) < now) {
    await db.update(rcaWorkspace).set({
      locked_by: userId,
      locked_at: now.toISOString(),
      locked_until: lockUntil.toISOString(),
    }).where(eq(rcaWorkspace.id, rcaId));
    return { acquired: true };
  }

  // Lock aktif milik user yang sama → renew
  if (current.locked_by === userId) {
    await db.update(rcaWorkspace).set({
      locked_until: lockUntil.toISOString(),
    }).where(eq(rcaWorkspace.id, rcaId));
    return { acquired: true };
  }

  // Lock aktif milik user lain
  return {
    acquired: false,
    locked_by_name: '...',
    locked_until: current.locked_until,
  };
}
```

Frontend:
- Saat user buka editor, panggil `/lock`. Jika gagal → tampilkan banner.
- Heartbeat: setiap 60 detik panggil `/lock` lagi (renew).
- Saat user tutup tab atau klik "Selesai" → panggil `/unlock`.
- Jika user crash, lock auto-expire setelah 120 detik.

### 4.3 Override (Superuser)

Superuser dapat memaksa lepas lock user lain:
- UI menampilkan tombol "Override Lock" dengan konfirmasi.
- Aksi tercatat di `audit_log` action `lock_override`.

---

## 5. Offline Support (PWA)

### 5.1 Strategi: Offline-Capable

Aplikasi tetap mengasumsikan online sebagai default. Offline support adalah bonus untuk situasi internet sementara putus.

### 5.2 App Shell Cache

- `vite-plugin-pwa` dengan strategi `generateSW` (Workbox).
- Precache: semua assets dengan content-hash (HTML, JS, CSS, fonts).
- Strategi: `NetworkFirst` untuk HTML, `CacheFirst` untuk static assets.

### 5.3 Data Cache

- TanStack Query dengan `persistQueryClient` plugin.
- Storage: IndexedDB via `idb-keyval` adapter.
- Persisted queries: dashboard, capaian, daftar program, kanban (data yang sering dibaca).
- Tidak persist: data sensitif (jawaban refleksi individu user lain), audit log.

### 5.4 Mutation Queue

- `networkMode: 'offlineFirst'` di TanStack Query.
- Mutations yang gagal karena offline masuk paused state.
- Saat `online` event detected → resume otomatis.
- UI menampilkan badge "🟡 [3] perubahan menunggu sinkronisasi".

### 5.5 File Upload Offline

- Saat offline, file disimpan di IndexedDB sebagai Blob + metadata.
- Background sync via Service Worker (jika didukung browser):
  - Queue di IndexedDB.
  - SW bangun saat browser online → drain queue dengan presigned URL flow.
- UI: Foto tampil dengan badge "Menunggu unggah".

### 5.6 Konflik Resolusi

- Update offline yang konflik dengan versi server saat sync → tampilkan modal "Versi server berbeda. Pilih: [Pakai Versi Saya] [Pakai Versi Server] [Gabungkan Manual]".

### 5.7 Network Status

- Tampilkan indicator di header:
  - 🟢 Online — semua tersinkronisasi
  - 🟡 Syncing — ada antrian
  - 🔴 Offline — bekerja dengan cache

### 5.8 Update PWA

- Service worker auto-update.
- UI tampilkan toast "Versi baru tersedia. [Reload]" saat ada update.

---

## 6. Storage Discipline

### 6.1 Image Compression

Sebelum upload:
- Resize: max width/height 1280px (preserve aspect ratio).
- Format: WebP (fallback JPEG untuk Safari lama via flag).
- Quality: 0.8.
- Library: `browser-image-compression` (~25 KB gzipped).
- Hasil rata-rata: 200-400 KB per foto.

### 6.2 PDF Constraints

- Max 2 MB per file.
- Tidak ada server-side compression (jika perlu, user kompres sendiri).

### 6.3 Retention Policy

- File `attachments.deleted_at NOT NULL`: cron weekly purge dari R2.
- Audit log lebih dari 2 tahun: arsipkan ke R2 (JSON kompresi gzip), hapus dari D1.
- Notifikasi `is_read = 1` lebih dari 90 hari: hapus.
- Sessions expired: lazy cleanup pada insert + cron weekly.

### 6.4 Estimasi Total

| Periode | D1 size | R2 size |
|---|---|---|
| 1 siklus | ~5 MB | ~500 MB |
| 5 siklus (5 tahun) | ~25 MB | ~2.5 GB |
| Free tier limit | 5 GB | 10 GB |

Free tier mendukung > 20 tahun operasi.

---

## 7. Notifikasi

### 7.1 In-App

- Tabel `notifications` di D1.
- Frontend polling `GET /api/notifications/unread-count` setiap 30 detik (configurable di `app_config`).
- Saat count berubah, fetch full list.
- Bell icon di header dengan badge count.

### 7.2 Email (Opsional)

- Provider: Resend (free tier 3000/bulan, 100/hari).
- Trigger: hanya untuk event kritis (approval, assignment).
- Template: HTML sederhana (tabel inline-style).
- Field `users.email` opsional. Jika kosong → skip email.
- Setiap email mengandung unsubscribe link (opsional, implementasi Fase 6).

### 7.3 Push Notifikasi

Tidak diimplementasikan. Beralih ke Fase masa depan jika dibutuhkan (memerlukan VAPID key, backend untuk push, dan service worker handler).

---

## 8. Mobile Friendliness

### 8.1 Breakpoint Design

- Mobile-first. Tailwind breakpoints standar (`sm`, `md`, `lg`, `xl`).
- Modul 3 (Dokumentasi & Bukti) dioptimasi khusus untuk HP (form besar, tombol mudah dijangkau jempol).
- Modul lain responsive tapi UX optimal di tablet/desktop.

### 8.2 Touch Targets

- Minimum 44x44 px (WCAG AAA).
- Jarak antar tombol minimal 8 px.

### 8.3 Capture Foto

- `<input type="file" accept="image/*" capture="environment">` untuk akses kamera belakang.
- Preview thumbnail sebelum confirm upload.

### 8.4 Test Devices

- Target browser: Chrome, Edge, Safari (iOS 15+), Firefox.
- Layar minimum: 360 px width.

---

## 9. Internasionalisasi & Lokalisasi

- Bahasa default: Bahasa Indonesia.
- Tidak ada multibahasa di Fase 1-6. Struktur kode tetap memungkinkan ekstensi (i18next setup ringan).
- Format tanggal: `DD MMMM YYYY` (mis. "12 September 2025") di tampilan, ISO 8601 di backend.
- Format mata uang: `Rp 1.234.567` (Intl.NumberFormat 'id-ID').
- Time zone: Asia/Jakarta (WIB) untuk display. Backend simpan UTC.

---

## 10. Aksesibilitas

- Target: WCAG 2.1 Level AA.
- Komponen shadcn/ui dasar pada Radix UI yang accessible.
- Semua input form punya label.
- Kontras warna minimum 4.5:1 untuk text.
- Status warna (merah/kuning/hijau) selalu disertai label teks (tidak hanya warna untuk informasi).
- Keyboard navigation: tab order logis, focus visible.
- ARIA: gunakan landmark (`<main>`, `<nav>`), live region untuk notifikasi.

---

## 11. Browser Compatibility

| Browser | Minimum Version |
|---|---|
| Chrome | 100+ |
| Edge | 100+ |
| Safari | 15+ (iOS 15+, macOS 12+) |
| Firefox | 100+ |

**Tidak didukung**: Internet Explorer, Opera Mini, browser proxy (mis. UC Browser legacy).

---

## 12. Observability

### 12.1 Logging

- `console.log` untuk Workers (terlihat di Wrangler tail).
- Format: JSON terstruktur (mis. `{"level":"info","msg":"login","userId":"..."}`).
- Tidak log informasi sensitif (password, token, jawaban refleksi).

### 12.2 Error Tracking

- Frontend: Console error log + opsional Sentry free tier (Fase 6).
- Backend: Workers Logs (built-in) atau Logpush ke R2 (paid).

### 12.3 Metrics

- Cloudflare Analytics: built-in (request count, status code, latency).
- Custom metrics via Workers Analytics Engine (free 10M data points/bulan).

### 12.4 Audit Trail

Tabel `audit_log` mencatat:
- Login success/failed
- Logout
- User CRUD oleh Superuser
- Approval/rejection setiap modul
- Lock acquire/release/override
- File upload/delete
- Publish/unpublish praktik baik

Retensi: 2 tahun.

---

## 13. Maintenance

### 13.1 Migrations

- Drizzle Kit untuk generate SQL migration.
- Apply via wrangler dalam GitHub Actions setelah review PR.
- Down migration tidak otomatis; rollback via Time Travel jika perlu.

### 13.2 Versioning

- Semantic versioning untuk aplikasi: `MAJOR.MINOR.PATCH`.
- Endpoint `GET /api/health` mengembalikan versi (dari env / build-time).
- Frontend menampilkan versi di footer admin.

### 13.3 Dependency Update

- Renovate atau Dependabot untuk auto PR update.
- Pin major version di `package.json` (mis. `"^19.0.0"` untuk React 19).
- Critical security patches: apply segera (manual review).

---

## 14. Compliance & Privacy

- Data dimiliki sekolah; tidak dibagi ke pihak ketiga.
- Tidak ada tracking analytics pihak ketiga (Google Analytics, FB Pixel, dll.) di Fase 1-6.
- Cookie hanya satu (session). Tidak butuh cookie consent banner kompleks.
- Data jawaban refleksi individu di-anonim default (lihat RBAC).
- File yang dihapus user secara logis tetap di R2 hingga cron purge (max 7 hari).
