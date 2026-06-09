# 07 — Task Breakdown (Detail Implementasi)

> Daftar task granular per fase pengembangan. Setiap task berisi: deskripsi, file/area yang terlibat, kriteria selesai (Definition of Done), dan estimasi kompleksitas (S/M/L).

**Skala kompleksitas:**

- **S** (Small): < 2 jam fokus. Pekerjaan rutin, sedikit risiko.
- **M** (Medium): 2-6 jam fokus. Memerlukan desain ringan, integrasi.
- **L** (Large): > 6 jam fokus. Kompleks, risiko teknis, butuh testing menyeluruh.

---

## Fase 0 — Setup Project & Fondasi

### 0.1 Inisialisasi Workspace (S)

**Tujuan**: Setup struktur monorepo dasar.

**Langkah**:
- Buat `package.json` root dengan `pnpm-workspace.yaml`.
- Buat `apps/web`, `apps/api`, `packages/shared`.
- Buat `tsconfig.base.json` dengan path alias (`@shared/*`, `@web/*`, `@api/*`).
- Buat `.gitignore` (node_modules, dist, .wrangler, .DS_Store, .env*).
- Tambah `.editorconfig`, `.prettierrc`, `eslint.config.js`.

**Definition of Done**:
- `pnpm install` dari root sukses.
- `pnpm -r run typecheck` lolos di setiap workspace.

### 0.2 Setup Cloudflare Pages + Workers (M)

**Tujuan**: Project Cloudflare siap dengan binding D1 dan R2.

**Langkah**:
- Login wrangler: `wrangler login`.
- Buat D1 database production & preview: `wrangler d1 create spmi-prod`, `spmi-preview`.
- Buat R2 bucket: `wrangler r2 bucket create spmi-files`, `spmi-files-preview`.
- Setup `wrangler.toml` dengan binding `DB`, `FILES`.
- Buat Pages project di Cloudflare dashboard, hubungkan dengan repo GitHub.
- Set environment variable & secrets: `INITIAL_SUPERUSER_USERNAME`, `INITIAL_SUPERUSER_PASSWORD`, `RESEND_API_KEY`, `SESSION_SECRET`.

**Definition of Done**:
- `wrangler dev` jalan tanpa error di local.
- Deploy preview dari branch berhasil.

### 0.3 Setup Vite + React + Tailwind + shadcn/ui (M)

**Tujuan**: Frontend boilerplate React siap.

**Langkah** (di `apps/web`):
- `pnpm create vite . --template react-ts`.
- Install Tailwind v4: `pnpm add -D tailwindcss @tailwindcss/vite`.
- Setup `vite.config.ts`: alias path, Tailwind plugin, PWA plugin (vite-plugin-pwa).
- Init shadcn/ui: `pnpm dlx shadcn@latest init`.
- Tambah komponen dasar: `Button`, `Input`, `Card`, `Dialog`, `Toast`, `DropdownMenu`, `Tabs`, `Badge`, `Form` (RHF integration).
- Setup `lucide-react` untuk icon.
- Buat `App.tsx` dengan routing dasar React Router v7 (`/login`, `/`).

**Definition of Done**:
- `pnpm dev` jalan, halaman default tampil dengan Tailwind aktif.
- Komponen shadcn dapat dirender.

### 0.4 Setup Hono + Drizzle ORM (M)

**Tujuan**: Backend boilerplate siap.

**Langkah** (di `apps/api`):
- `pnpm add hono drizzle-orm zod nanoid`.
- `pnpm add -D drizzle-kit @cloudflare/workers-types wrangler`.
- Buat `src/index.ts` dengan Hono app, route `/api/health`.
- Buat `src/db/schema.ts` (placeholder, akan diisi di task 0.6).
- Setup `drizzle.config.ts` dengan dialect SQLite.
- Konfigurasi `tsconfig.json` untuk Workers.

**Definition of Done**:
- `wrangler dev` melayani `/api/health` dengan response 200.

### 0.5 Setup Shared Schemas (Zod) (S)

**Tujuan**: Validasi konsisten frontend-backend.

**Langkah** (di `packages/shared`):
- Buat `src/schemas/` per modul (auth, user, identifikasi, refleksi, benahi, monev, berbagi).
- Buat `src/constants/` (roles, permissions, indikator master, modal aset, status enum).
- Export dari `src/index.ts`.

**Definition of Done**:
- Frontend & backend dapat import dari `@shared/*` tanpa duplikasi.

### 0.6 Database Schema & Migrasi Awal (L)

**Tujuan**: Implementasi skema lengkap dari `docs/02-database-schema.md`.

**Langkah**:
- Tulis schema Drizzle TypeScript di `apps/api/src/db/schema.ts` untuk semua tabel.
- Generate migrasi: `pnpm drizzle-kit generate`.
- Review SQL output di `migrations/0000_init.sql`.
- Apply migrasi local: `wrangler d1 migrations apply spmi-prod --local`.
- Apply migrasi remote (preview): `wrangler d1 migrations apply spmi-preview`.
- Verifikasi dengan `wrangler d1 execute spmi-preview --command "SELECT name FROM sqlite_master"`.

**Definition of Done**:
- Semua tabel terbuat sesuai schema.
- Index terbuat.
- CHECK constraints aktif.

### 0.7 Seed Data Awal (M)

**Tujuan**: Data master & superuser pertama.

**Langkah**:
- Tulis `apps/api/src/db/seed.ts` yang:
  - Insert 6 indikator master (A1-A6).
  - Insert 8 baris di `app_config` (threshold, lock TTL, dst.).
  - Insert 1 user superuser dengan password dari env `INITIAL_SUPERUSER_PASSWORD`, `must_change_password = 1`.
- Jalankan via wrangler: `wrangler d1 execute spmi-prod --file=seed.sql`.
- Idempotent: gunakan `INSERT OR IGNORE`.

**Definition of Done**:
- Login pertama dengan akun superuser berhasil.
- Endpoint `GET /api/meta/indikator` mengembalikan 6 indikator.

### 0.8 Implementasi Custom Auth (L)

**Tujuan**: Login, logout, session, change password.

**Langkah**:
- `apps/api/src/lib/crypto.ts`: fungsi `hashPassword(password): string`, `verifyPassword(password, hash): boolean` menggunakan Web Crypto PBKDF2.
- `apps/api/src/lib/session.ts`: `createSession(userId): {token, sessionId}`, `verifySession(token): User | null`, `deleteSession(sessionId)`.
- `apps/api/src/middleware/auth.ts`: middleware Hono yang verify cookie session dan set `c.var.user`.
- `apps/api/src/routes/auth.ts`: `POST /login`, `POST /logout`, `GET /me`, `POST /change-password`.
- Rate limiting login (count per username per 15 menit, simpan di KV atau gunakan audit log query).

**Definition of Done**:
- Login dengan superuser sukses, set cookie.
- `GET /api/auth/me` mengembalikan user info.
- `POST /api/auth/logout` hapus session.
- Wrong password → 401, audit log entry.
- Setelah ganti password, all sessions invalidated.

### 0.9 Middleware RBAC (M)

**Tujuan**: Enforce permission per endpoint.

**Langkah**:
- `packages/shared/src/constants/permissions.ts`: matriks lengkap.
- `apps/api/src/middleware/rbac.ts`: `requirePermission(perm)` middleware. Superuser short-circuit.
- Test unit: setiap role × setiap permission → expected boolean.

**Definition of Done**:
- Endpoint tanpa permission → 403.
- Superuser dapat akses semua.
- Test passing.

### 0.10 Frontend Auth Flow (M)

**Tujuan**: Halaman login + AuthContext.

**Langkah** (di `apps/web`):
- Buat `src/lib/api.ts`: fetch wrapper dengan credentials, error handling, retry pada 401 (redirect login).
- `src/modules/auth/AuthContext.tsx`: provider dengan `user`, `login(username, password)`, `logout()`, `loading`.
- `src/modules/auth/LoginPage.tsx`: form RHF + Zod, error display.
- `src/modules/auth/ChangePasswordPage.tsx`: untuk first-login & manual.
- Route guard: `<ProtectedRoute>` redirect ke `/login` jika tidak ada user.
- Force redirect ke `/change-password` jika `must_change_password = 1`.

**Definition of Done**:
- User dapat login → dashboard.
- Logout → kembali ke login.
- Invalid credential → error message muncul.
- Force change password berfungsi.

### 0.11 Layout & Navigasi Dasar (M)

**Tujuan**: Sidebar + header berdasarkan role.

**Langkah**:
- `src/components/layout/AppLayout.tsx`: shell dengan sidebar + header.
- `src/components/layout/Sidebar.tsx`: menu dinamis berdasarkan role + state modul.
  - Item disabled jika modul sebelumnya belum approved (kecuali superuser).
- `src/components/layout/Header.tsx`: search, notif bell, user menu (profil, ubah password, logout).
- Hook `useCan()` untuk show/hide tombol berdasarkan permission.

**Definition of Done**:
- Sidebar menu sesuai role (kepala_sekolah tidak lihat menu admin).
- Modul terkunci visual (icon gembok) jika belum unlock.
- Superuser melihat semua menu.

### 0.12 Halaman Manajemen User (Superuser) (L)

**Tujuan**: CRUD user.

**Backend**:
- Route `/api/admin/users` (list, create, get, patch, reset-password, force-logout, sessions).
- Audit log untuk setiap aksi.

**Frontend**:
- `src/modules/admin/UsersPage.tsx`: tabel user dengan filter, actions menu.
- Form create user (modal): username, name, email, role, jabatan, initial_password.
- Form edit user.
- Confirm dialog untuk reset password & force logout.
- Audit log timeline (opsional Fase 0, dapat dipindah ke Fase 6).

**Definition of Done**:
- Superuser bisa create, edit, deactivate, reset password user.
- User non-superuser tidak bisa akses halaman.
- Setiap aksi tercatat di audit_log.

### 0.13 Halaman School Info (M)

**Tujuan**: Setup & edit info sekolah.

**Backend**:
- Route `/api/school-info` (GET, PUT).
- Upload SK TPMPS via flow files.

**Frontend**:
- `src/modules/admin/SchoolInfoPage.tsx`: form edit dengan field NPSN, nama, alamat, jenjang, dst.
- Upload SK TPMPS dengan validasi PDF max 2MB.

**Definition of Done**:
- Data sekolah ter-save.
- SK terupload, URL tersimpan.
- Modul operasional terkunci jika SK belum diupload (cek di middleware modul).

### 0.14 Halaman Manajemen Siklus (L)

**Tujuan**: CRUD siklus + activate.

**Backend**:
- Route `/api/admin/siklus` (list, create, activate, close).
- Logic activate: set siklus lain inactive + status selesai, bootstrap 6 baris capaian_indikator (skor_tahun_lalu dari siklus sebelumnya), kirim notifikasi.
- Logic close: set status selesai.

**Frontend**:
- `src/modules/admin/SiklusPage.tsx`: list siklus dengan badge status, tombol aktivate/close.
- Form create siklus (tahun_ajaran format YYYY/YYYY).

**Definition of Done**:
- Hanya 1 siklus aktif pada satu waktu (DB constraint enforced).
- Capaian indikator otomatis dibuat untuk siklus baru.
- Skor tahun lalu otomatis ter-fill dari siklus sebelumnya.

### 0.15 Setup Files Service (R2 Presigned URL) (L)

**Tujuan**: Foundation untuk semua upload.

**Backend**:
- `apps/api/src/lib/r2.ts`: helper generate presigned URL via R2 binding (gunakan `aws4fetch` atau S3 SDK kompatibel R2).
- Route `/api/files/presign` (validasi MIME, size, permission).
- Route `/api/files/confirm` (HEAD R2, insert ke attachments).
- Route `/api/files/:id` (stream dari R2 dengan permission check).
- Route `/api/files/:id/url` (presigned download URL pendek).

**Frontend**:
- `src/lib/upload.ts`: function `uploadFile(file, moduleType, refId)` yang handle compress + presign + PUT + confirm.
- `src/lib/imageCompress.ts`: wrapper `browser-image-compression`.

**Definition of Done**:
- Upload foto dari frontend masuk ke R2.
- Metadata di D1 ter-update.
- Permission check: user tidak boleh upload ke ref_id yang bukan miliknya.

### 0.16 Notifikasi In-App (M)

**Tujuan**: Bell icon + polling.

**Backend**:
- Route `/api/notifications` (list, unread-count, read, read-all, delete).
- Service `createNotification(userId, type, ...)` dipakai trigger di service lain.

**Frontend**:
- `src/modules/notifications/NotificationBell.tsx`: polling unread-count tiap 30 detik.
- Dropdown list notifikasi dengan link ke modul terkait.

**Definition of Done**:
- Badge count update otomatis.
- Klik notifikasi → mark as read + navigate.

### 0.17 Setup PWA + Service Worker (M)

**Tujuan**: Aplikasi installable + app shell offline.

**Langkah**:
- Konfigurasi `vite-plugin-pwa` dengan strategi `generateSW`.
- Manifest: nama, icon (192, 512), background color, display standalone.
- Workbox runtime caching: NetworkFirst untuk HTML, CacheFirst untuk assets.
- TanStack Query persister setup (`@tanstack/query-async-storage-persister` + `idb-keyval`).

**Definition of Done**:
- Lighthouse PWA audit lulus (installable).
- Buka aplikasi tanpa internet → app shell tampil + data cache terbaca.

### 0.18 CI/CD GitHub Actions (M)

**Tujuan**: Automasi deploy.

**Langkah**:
- `.github/workflows/preview.yml`: trigger PR → migrate D1 preview, trigger Pages preview.
- `.github/workflows/production.yml`: trigger merge main → migrate D1 prod (manual approval), Pages auto-deploy.
- Test workflow: typecheck, lint, build.
- Secret: `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`.

**Definition of Done**:
- PR otomatis cek typecheck + build.
- Merge ke main otomatis deploy ke production.
- Migration di-apply di environment yang sesuai.

---

## Fase 1 — Modul 1: Identifikasi

### 1.1 Backend: Endpoint Capaian (M)

**Tujuan**: CRUD capaian + auto-calc delta dan warna.

**Langkah**:
- `routes/identifikasi.ts`: GET capaian, PUT capaian/:id, POST prioritas, GET lampiran, POST submit, POST approve.
- Service `identifikasiService.ts`:
  - `getCapaian(siklusId)`: join dengan indikator_master.
  - `updateCapaian(id, payload)`: hitung delta + status_warna dari `app_config`.
  - `setPrioritas(siklusId, list)`: validasi 1-3, transaksi reset + set.
  - `submitForApproval(siklusId)`: pre-check + update status.
  - `approveOrReject(siklusId, decision, catatan)`: update status + notif.

**Definition of Done**:
- Update skor → delta otomatis dihitung.
- Set prioritas urutan 1-3 valid.
- Submit pre-check pass.
- Notifikasi terkirim.

### 1.2 Backend: Lampiran Rapor (S)

**Tujuan**: Manage lampiran R2.

**Langkah**:
- Route `GET /api/identifikasi/lampiran?siklus_id=`.
- Upload via `/api/files/presign` dengan `module_type='rapor_lampiran'`, `module_ref_id=siklus_id`.

**Definition of Done**:
- Upload PDF/image lampiran berhasil.
- List lampiran tampil.

### 1.3 Frontend: Halaman Capaian (M)

**Langkah**:
- `src/modules/identifikasi/CapaianPage.tsx`: tabel dengan 6 baris, edit per row via modal.
- Komponen `CapaianRow` dengan status warna, delta visualisasi.
- Form `EditCapaianDialog` dengan RHF + Zod.

**Definition of Done**:
- Tabel render benar.
- Edit modal save sukses.
- Status warna terupdate visual.

### 1.4 Frontend: Halaman Pilih Prioritas (S)

**Langkah**:
- `PrioritasPage.tsx`: list 6 indikator dengan checkbox + ranking otomatis.
- Validasi minimal 1, maksimal 3.

**Definition of Done**:
- Pilih dan simpan prioritas berhasil.
- Indikator non-prioritas otomatis ter-unset.

### 1.5 Frontend: Halaman Lampiran Rapor (S)

**Langkah**:
- `LampiranRaporPage.tsx`: dropzone upload + list file dengan thumbnail.
- Hapus file dengan konfirmasi.

**Definition of Done**:
- Upload + list + delete berfungsi.

### 1.6 Frontend: Submit & Approval Flow (M)

**Langkah**:
- Tombol "Submit untuk Persetujuan" di header CapaianPage (untuk TPMPS+SU).
- Banner status di setiap halaman M1: "● Menunggu persetujuan" / "✅ Disetujui" / "✗ Ditolak: [catatan]".
- Halaman approval untuk Kepala Sekolah: diff pre-submit vs current, tombol Approve / Reject + catatan.

**Definition of Done**:
- Submit → KepSek dapat notifikasi.
- KepSek approve → M2 unlock di sidebar.
- KepSek reject → TPMPS bisa edit ulang.

### 1.7 Frontend: Komentar (M)

**Langkah**:
- Komponen reusable `CommentThread` (polymorphic, props `moduleType`, `moduleRefId`).
- Tampilkan di footer halaman M1.

**Definition of Done**:
- Komentar threaded berfungsi.
- Notifikasi ke author resource.

---

## Fase 2 — Modul 2: Refleksi

### 2.1 Backend: Refleksi Period CRUD (M)

**Langkah**:
- `routes/refleksi.ts`: period CRUD + open/close.
- Service: `openPeriod()` trigger notifikasi ke semua guru.
- Validasi: tidak bisa edit period setelah opened (kecuali tutup dulu).

**Definition of Done**:
- TPMPS bisa create, edit, open, close period.
- Notifikasi terkirim saat open.

### 2.2 Backend: Refleksi Individu (S)

**Langkah**:
- `POST /api/refleksi/period/:id/jawaban`: upsert jawaban.
- `GET .../jawaban-saya`: own jawaban.
- `GET .../agregat`: list semua jawaban (anonim default).

**Definition of Done**:
- Guru bisa submit & edit jawaban selama open.
- Setelah close, terkunci.
- Agregat tampil dengan opsi anonim/identifikasi.

### 2.3 Backend: RCA Workspace (L)

**Langkah**:
- CRUD RCA + lock/unlock.
- Validasi `data_json` per metode (Zod schemas).
- Optimistic locking (version + If-Match).
- Submit (`refleksi_status`) + approve.

**Definition of Done**:
- Insert/update RCA dengan version sukses.
- Conflict version → 409.
- Lock acquire/release/expire/override sesuai spec.

### 2.4 Frontend: Halaman Period List (S)

**Langkah**:
- `RefleksiPeriodPage.tsx`: list period + status + statistik isi.
- Form create period dengan dynamic question builder.

**Definition of Done**:
- TPMPS dapat create + open/close period.

### 2.5 Frontend: Form Lembar Refleksi Individu (M)

**Langkah**:
- `LembarRefleksiSayaPage.tsx`: render pertanyaan dinamis dari `pertanyaan_json`.
- Save draft otomatis (debounce 2 detik).
- Submit final.

**Definition of Done**:
- Guru dapat fill + edit + submit.
- Auto-save bekerja.

### 2.6 Frontend: Halaman Agregat (M)

**Langkah**:
- `AgregatRefleksiPage.tsx`: per pertanyaan, list jawaban dengan anonim/identifikasi toggle.
- Statistik: total responses / target.

**Definition of Done**:
- TPMPS, KepSek, Pengawas dapat lihat agregat.
- Toggle anonim/identifikasi (hanya TPMPS+SU) berfungsi.

### 2.7 Frontend: RCA Method Picker (S)

**Langkah**:
- `RcaWorkspaceListPage.tsx`: list per indikator prioritas.
- Klik "Mulai" → modal pilih metode → navigate ke editor.

**Definition of Done**:
- User memilih metode → editor sesuai terbuka.

### 2.8 Frontend: 5 Whys Editor (S)

**Langkah**:
- `FiveWhysEditor.tsx`: form 5 textarea berundak + akar masalah + cerita data.
- Save dengan version check.

**Definition of Done**:
- Input 5 levels berfungsi.
- Save sukses dengan version increment.

### 2.9 Frontend: Fishbone Editor (L)

**Langkah**:
- Install `@xyflow/react`.
- `FishboneEditor.tsx`: layout custom dengan 4 cabang (Manusia, Metode, Material, Lingkungan).
- Add node penyebab di tiap cabang via popover.
- Toggle node sebagai akar masalah terpilih.
- Save state ke `data_json`.

**Definition of Done**:
- 4 cabang preset.
- Tambah/edit/hapus node penyebab.
- Mark akar masalah.
- Save & reload mempertahankan struktur.

### 2.10 Frontend: Pohon Masalah Editor (L)

**Langkah**:
- `PohonMasalahEditor.tsx`: layout dengan React Flow, 3 level (daun, batang, akar).
- Add/remove node per level.

**Definition of Done**:
- 3 level dengan add/remove node.
- Save & reload mempertahankan struktur.

### 2.11 Frontend: Locking UI (M)

**Langkah**:
- `useLock(rcaId)` hook: panggil `/lock` saat mount, heartbeat 60s, `/unlock` saat unmount.
- `LockBanner` component: tampil "Sedang diedit oleh [Nama], terakhir [X] detik lalu". Tombol "Refresh" / "Override" (superuser only).

**Definition of Done**:
- Buka editor sebagai user A → lock acquired.
- User B buka → lihat banner.
- User A close tab → lock auto-expire 120s.
- Superuser override → audit log.

### 2.12 Frontend: Submit & Approval Refleksi (S)

Sama pola dengan Fase 1.6.

---

## Fase 3 — Modul 3: Benahi

### 3.1 Backend: Program CRUD + SMART Validation (L)

**Langkah**:
- Route `/api/benahi/program` lengkap.
- Service: validasi SMART (Zod), routing budget vs aset.
- Optimistic lock + soft lock seperti RCA.

**Definition of Done**:
- Create/update program dengan validasi SMART.
- Routing RKT/ARKAS sesuai checkbox.
- Aset wajib jika RKT, budget wajib jika ARKAS.

### 3.2 Backend: Kegiatan & Kanban (M)

**Langkah**:
- Route `/kegiatan` CRUD + move.
- Permission check: Guru hanya boleh move kartu sendiri.

**Definition of Done**:
- TPMPS bisa CRUD + assign.
- Guru bisa move own task.
- Move ke Done set `completed_at`.

### 3.3 Backend: Dokumentasi (S)

**Langkah**:
- Route `/dokumentasi` CRUD.
- File upload via files service dengan `module_type='kegiatan'` atau `'dokumentasi'`.

**Definition of Done**:
- Tulis jurnal, upload foto bukti.

### 3.4 Frontend: List Program (M)

**Langkah**:
- `ProgramListPage.tsx`: card per program dengan filter (RKT/ARKAS, indikator).
- Progress bar dari kegiatan.

**Definition of Done**:
- List + filter berfungsi.

### 3.5 Frontend: Form Program SMART (L)

**Langkah**:
- `ProgramFormPage.tsx`: form panjang dengan section S, M, A, R, T + routing + aset.
- Dropdown RCA workspace untuk link akar masalah.
- Dynamic field untuk aset (multiple) atau budget detail.
- Locking UI seperti RCA.

**Definition of Done**:
- Form bisa create + edit dengan validasi konsisten.
- Lock UX bekerja.

### 3.6 Frontend: Kanban Board (L)

**Langkah**:
- Install `@dnd-kit/core` + `@dnd-kit/sortable`.
- `KanbanBoard.tsx`: 3 kolom dengan drag & drop.
- Kartu dengan info ringkas + click → detail.
- Permission check di drag handler (Guru hanya kartu sendiri).

**Definition of Done**:
- Drag & drop antar kolom.
- Optimistic UI update + rollback on error.

### 3.7 Frontend: Detail Kegiatan + Dokumentasi (M)

**Langkah**:
- `KegiatanDetailPage.tsx`: detail kegiatan + form jurnal + upload foto.
- Mobile-first design.

**Definition of Done**:
- Tambah jurnal, upload foto via mobile berfungsi mulus.
- Foto compress sebelum upload.

### 3.8 Frontend: Submit & Approval Benahi (S)

Sama pola dengan modul lain.

---

## Fase 4 — Modul 4: Monev

### 4.1 Backend: Generate Instrumen (M)

**Langkah**:
- Service `generateInstrumen(siklusId)`: untuk setiap program, insert `monev_instrumen` + 16 `monev_item` template.
- Idempotent.

**Definition of Done**:
- Klik generate → instrumen lengkap untuk semua program.
- Run kedua kali tidak duplikat.

### 4.2 Backend: Monev Item Update + Auto-Calc Skor (M)

**Langkah**:
- `PATCH /api/monev/item/:id`: update skor, recalc avg per aspek di `monev_summary`.
- `GET /api/monev/dashboard`: agregasi target vs capaian (kanban + skor CIPP).

**Definition of Done**:
- Update skor → summary terupdate.
- Dashboard aggregation akurat.

### 4.3 Backend: Summary + Approval (S)

**Langkah**:
- `PUT /api/monev/summary`: hambatan + rekomendasi.
- Submit + approve.

**Definition of Done**:
- Submit valid jika hambatan + rekomendasi terisi.

### 4.4 Frontend: Halaman Instrumen (M)

**Langkah**:
- `MonevInstrumenPage.tsx`: list instrumen per program.
- `InstrumenDetailPage.tsx`: 16 pertanyaan grouped by CIPP, slider/radio 1-4 + catatan.

**Definition of Done**:
- Isi semua skor, save berkala (debounce).

### 4.5 Frontend: Dashboard Target vs Capaian (M)

**Langkah**:
- `DashboardMonevPage.tsx`: agregat keseluruhan + per program.
- Recharts untuk progress bar dan radar chart CIPP.

**Definition of Done**:
- Dashboard render akurat dari data backend.

### 4.6 Frontend: Form Hambatan + Rekomendasi (S)

**Langkah**:
- `SummaryMonevPage.tsx`: 2 textarea + submit.

**Definition of Done**:
- Submit valid + approval flow.

---

## Fase 5 — Modul 5: Berbagi

### 5.1 Backend: Endpoint LED Data (M)

**Langkah**:
- `GET /api/berbagi/led/data?siklus_id=`: bundle dari M1-M4 + praktik baik.
- Format JSON terstruktur untuk dirender PDF di client.

**Definition of Done**:
- Endpoint mengembalikan data lengkap dalam < 500 ms.

### 5.2 Backend: Praktik Baik CRUD (M)

**Langkah**:
- Route `/api/berbagi/praktik-baik` lengkap (CRUD, publish/unpublish, apresiasi, auto-fill).
- Service auto-fill: tarik dari M1, M2, M3, M4 berdasarkan `program_id`.

**Definition of Done**:
- CRUD + publish + apresiasi (idempotent toggle).
- Auto-fill suggestion sensible.

### 5.3 Frontend: LED Page + PDF Generator (L)

**Langkah**:
- `LedPage.tsx`: pre-check status M1-M4, tombol "Unduh LED PDF".
- `LedDocument.tsx` (komponen @react-pdf/renderer):
  - 9 bagian sesuai spec.
  - Logo sekolah dari R2 (preload).
  - Tabel, daftar bullet, foto.

**Definition of Done**:
- Klik unduh → PDF tergenerate < 5 detik.
- Format sesuai spec.
- File terbuka di reader umum (Adobe, browser).

### 5.4 Frontend: Katalog Praktik Baik (M)

**Langkah**:
- `PraktikBaikListPage.tsx`: grid card dengan thumbnail, judul, author, like count.
- Filter siklus.

**Definition of Done**:
- Grid responsive, klik card → detail.

### 5.5 Frontend: Form Praktik Baik dengan STAR (M)

**Langkah**:
- `PraktikBaikFormPage.tsx`: 4 textarea (S, T, A, R) + tombol "Auto-fill dari modul terkait".
- Upload foto pendukung (multiple).

**Definition of Done**:
- Auto-fill mengisi suggested text, user dapat edit.
- Save draft + publish berfungsi.

### 5.6 Frontend: Detail Praktik Baik (M)

**Langkah**:
- `PraktikBaikDetailPage.tsx`: render konten STAR, gallery foto, like button, comment thread (dengan badge "Apresiasi Pengawas").

**Definition of Done**:
- Render lengkap.
- Apresiasi Pengawas tampil dengan style khusus.
- Comment thread berfungsi.

---

## Fase 6 — Polish, Offline, Notifikasi Email

### 6.1 PWA Optimization (M)

**Langkah**:
- Audit Lighthouse PWA, perbaiki celah.
- Implement update prompt.
- Test install on iOS Safari & Android Chrome.

**Definition of Done**:
- Lighthouse PWA ≥ 95.
- Install prompt berfungsi.

### 6.2 Offline Mutation Queue (L)

**Langkah**:
- Implement TanStack Query mutation persister.
- IndexedDB queue untuk file upload offline.
- Service Worker background sync (best-effort).
- UI indicator "X perubahan menunggu sinkronisasi".

**Definition of Done**:
- Submit form saat offline → masuk queue.
- Online kembali → auto-sync.
- File offline → simpan blob, upload saat online.

### 6.3 Konflik Resolusi UI (M)

**Langkah**:
- Modal khusus saat 409 VERSION_MISMATCH.
- Side-by-side diff (versi server vs versi local).
- Tombol pilih.

**Definition of Done**:
- Konflik tampil jelas, user dapat memilih.

### 6.4 Email Notifikasi (Resend) (M)

**Langkah**:
- `apps/api/src/lib/email.ts`: helper kirim email via Resend API.
- Template HTML sederhana untuk: approval needed, approved, rejected, task assigned.
- Trigger di service notif: jika user punya `email`, kirim.
- Unsubscribe link (toggle di profil user).

**Definition of Done**:
- Email terkirim untuk event yang ditentukan.
- Tidak melebihi free tier (3000/bulan).

### 6.5 Audit Log Page (M)

**Langkah**:
- `src/modules/admin/AuditLogPage.tsx`: timeline + filter (user, action, range).
- Export CSV.

**Definition of Done**:
- Superuser dapat lihat & export audit log.

### 6.6 Historical View (M)

**Langkah**:
- `src/modules/historis/HistorisListPage.tsx`: list siklus selesai.
- Klik → buka mode read-only ke modul-modul siklus tersebut.
- Banner persisten "Mode Baca-Saja".

**Definition of Done**:
- Siklus selesai dapat dibrowse semua modulnya read-only.
- Comment baru tetap bisa ditulis (sebagai retrospektif).

### 6.7 Performance Audit (M)

**Langkah**:
- Bundle analyzer.
- Lazy load module.
- Image optimization audit.
- DB query analysis (slowest queries).

**Definition of Done**:
- First load JS ≤ 300 KB gzipped.
- LCP < 2.5s di 3G.
- API p95 < 300ms.

### 6.8 Accessibility Audit (M)

**Langkah**:
- axe-core scan tiap halaman.
- Keyboard navigation test.
- Screen reader test (NVDA / VoiceOver) di halaman utama.

**Definition of Done**:
- 0 critical issue di axe-core.
- Tab order logis.

### 6.9 User Acceptance Test Setup (M)

**Langkah**:
- Buat akun demo untuk setiap role.
- Skenario UAT lengkap (script test dari login → siklus selesai).
- Dokumentasi pengguna ringkas.

**Definition of Done**:
- 1 sekolah demo dapat menjalankan siklus penuh dari awal hingga publish praktik baik.
- Bug fix terhadap temuan UAT.

### 6.10 Dokumentasi User & Admin (M)

**Langkah**:
- README.md akhir.
- `docs/user-guide.md`: panduan untuk setiap role.
- `docs/admin-guide.md`: panduan operasional Superuser.
- `docs/deployment.md`: langkah deploy & troubleshooting.

**Definition of Done**:
- Dokumen lengkap, dapat dipakai onboarding tanpa pendamping.

---

## Ringkasan Total Task

| Fase | Jumlah Task | S | M | L | Estimasi (man-days) |
|---|---|---|---|---|---|
| Fase 0 | 18 | 4 | 11 | 3 | ~12-15 hari |
| Fase 1 | 7 | 3 | 4 | 0 | ~3-5 hari |
| Fase 2 | 12 | 4 | 5 | 3 | ~7-10 hari |
| Fase 3 | 8 | 1 | 4 | 3 | ~6-8 hari |
| Fase 4 | 6 | 1 | 5 | 0 | ~4-5 hari |
| Fase 5 | 6 | 0 | 5 | 1 | ~5-6 hari |
| Fase 6 | 10 | 0 | 9 | 1 | ~7-9 hari |
| **Total** | **67** | **13** | **43** | **11** | **~44-58 hari** |

> Estimasi adalah man-days untuk satu engineer full-time. Dapat dipercepat dengan paralelisasi (frontend + backend bekerja paralel di setiap fase).

---

## Aturan Pelaksanaan Task

1. **Sequential antar fase**: Fase N+1 hanya dimulai setelah Fase N selesai (dengan exception minor task overlap).
2. **Test sebelum next task**: Setiap task DoD harus terpenuhi sebelum task berikutnya. Jangan menumpuk hutang teknis.
3. **Commit atomic**: Setiap task = 1 atau lebih commit yang fokus.
4. **PR per task atau group task**: Code review wajib walau satu engineer (self-review setelah jeda).
5. **Migrations terpisah**: Jangan gabung perubahan schema dengan perubahan code besar dalam 1 commit.
6. **Audit log integrity**: Setiap aksi yang harus tercatat — pastikan tertulis sebelum task dianggap selesai.
7. **Rollback plan**: Setiap deployment harus punya rollback path (Time Travel D1 + Pages revert).

---

## Prioritas Risiko

| Risiko | Mitigasi | Fase |
|---|---|---|
| CPU 10ms Workers terlampaui | Pastikan komputasi berat di client; benchmark setiap endpoint | Fase 0+ |
| Optimistic locking conflict UX buruk | Implementasi konflik UI dengan diff yang jelas | Fase 6 |
| PDF generation memori besar | Lazy load library + chunked render | Fase 5 |
| Offline sync data corruption | Robust mutation queue + version check di server | Fase 6 |
| Image compression gagal di Safari lama | Fallback JPEG, polyfill | Fase 0 |
| R2 presigned URL leak | TTL pendek (10 menit), permission check ketat | Fase 0 |
| Audit log explode | Cron archive ke R2 + index | Fase 6 |
| Database lock pada batch operation | Hindari, pakai prepared batch ≤ 100 | All |

---

## Tips Implementasi

1. **Mulai dari "Walking Skeleton"**: Di Fase 0, deploy minimal (login + dashboard) ke production sehingga deploy pipeline teruji sejak awal.
2. **Feature flag**: Gunakan `app_config` untuk toggle fitur yang belum siap.
3. **Mock Indonesian text**: Selalu gunakan Bahasa Indonesia di UI sejak awal (jangan placeholder Inggris).
4. **Mobile test sejak Fase 0**: Buka dev server di HP nyata setiap fase (terutama Fase 3).
5. **Backup sebelum migrasi destruktif**: Selalu D1 export sebelum drop column atau rename table di production.
6. **Logging non-PII**: Saat debugging, jangan log password, token, jawaban refleksi.

---

Lihat juga:

- [PLAN.md](../PLAN.md) untuk overview keseluruhan.
- [docs/01-architecture.md](01-architecture.md) untuk topologi.
- [docs/02-database-schema.md](02-database-schema.md) untuk schema lengkap.
- [docs/03-rbac-matrix.md](03-rbac-matrix.md) untuk permission.
- [docs/04-api-design.md](04-api-design.md) untuk endpoint detail.
- [docs/05-modul-spec.md](05-modul-spec.md) untuk spec UI/UX modul.
- [docs/06-non-functional.md](06-non-functional.md) untuk aspek non-fungsional.
