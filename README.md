# SPMI-desk — Sistem Manajemen SPMI Berkelanjutan

Aplikasi web untuk digitalisasi siklus **Sistem Penjaminan Mutu Internal (SPMI)** sekolah berbasis kerangka **IRBB** (Identifikasi, Refleksi, Benahi, Berbagi).

> **Status saat ini**: Dokumen perencanaan. Implementasi belum dimulai.

---

## Tujuan

Mengubah praktik SPMI yang tersebar di banyak file Word/Excel menjadi satu platform terpusat yang:

- Menghubungkan data hulu-hilir: Rapor Pendidikan → Akar Masalah → RTL/RKAS → Bukti → Monev → Praktik Baik.
- Menyimpan data historis lintas tahun ajaran sebagai basis perbandingan.
- Memberi ruang umpan balik bagi Pengawas Sekolah tanpa membebani administrasi sekolah.
- Berjalan di **free tier** Cloudflare (Pages + Workers + D1 + R2).

---

## Stack Singkat

- **Frontend**: React 19 + Vite + TailwindCSS v4 + shadcn/ui + TanStack Query + React Flow + dnd-kit + @react-pdf/renderer
- **Backend**: Cloudflare Workers + Hono + Drizzle ORM
- **Database**: Cloudflare D1 (SQLite serverless)
- **Storage**: Cloudflare R2 (object storage, zero egress)
- **Hosting**: Cloudflare Pages (frontend + backend dalam satu project)
- **Email** (opsional): Resend
- **Auth**: Custom (PBKDF2 + session cookie). Tidak ada SSO.

---

## Aktor

| Role | Tanggung Jawab |
|---|---|
| **Superuser** | Penanggung jawab aplikasi. Akses penuh ke seluruh fitur. |
| **Kepala Sekolah** | Approver setiap output modul. |
| **TPMPS** | Penggerak utama siklus IRBB. |
| **Guru / Tendik** | Mengisi refleksi, eksekusi Kanban, upload bukti. |
| **Pengawas Sekolah** | Reviewer eksternal (view + komentar). |

---

## Modul

1. **Identifikasi** — Membaca data Rapor Pendidikan, pilih 1-3 indikator prioritas dari 6 indikator wajib.
2. **Refleksi** — Lembar Refleksi Individu + Workspace RCA (5 Whys, Fishbone, Pohon Masalah).
3. **Benahi** — Program SMART + ABCD (7 Modal), routing RKT/ARKAS, Kanban, dokumentasi.
4. **Monev** — Instrumen CIPP, dashboard target vs capaian, log hambatan & rekomendasi.
5. **Berbagi** — Generator LED PDF + Katalog Praktik Baik (format STAR).

Setiap modul memiliki alur **submit → approve oleh Kepala Sekolah → unlock modul berikutnya** (linear progression). Superuser dapat melewati linear progression untuk recovery (tercatat di audit log).

---

## Dokumen Perencanaan

| File | Isi |
|---|---|
| [PLAN.md](PLAN.md) | Overview keseluruhan |
| [docs/01-architecture.md](docs/01-architecture.md) | Arsitektur teknis, deployment, struktur repo |
| [docs/02-database-schema.md](docs/02-database-schema.md) | Schema D1 lengkap + ERD + seed |
| [docs/03-rbac-matrix.md](docs/03-rbac-matrix.md) | Matriks permission per role |
| [docs/04-api-design.md](docs/04-api-design.md) | Daftar endpoint REST API |
| [docs/05-modul-spec.md](docs/05-modul-spec.md) | Spesifikasi detail per modul |
| [docs/06-non-functional.md](docs/06-non-functional.md) | Keamanan, kinerja, offline, observability |
| [docs/07-tasks-breakdown.md](docs/07-tasks-breakdown.md) | Daftar task granular per fase pengembangan |

---

## Lisensi

To be determined. Kandidat: AGPL-3.0 (untuk memastikan modifikasi tetap terbuka jika digunakan di sekolah lain) atau MIT.
