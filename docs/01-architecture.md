# 01 — Arsitektur Sistem

> Dokumen ini menjelaskan arsitektur teknis aplikasi SPMI Digital: topologi deployment, alur data, batasan platform, dan pertimbangan teknis kunci.

---

## 1. Arsitektur Tingkat Tinggi

```
┌──────────────────────────────────────────────────────────────────────────┐
│  CLIENT (Browser - Desktop & Mobile)                                      │
│                                                                          │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  React 19 SPA (Vite build)                                          │  │
│  │                                                                    │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌────────┐ │  │
│  │  │ UI Layer     │  │ Diagram      │  │ Form & Data  │  │ Files  │ │  │
│  │  │ shadcn/ui    │  │ React Flow   │  │ RHF + Zod    │  │ Compress│ │  │
│  │  │ Tailwind v4  │  │ Tiptap       │  │ TanStack Q   │  │ PDF gen │ │  │
│  │  └──────────────┘  └──────────────┘  └──────────────┘  └────────┘ │  │
│  │                                                                    │  │
│  │  ┌────────────────────────────────────────────────────────────┐    │  │
│  │  │  PWA Layer (vite-plugin-pwa + Workbox)                     │    │  │
│  │  │  - App shell precache                                      │    │  │
│  │  │  - IndexedDB persistence (TanStack Query)                  │    │  │
│  │  │  - Mutation queue saat offline                             │    │  │
│  │  └────────────────────────────────────────────────────────────┘    │  │
│  └────────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────┬────────────────────────────────────────┘
                                  │
                                  │ HTTPS (same-origin, fetch)
                                  │ Cookie: session_token (HttpOnly)
                                  ▼
┌──────────────────────────────────────────────────────────────────────────┐
│  CLOUDFLARE EDGE (Pages + Workers, satu project)                          │
│                                                                          │
│  ┌────────────────────────────────┐  ┌────────────────────────────────┐  │
│  │  Cloudflare Pages              │  │  Cloudflare Workers (Hono)     │  │
│  │  Static Assets (React build)   │  │  Routes: /api/*                │  │
│  │  - HTML/CSS/JS                 │  │                                │  │
│  │  - PWA manifest, SW            │  │  ┌──────────────────────────┐  │  │
│  │  - Free, unlimited BW          │  │  │ Auth Middleware          │  │  │
│  │                                │  │  │  - Verify session        │  │  │
│  │                                │  │  │  - RBAC enforcement      │  │  │
│  └────────────────────────────────┘  │  └──────────────────────────┘  │  │
│                                      │  ┌──────────────────────────┐  │  │
│                                      │  │ Business Logic           │  │  │
│                                      │  │  - State machine         │  │  │
│                                      │  │  - Optimistic locking    │  │  │
│                                      │  │  - Notification trigger  │  │  │
│                                      │  │  - Audit log writer      │  │  │
│                                      │  └──────────────────────────┘  │  │
│                                      │  ┌──────────────────────────┐  │  │
│                                      │  │ Drizzle ORM              │  │  │
│                                      │  └──────────────────────────┘  │  │
│                                      └─────────┬──────────┬───────────┘  │
│                                                │          │              │
│                ┌───────────────────────────────┘          │              │
│                ▼                                          ▼              │
│  ┌─────────────────────────────┐         ┌─────────────────────────┐    │
│  │  Cloudflare D1 (SQLite)     │         │  Cloudflare R2          │    │
│  │  - users, sessions          │         │  - SK TPMPS             │    │
│  │  - school_info, siklus      │         │  - Lampiran rapor       │    │
│  │  - capaian, rca, program    │         │  - Bukti foto/PDF       │    │
│  │  - kegiatan, monev          │         │  - Foto praktik baik    │    │
│  │  - praktik_baik             │         │  Path:                  │    │
│  │  - comments, notifications  │         │  /{siklus}/{modul}/...  │    │
│  │  - attachments_meta         │         │                         │    │
│  │  - audit_log                │         │                         │    │
│  └─────────────────────────────┘         └─────────────────────────┘    │
└──────────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼ (opsional, only outbound)
                          ┌────────────────┐
                          │  Resend API    │
                          │  Email notif   │
                          └────────────────┘
```

---

## 2. Topologi Deployment

### Single Project, Single Origin

Frontend dan backend berada di **satu Cloudflare Pages project** dengan Workers Functions:

```
spmi-sekolah.pages.dev (atau custom domain)
│
├── /                  → React SPA (static)
├── /assets/*          → JS, CSS, fonts (static, cache 1 tahun)
├── /api/*             → Workers Function (Hono)
└── /api/auth/*        → Login, logout, session check
```

**Keuntungan:**

- **Same-origin** → Tidak perlu konfigurasi CORS.
- **Cookie HttpOnly + SameSite=Lax** bekerja tanpa workaround.
- **Satu deploy pipeline** → Frontend dan backend selalu konsisten.
- **Zero config** untuk Service Worker.

### Resource Bindings (wrangler config)

```toml
# wrangler.toml (high-level)
name = "spmi-sekolah"
compatibility_date = "2025-06-01"
pages_build_output_dir = "apps/web/dist"

[[d1_databases]]
binding = "DB"
database_name = "spmi-prod"
database_id = "<id>"

[[r2_buckets]]
binding = "FILES"
bucket_name = "spmi-files"

[vars]
ENVIRONMENT = "production"

# Secret bindings (via `wrangler secret put`)
# - SESSION_SECRET: untuk signing cookie tambahan
# - RESEND_API_KEY: untuk email
# - INITIAL_SUPERUSER_PASSWORD: untuk seed pertama (rotate setelah deploy)
```

### Environment

| Env | Purpose | Database | R2 Bucket |
|---|---|---|---|
| `local` | Development di mesin developer (wrangler dev) | local SQLite (miniflare) | local fs |
| `preview` | Branch deploy via Cloudflare Pages | `spmi-preview` | `spmi-files-preview` |
| `production` | Deployment utama | `spmi-prod` | `spmi-files` |

---

## 3. Struktur Repository (Monorepo)

```
SPMI-desk/
├── PLAN.md
├── README.md
├── docs/                         # Dokumen perencanaan
│   ├── 01-architecture.md
│   ├── 02-database-schema.md
│   ├── 03-rbac-matrix.md
│   ├── 04-api-design.md
│   ├── 05-modul-spec.md
│   ├── 06-non-functional.md
│   └── 07-tasks-breakdown.md
│
├── apps/
│   ├── web/                      # Frontend React SPA
│   │   ├── src/
│   │   │   ├── main.tsx
│   │   │   ├── App.tsx
│   │   │   ├── routes/           # React Router routes
│   │   │   ├── modules/
│   │   │   │   ├── auth/
│   │   │   │   ├── admin/        # User mgmt, siklus mgmt
│   │   │   │   ├── identifikasi/
│   │   │   │   ├── refleksi/
│   │   │   │   ├── benahi/
│   │   │   │   ├── monev/
│   │   │   │   └── berbagi/
│   │   │   ├── components/       # Shared components (shadcn/ui dasar)
│   │   │   ├── hooks/
│   │   │   ├── lib/              # api client, utils
│   │   │   └── types/
│   │   ├── public/
│   │   ├── index.html
│   │   ├── vite.config.ts
│   │   ├── tailwind.config.ts
│   │   └── package.json
│   │
│   └── api/                      # Backend Workers (Hono)
│       ├── src/
│       │   ├── index.ts          # Entry, route mounting
│       │   ├── middleware/
│       │   │   ├── auth.ts
│       │   │   ├── rbac.ts
│       │   │   └── error.ts
│       │   ├── routes/
│       │   │   ├── auth.ts
│       │   │   ├── admin.ts
│       │   │   ├── identifikasi.ts
│       │   │   ├── refleksi.ts
│       │   │   ├── benahi.ts
│       │   │   ├── monev.ts
│       │   │   ├── berbagi.ts
│       │   │   └── files.ts
│       │   ├── services/         # Business logic
│       │   ├── db/
│       │   │   ├── schema.ts     # Drizzle schema
│       │   │   ├── client.ts
│       │   │   └── seed.ts
│       │   ├── lib/              # crypto, email, helpers
│       │   └── types.ts
│       └── package.json
│
├── packages/
│   └── shared/                   # Kode dipakai web & api
│       ├── src/
│       │   ├── schemas/          # Zod schemas (validasi)
│       │   ├── constants/        # Enum, role, status
│       │   └── types/
│       └── package.json
│
├── migrations/                   # Drizzle migrations (SQL)
│   └── 0000_init.sql
│
├── wrangler.toml
├── drizzle.config.ts
├── package.json                  # Workspace root
├── pnpm-workspace.yaml
└── tsconfig.base.json
```

### Alasan Struktur Monorepo

1. **`packages/shared`** memungkinkan Zod schema dan tipe TypeScript dipakai di frontend dan backend → satu sumber kebenaran.
2. **`apps/web`** dan **`apps/api`** terpisah agar Vite build (statis) dan Workers build (bundling) tidak konflik.
3. **`migrations/`** di root agar mudah diakses oleh Drizzle Kit dan CI.

---

## 4. Alur Data (Data Flow)

### 4.1 Alur Permintaan Normal (Read)

```
User klik "Lihat dashboard"
  │
  ▼
React component memanggil useQuery(['dashboard'])
  │
  ▼
TanStack Query: cek cache → stale? → fetch GET /api/dashboard
  │
  ▼
Workers Hono router: middleware auth → middleware rbac
  │
  ▼
Service layer: query Drizzle → D1
  │
  ▼
Return JSON → component → render
  │
  ▼
TanStack Query simpan ke IndexedDB (persister)
```

### 4.2 Alur Mutasi (Write)

```
User submit form RTL
  │
  ▼
React Hook Form + Zod validate (client-side)
  │
  ▼
TanStack Query mutation → POST /api/benahi/program
  │
  ▼
Workers Hono router:
  - auth middleware → cek session
  - rbac middleware → cek role memiliki permission
  - validate body via Zod (shared schema)
  - cek state machine (program harus belum approved)
  - cek optimistic lock (version match)
  - tulis ke D1 dalam transaksi:
      * insert/update record
      * increment version
      * insert audit_log
      * insert notifications (untuk Kepala Sekolah)
  │
  ▼
Return updated record
  │
  ▼
TanStack Query invalidate cache terkait
  │
  ▼
UI update + optional toast
```

### 4.3 Alur Upload File

```
User pilih foto bukti
  │
  ▼
Client: browser-image-compression → resize 1280px, WebP, max 500KB
  │
  ▼
Client: POST /api/files/presign body { module_type, module_ref_id, mime, size }
  │
  ▼
Workers:
  - validasi user punya hak upload ke module_ref_id
  - validasi mime + size
  - generate path: /{siklus_id}/{module}/{ref_id}/{uuid}.webp
  - generate presigned PUT URL via R2 binding
  - return { upload_url, file_id, file_path }
  │
  ▼
Client: PUT file langsung ke R2 (presigned URL)
  │
  ▼
Client: POST /api/files/confirm { file_id }
  │
  ▼
Workers:
  - HEAD R2 untuk verifikasi file ada
  - insert ke attachments_meta (D1)
  - return file_id final
  │
  ▼
Client: link file ke record (kegiatan, lampiran rapor, dll)
```

> **Catatan**: Upload langsung ke R2 (bukan via Worker) menghindari batas 100MB request body Workers dan mengurangi konsumsi CPU time.

### 4.4 Alur Login

```
User submit username + password
  │
  ▼
POST /api/auth/login
  │
  ▼
Workers:
  - cari user by username (lowercase, trimmed)
  - jika user.is_active = 0 → 403
  - PBKDF2 hash input password dengan salt user → bandingkan dengan password_hash
  - jika tidak match → 401 + audit_log (login_failed)
  - generate session_token (32 bytes random hex)
  - insert sessions { id, user_id, token, expires_at = now + 7d }
  - audit_log (login_success)
  - set Cookie: session=<token>; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=604800
  - return { user: { id, name, role } }
  │
  ▼
Client: redirect ke / (dashboard sesuai role)
```

---

## 5. Batasan Platform & Mitigasi

| Batasan | Limit | Strategi Mitigasi |
|---|---|---|
| Workers free CPU time | 10ms / request | Kalkulasi berat (delta, agregasi) di client. Backend hanya CRUD. |
| Workers free request | 100k / hari | Beban < 1k/hari → aman. |
| D1 free writes | 100k / hari | Audit log batch, hindari N+1 writes. |
| D1 max DB size | 5 GB free | Data terstruktur < 50 MB (5 tahun). |
| D1 max row size | ~1 MB | Simpan file di R2, di D1 hanya metadata. |
| R2 free storage | 10 GB | Kompresi wajib + retention policy. |
| R2 free Class A ops (write) | 1 juta / bulan | Beban ratusan upload/bulan → aman. |
| Workers request body | 100 MB (paid: 500 MB) | Upload via presigned URL langsung ke R2. |
| Workers response body | Tidak ada hard limit | Streaming untuk file besar (download R2). |

### Strategi Bypass CPU 10ms

Operasi berikut yang berisiko melebihi 10ms **dipindah ke client**:

- Perhitungan Delta seluruh indikator
- Agregasi jawaban Lembar Refleksi Individu (untuk preview)
- Generate PDF (LED, Laporan)
- Kompresi gambar
- Parsing file Excel/PDF (jika perlu di masa depan)

Operasi berat yang **tetap di backend** harus:

- Menggunakan prepared statement Drizzle dengan indeks yang tepat
- Menghindari N+1 query (gunakan join atau batch)
- Tidak melakukan loop di luar batch

---

## 6. Strategi Cache

### 6.1 Browser Cache (Static Assets)

- HTML: `Cache-Control: no-cache` (selalu fetch fresh, dilayani Cloudflare cache 5 menit).
- JS/CSS dengan content-hash di filename: `Cache-Control: public, max-age=31536000, immutable`.
- Service Worker precache app shell (versi-controlled via Workbox manifest).

### 6.2 TanStack Query

- `staleTime`: 30 detik untuk dashboard, 5 menit untuk indikator master, infinity untuk data siklus selesai.
- `gcTime`: 24 jam.
- Persister: IndexedDB via `@tanstack/query-async-storage-persister` + `idb-keyval`.

### 6.3 Cloudflare Cache

- API responses: tidak di-cache (selalu fresh, ada session-specific data).
- Static assets: di-cache otomatis di edge.

---

## 7. Pertimbangan Skalabilitas

Walaupun beban saat ini sangat ringan, desain ini memungkinkan pertumbuhan tanpa rewrite:

| Skenario | Penanganan |
|---|---|
| 1 sekolah → 10 sekolah | Tetap 1 deployment, tambahkan tabel `schools` + foreign key di setiap record. RBAC tambah dimensi school_id. |
| 10 sekolah → 100+ sekolah | Migrasi ke multi-database (1 D1 per sekolah) atau tetap shared dengan partition by `school_id`. D1 mendukung 50.000 database per akun. |
| Beban API meningkat | Upgrade ke Workers Paid Plan ($5/bulan) → 30 juta CPU-ms, request 10 juta/bulan. |
| Storage > 10 GB | Aktifkan retention (arsip otomatis ke tier lain) atau tambah R2 paid ($0.015/GB/bulan). |

---

## 8. Diagram Modul (Logical View)

```
┌────────────────────────────────────────────────────────────────┐
│                         SUPERUSER LAYER                         │
│  - User Management   - Role Management   - Siklus Management   │
│  - Akses penuh ke semua modul (untuk recovery/debug)            │
└────────────────────────────┬────────────────────────────────────┘
                             │
       ┌─────────────────────┼─────────────────────┐
       ▼                     ▼                     ▼
┌────────────┐       ┌────────────┐       ┌──────────────┐
│   M1       │──────▶│   M2       │──────▶│   M3         │
│ Identifi-  │       │ Refleksi   │       │ Benahi       │
│ kasi       │       │ (RCA +     │       │ (RTL+ARKAS+  │
│            │       │  Lembar)   │       │  Kanban)     │
└──────┬─────┘       └──────┬─────┘       └──────┬───────┘
       │                    │                    │
       │ approved           │ approved           │ approved
       │ (KepSek)           │ (KepSek)           │ (KepSek)
       │                    │                    ▼
       │                    │             ┌──────────────┐
       │                    │             │   M4         │
       │                    │             │ Monev (CIPP) │
       │                    │             └──────┬───────┘
       │                    │                    │ approved
       │                    │                    ▼
       │                    │             ┌──────────────┐
       └────────────────────┴────────────▶│   M5         │
                                          │ Berbagi      │
                                          │ (LED + STAR) │
                                          └──────────────┘
                                                 │
                                                 ▼
                                          ┌──────────────┐
                                          │  PENGAWAS    │
                                          │  (View +     │
                                          │  Komentar)   │
                                          └──────────────┘
```

---

## 9. Keputusan Arsitektur (ADR Ringkas)

| # | Keputusan | Alasan |
|---|---|---|
| ADR-01 | Frontend + Backend di satu Cloudflare Pages project | Same-origin, simpler, tidak ada CORS |
| ADR-02 | Custom auth (PBKDF2 + session cookie) bukan Better Auth | Cukup untuk login tradisional, zero dependency |
| ADR-03 | Hono sebagai framework Workers | Ringan, TypeScript-first, ekosistem matang |
| ADR-04 | Drizzle ORM untuk D1 | Type-safe, native D1 support, migrasi reproducible |
| ADR-05 | Single-tenant (1 deployment per sekolah) | Sesuai kebutuhan, isolasi data, lebih simpel |
| ADR-06 | Optimistic locking dengan kolom `version` | 5-6 user, konflik jarang, tidak memblokir UX |
| ADR-07 | Upload langsung ke R2 via presigned URL | Hindari batas request body Workers |
| ADR-08 | PDF generation di client (@react-pdf/renderer) | Bypass CPU 10ms limit Workers free |
| ADR-09 | Polling 30 detik untuk notifikasi (bukan WebSocket) | Cukup untuk 5-6 user, tidak butuh Durable Objects |
| ADR-10 | PWA dengan offline-capable (bukan offline-first) | Internet biasanya tersedia, offline sebagai bonus |

---

## 10. Diagram Lifecycle Siklus Tahun Ajaran

```
[Superuser membuat siklus 2025/2026]
            │
            ▼
   status: aktif, is_active: true
   (siklus sebelumnya is_active: false, status: selesai)
            │
            ▼
        TPMPS isi M1 ─→ KepSek approve M1
            │
            ▼
        TPMPS isi M2 ─→ KepSek approve M2
            │
            ▼
        TPMPS isi M3 ─→ KepSek approve M3
            │
            ▼
   Pelaksanaan (Kanban + Bukti)
            │
            ▼
        TPMPS isi M4 ─→ KepSek approve M4
            │
            ▼
        TPMPS publish M5 (LED + Praktik Baik)
            │
            ▼
   Pengawas review & beri apresiasi
            │
            ▼
   [Superuser tutup siklus]
   status: selesai, is_active: false
   (data jadi read-only, bisa dilihat sebagai pembanding)
```

---

## 11. Diagram Komponen Frontend (High-Level)

```
App
├── AuthProvider (context: user, login, logout)
├── QueryClientProvider (TanStack Query)
├── Router
│   ├── /login                          (LoginPage)
│   ├── /                               (DashboardPage — sesuai role)
│   │
│   ├── /admin                          [SUPERUSER + auto-pass for all routes]
│   │   ├── /admin/users
│   │   ├── /admin/siklus
│   │   └── /admin/audit
│   │
│   ├── /identifikasi                   [TPMPS, SUPER]
│   │   ├── /identifikasi/skor
│   │   ├── /identifikasi/prioritas
│   │   └── /identifikasi/lampiran
│   │
│   ├── /refleksi                       [TPMPS+GURU+SUPER]
│   │   ├── /refleksi/lembar            (Guru isi)
│   │   ├── /refleksi/agregat           (TPMPS lihat)
│   │   └── /refleksi/rca
│   │
│   ├── /benahi                         [TPMPS+GURU+SUPER]
│   │   ├── /benahi/program
│   │   ├── /benahi/aset
│   │   ├── /benahi/kanban
│   │   └── /benahi/dokumentasi
│   │
│   ├── /monev                          [TPMPS+SUPER]
│   │   ├── /monev/instrumen
│   │   └── /monev/dashboard
│   │
│   ├── /berbagi                        [ALL]
│   │   ├── /berbagi/led
│   │   ├── /berbagi/praktik-baik
│   │   └── /berbagi/praktik-baik/:id
│   │
│   └── /historis                       [ALL]
│       └── /historis/:siklus_id        (read-only view siklus lama)
│
└── NotificationBell (polling /api/notifications)
```

---

## 12. Diagram Komponen Backend (High-Level)

```
Hono App
├── /api/auth
│   ├── POST /login
│   ├── POST /logout
│   ├── GET  /me
│   └── POST /change-password
│
├── /api/admin                          [requireRole('superuser')]
│   ├── /users         (CRUD)
│   ├── /siklus        (CRUD + activate)
│   └── /audit-log     (read)
│
├── /api/school-info                    [superuser write, all read]
│
├── /api/identifikasi                   [superuser+tpmps write, all read]
│   ├── /capaian
│   ├── /prioritas
│   └── /submit-approval
│
├── /api/refleksi
│   ├── /lembar/period (TPMPS+SUPER manage)
│   ├── /lembar/jawaban (Guru submit)
│   ├── /lembar/agregat (TPMPS+SUPER+KepSek+Pengawas read)
│   └── /rca           (TPMPS+SUPER write)
│
├── /api/benahi
│   ├── /program
│   ├── /aset
│   ├── /kegiatan      (Guru update kanban_status own)
│   └── /dokumentasi
│
├── /api/monev
│   ├── /instrumen
│   ├── /summary
│   └── /dashboard
│
├── /api/berbagi
│   ├── /led/generate-data  (data untuk PDF di client)
│   └── /praktik-baik
│
├── /api/comments       [polymorphic; permission tergantung modul]
├── /api/notifications  [user-scoped]
├── /api/files
│   ├── /presign
│   └── /confirm
│
└── /api/health
```

---

Lihat juga:

- [docs/02-database-schema.md](02-database-schema.md) untuk detail schema D1.
- [docs/03-rbac-matrix.md](03-rbac-matrix.md) untuk detail permission per role.
- [docs/04-api-design.md](04-api-design.md) untuk shape request/response setiap endpoint.
