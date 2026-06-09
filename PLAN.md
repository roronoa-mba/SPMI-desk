# PLAN.md — Sistem Manajemen SPMI Berkelanjutan

> Dokumen perencanaan utama untuk aplikasi Digitalisasi Sistem Penjaminan Mutu Internal (SPMI) Sekolah berbasis siklus IRBB (Identifikasi, Refleksi, Benahi, Berbagi).

---

## 1. Visi Produk

Aplikasi web terpusat (Single Source of Truth) untuk mendigitalisasi seluruh siklus SPMI di tingkat sekolah, mengubah proses yang tersebar di banyak file Word/Excel menjadi alur kerja yang berkesinambungan, kolaboratif, dan berbasis data.

**Manfaat utama:**

- Mengeliminasi pekerjaan administratif berulang (copy-paste antar dokumen).
- Menghubungkan data hulu-hilir: Rapor Pendidikan → Akar Masalah → RTL/RKAS → Bukti Pelaksanaan → Monev → Praktik Baik.
- Menyimpan data historis lintas tahun ajaran sebagai basis perbandingan dan refleksi berkelanjutan.
- Menyediakan ruang umpan balik bagi Pengawas Sekolah tanpa membebani administrasi sekolah.

---

## 2. Target Pengguna

Aplikasi bersifat **single-tenant per sekolah** (satu deployment = satu sekolah). Pengguna di dalamnya:

| Role | Singkatan | Tanggung Jawab Utama |
|---|---|---|
| Superuser / System Admin | `superuser` | Penanggung jawab aplikasi. Membuat akun, atur hak akses, atur tahun ajaran. **Akses penuh ke seluruh fitur**. |
| Kepala Sekolah | `kepala_sekolah` | Approver/Reviewer setiap output modul. |
| TPMPS / Admin Sekolah | `tpmps` | Penggerak utama siklus IRBB. CRUD pada modul operasional. |
| Guru / Tenaga Kependidikan | `guru` | Mengisi refleksi individu, eksekusi task Kanban, upload bukti. |
| Pengawas Sekolah | `pengawas` | Reviewer eksternal. View-only + komentar/apresiasi. |

> **Catatan penting**: Superuser memegang peran "owner" aplikasi. Selain mengelola akun dan konfigurasi, Superuser juga dapat melakukan semua tindakan yang bisa dilakukan oleh role lain (membuat program, menyetujui dokumen, mengisi refleksi, dll.). Detail di [docs/03-rbac-matrix.md](docs/03-rbac-matrix.md).

---

## 3. Skala & Profil Beban

| Parameter | Nilai |
|---|---|
| Pengguna rutin | 5–6 orang (KepSek, TPMPS, Pengawas) |
| Pengguna periodik | ~40 guru saat upload bukti |
| Pengguna bersamaan | < 5 |
| Storage data terstruktur (estimasi 5 tahun) | < 50 MB |
| Storage file (estimasi 5 tahun, dengan kompresi) | ~2.5 GB |
| Request API per hari | < 1.000 |

Profil beban sangat ringan, sehingga seluruh stack berjalan di **free tier**.

---

## 4. Arsitektur Tingkat Tinggi

```
Browser (React SPA + PWA)
   │
   ├── App Shell + UI (TailwindCSS + shadcn/ui)
   ├── Diagram Interaktif (React Flow → Fishbone, Pohon Masalah)
   ├── Kanban (dnd-kit)
   ├── Rich Text (Tiptap)
   ├── PDF Generation (@react-pdf/renderer)
   ├── Image Compression (browser-image-compression)
   ├── Offline cache (TanStack Query persister + Workbox)
   │
   ▼  HTTPS REST API (JSON)
Cloudflare Pages + Workers (Hono)
   │
   ├── Auth middleware (session cookie + RBAC)
   ├── Business logic (state machine, locking, validation)
   ├── Presigned URL untuk upload R2
   ├── Notification trigger
   │
   ├──▶ Cloudflare D1 (SQLite serverless) — semua data terstruktur
   └──▶ Cloudflare R2 (object storage) — semua file biner
```

Detail diagram dan alur data: [docs/01-architecture.md](docs/01-architecture.md).

---

## 5. Tech Stack Final

### Frontend (`apps/web`)

| Item | Pilihan | Catatan |
|---|---|---|
| Framework | React 19 + Vite | SPA, build statis |
| Bahasa | TypeScript | Type safety end-to-end |
| Styling | TailwindCSS v4 + shadcn/ui | Komponen siap pakai |
| Routing | React Router v7 | Client-side routing |
| Server state | TanStack Query v5 | + persister untuk offline |
| Form | React Hook Form + Zod | Validasi konsisten dengan backend |
| Diagram | @xyflow/react (React Flow) | Fishbone & Pohon Masalah |
| Drag & drop | @dnd-kit/core | Kanban Board |
| Rich text | Tiptap | Narasi, komentar |
| Charts | Recharts | Dashboard sederhana |
| PDF | @react-pdf/renderer | LED & Laporan |
| Image | browser-image-compression | Kompresi sebelum upload |
| PWA | vite-plugin-pwa (Workbox) | Offline support |
| Icons | lucide-react | Ringan |

### Backend (`apps/api`)

| Item | Pilihan | Catatan |
|---|---|---|
| Runtime | Cloudflare Workers | Edge, free tier |
| Framework | Hono | Ringan, TypeScript-first |
| ORM | Drizzle ORM | Native D1 support |
| Database | Cloudflare D1 (SQLite) | 5GB free |
| Storage | Cloudflare R2 | 10GB free, zero egress |
| Auth | Custom (PBKDF2 + session cookie) | Tanpa SSO, admin-managed |
| Validasi | Zod | Shared schema dengan frontend |
| Email | Resend | 3000/bulan free |

### Infrastruktur

| Item | Pilihan |
|---|---|
| Hosting frontend | Cloudflare Pages |
| Hosting backend | Cloudflare Workers (gabung dgn Pages project) |
| CI/CD | Cloudflare Pages Git integration + GitHub Actions untuk migrate D1 |
| Domain | Custom domain (opsional) |

---

## 6. Modul Aplikasi (Ringkasan)

| Modul | Fokus | Output Utama | Approver |
|---|---|---|---|
| **M1 — Identifikasi** | Membaca Rapor, pilih indikator prioritas (1-3 dari 6 indikator) | Daftar indikator prioritas + lampiran rapor | Kepala Sekolah |
| **M2 — Refleksi** | Lembar Refleksi Individu + Workspace RCA (5 Whys / Fishbone / Pohon Masalah) | Peta Akar Masalah | Kepala Sekolah |
| **M3 — Benahi** | RKT/ARKAS dengan SMART + ABCD (7 Modal) + Kanban + Dokumentasi | Rencana program & log pelaksanaan | Kepala Sekolah |
| **M4 — Monev** | Instrumen CIPP + Dashboard Target vs Capaian + Log Hambatan | Laporan Monev | Kepala Sekolah |
| **M5 — Berbagi** | LED (1-klik PDF) + Katalog Praktik Baik (format STAR) | Laporan Akhir & Praktik Baik | Publish (ditinjau Pengawas) |

**Aturan progres linear**: Modul N+1 hanya terbuka jika Modul N berstatus `approved` oleh Kepala Sekolah (kecuali Superuser yang dapat melewati locking ini untuk debugging/recovery).

Detail per modul: [docs/05-modul-spec.md](docs/05-modul-spec.md).

---

## 7. Aturan Bisnis Kunci

1. **Linear Progression**: Modul terkunci hingga modul sebelumnya disetujui Kepala Sekolah.
2. **Single Active Cycle**: Hanya 1 siklus (`tahun_ajaran`) yang aktif. Siklus lama menjadi read-only tetapi tetap dapat diakses sebagai pembanding historis.
3. **Data Persistence Antar Modul**: Indikator prioritas (M1) otomatis menjadi judul RCA (M2). Akar masalah (M2) menjadi acuan program (M3). Program SMART (M3) menjadi basis instrumen Monev (M4). Semua data terhubung via foreign key, bukan copy.
4. **Mandatory SK TPMPS**: Modul operasional terkunci hingga SK TPMPS diunggah.
5. **Auto-Routing RKT/ARKAS**: Checkbox "Membutuhkan Biaya?" menentukan rute. Jika tanpa biaya → wajib pilih aset (ABCD).
6. **Optimistic Locking**: Setiap record kritis (RCA, Program) memiliki kolom `version`. Konflik update menampilkan pesan "Data telah diubah".
7. **Soft Lock Indicator**: Saat user A membuka editor RCA/Program, ditampilkan badge "Sedang diedit oleh [Nama]" untuk user lain (TTL 2 menit, auto-renew per 30 detik).
8. **Audit Trail**: Setiap aksi penting (create, update, delete, approve, reject, login) dicatat di `audit_log`.

---

## 8. Non-Fungsional

- **PWA & Offline**: App shell precached. TanStack Query persistence di IndexedDB. Mutations queue saat offline, auto-sync saat online.
- **Mobile-First**: Modul 3 (upload bukti & Kanban) dioptimasi untuk HP.
- **Storage Discipline**: Foto wajib di-compress di client (max 500KB, WebP). PDF max 2MB.
- **Notifikasi**: In-app (polling 30 detik) + email opsional via Resend untuk approval & assignment.
- **Backup**: D1 Time Travel (30 hari) bawaan + export berkala via cron.

Detail: [docs/06-non-functional.md](docs/06-non-functional.md).

---

## 9. Roadmap Fase

| Fase | Scope | Status |
|---|---|---|
| **Fase 0** | Setup project, Auth, User Management, School Info, Siklus, Seed | Planning |
| **Fase 1** | Modul 1 — Identifikasi | Planning |
| **Fase 2** | Modul 2 — Refleksi (Lembar Individu + Workspace RCA) | Planning |
| **Fase 3** | Modul 3 — Benahi (Program SMART + ABCD + Kanban + Dokumentasi) | Planning |
| **Fase 4** | Modul 4 — Monev (CIPP + Dashboard) | Planning |
| **Fase 5** | Modul 5 — Berbagi (LED + STAR + Apresiasi Pengawas) | Planning |
| **Fase 6** | PWA/Offline, Notifikasi email, Polish, UAT | Planning |

Daftar task granular per fase: [docs/07-tasks-breakdown.md](docs/07-tasks-breakdown.md).

---

## 10. Daftar Dokumen

| File | Isi |
|---|---|
| [PLAN.md](PLAN.md) | Dokumen ini — overview keseluruhan |
| [docs/01-architecture.md](docs/01-architecture.md) | Diagram arsitektur, flow data, deployment |
| [docs/02-database-schema.md](docs/02-database-schema.md) | Schema D1 final + ERD + seed |
| [docs/03-rbac-matrix.md](docs/03-rbac-matrix.md) | Role permission matrix |
| [docs/04-api-design.md](docs/04-api-design.md) | Endpoint REST API |
| [docs/05-modul-spec.md](docs/05-modul-spec.md) | Spesifikasi detail per modul |
| [docs/06-non-functional.md](docs/06-non-functional.md) | Locking, offline, storage, notifikasi |
| [docs/07-tasks-breakdown.md](docs/07-tasks-breakdown.md) | Daftar task granular per fase |
