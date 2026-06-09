# 05 — Spesifikasi Detail Per Modul

> Dokumen ini menjelaskan secara rinci flow, UI, validasi, dan business logic setiap modul aplikasi SPMI.

---

## Modul 0 — Setup & Fondasi

### 0.1 First-Run Bootstrap

Saat aplikasi pertama kali dideploy, database masih kosong. Setup awal dilakukan via seed script:

1. Insert 6 baris di `indikator_master`.
2. Insert konfigurasi default di `app_config`.
3. Insert akun Superuser pertama:
   - `username`: dari env `INITIAL_SUPERUSER_USERNAME` (default: `superadmin`).
   - Password: dari env `INITIAL_SUPERUSER_PASSWORD` (wajib di-set saat deploy).
   - `must_change_password = 1`.

Setelah login pertama, Superuser wajib:

1. Mengubah password.
2. Mengisi `school_info` (NPSN, nama, alamat, jenjang).
3. Membuat akun untuk Kepala Sekolah, TPMPS, dan Pengawas.
4. Mengupload SK TPMPS.
5. Membuat siklus tahun ajaran pertama dan mengaktifkannya.

### 0.2 Onboarding Flow

```
Superuser login pertama
    │
    ▼
[Force change password]
    │
    ▼
[Wizard setup]
    ├── Step 1: Isi School Info
    ├── Step 2: Upload SK TPMPS
    ├── Step 3: Buat akun Kepala Sekolah, TPMPS Ketua
    └── Step 4: Buat siklus & aktifkan
    │
    ▼
[Dashboard utama]
```

### 0.3 Halaman Manajemen User (Superuser)

```
/admin/users
┌──────────────────────────────────────────────────────────┐
│ Daftar Pengguna                              [+ Tambah]   │
├──────────────────────────────────────────────────────────┤
│ Filter: [Role ▾] [Aktif ▾] [Cari nama...]                 │
├──────────────────────────────────────────────────────────┤
│ Nama          | Username   | Role        | Aktif | Aksi   │
│ Budi Santoso  | budi       | Kepala Sek  | ✓     | ⋮      │
│ Siti R.       | siti.r     | TPMPS       | ✓     | ⋮      │
│ Pak Joko      | joko.guru  | Guru        | ✓     | ⋮      │
│ Pengawas X    | pengawas01 | Pengawas    | ✓     | ⋮      │
│ ...                                                       │
└──────────────────────────────────────────────────────────┘
```

Aksi (⋮): Edit, Reset Password, Force Logout, Lihat Sesi, Nonaktifkan.

### 0.4 Halaman Manajemen Siklus (Superuser)

```
/admin/siklus
┌──────────────────────────────────────────────────────────┐
│ Siklus Tahun Ajaran                          [+ Tambah]   │
├──────────────────────────────────────────────────────────┤
│ 2025/2026  ● aktif      Dibuka 01 Jul 2025               │
│   M1: ✓ approved   M2: submitted  M3: -  M4: -  M5: -    │
│   [Tutup Siklus]                                          │
├──────────────────────────────────────────────────────────┤
│ 2024/2025  ○ selesai   Dibuka 15 Jul 2024 - 30 Jun 2025  │
│   M1: ✓  M2: ✓  M3: ✓  M4: ✓  M5: ✓ (3 praktik baik)     │
│   [Lihat Read-Only]                                       │
└──────────────────────────────────────────────────────────┘
```

---

## Modul 1 — Identifikasi (Membaca Data Mutu)

### 1.1 Tujuan

Memetakan kondisi mutu sekolah berdasarkan Rapor Pendidikan dan menentukan 1-3 indikator prioritas yang akan menjadi fokus siklus.

### 1.2 6 Indikator Wajib

Sistem menyimpan 6 indikator master yang sesuai struktur Rapor Pendidikan Kemdikbud:

| Kode | Nama | Aspek |
|---|---|---|
| A1 | Kemampuan Literasi | Hasil belajar |
| A2 | Kemampuan Numerasi | Hasil belajar |
| A3 | Karakter | Hasil belajar |
| A4 | Kualitas Pembelajaran | Proses pembelajaran |
| A5 | Iklim Keamanan Satuan Pendidikan | Iklim |
| A6 | Iklim Kebinekaan | Iklim |

### 1.3 Halaman Capaian

```
/identifikasi/capaian
┌─────────────────────────────────────────────────────────────┐
│ Identifikasi — Siklus 2025/2026                             │
├─────────────────────────────────────────────────────────────┤
│  Indikator           Skor 24/25  Skor 25/26   Δ     Status  │
│  ─────────────────────────────────────────────────────────  │
│  A1 Literasi             70.0      75.5    +5.5    🟡 Sedang │
│  A2 Numerasi             65.0      62.0    -3.0    🔴 Kurang │
│  A3 Karakter             82.0      85.0    +3.0    🟢 Baik   │
│  A4 Kualitas Pmbljrn     75.0      78.0    +3.0    🟡 Sedang │
│  A5 Iklim Keamanan       60.0      55.0    -5.0    🔴 Kurang │
│  A6 Iklim Kebinekaan     70.0      72.0    +2.0    🟡 Sedang │
│                                                              │
│  [📎 Lampiran Rapor (3 file)]                                │
│  [→ Pilih Indikator Prioritas]                               │
│  [→ Submit untuk Persetujuan]                                │
└─────────────────────────────────────────────────────────────┘
```

#### Form Edit Skor (modal)

```
┌─────────────────────────────────────────────┐
│ Edit Capaian: A1 — Kemampuan Literasi       │
├─────────────────────────────────────────────┤
│ Skor Tahun 2024/2025: [70.0]                │
│ Skor Tahun 2025/2026: [75.5]                │
│                                             │
│ Δ (otomatis): +5.5                          │
│ Status (otomatis): 🟡 Sedang                │
│                                             │
│ Catatan/Konteks:                            │
│ [textarea: Capaian naik karena program...]  │
│                                             │
│            [Batal]  [Simpan]                │
└─────────────────────────────────────────────┘
```

#### Validasi

- `skor_tahun_ini`: 0-100, satu desimal.
- `skor_tahun_lalu`: 0-100, satu desimal. Otomatis terisi dari siklus sebelumnya jika ada.
- `delta`: dihitung di server saat save.
- `status_warna`: dihitung dari `app_config.threshold_warna_*`.

### 1.4 Pemilihan Prioritas

```
/identifikasi/prioritas
┌─────────────────────────────────────────────────────────────┐
│ Pilih 1-3 Indikator Prioritas                                │
│ Saran: pilih yang berstatus Merah (capaian terendah).        │
├─────────────────────────────────────────────────────────────┤
│ ☑ #1  A2 Numerasi          🔴 62.0 (Δ -3.0)                 │
│ ☑ #2  A5 Iklim Keamanan    🔴 55.0 (Δ -5.0)                 │
│ ☐     A1 Literasi          🟡 75.5                           │
│ ☐     A4 Kualitas Pmbljrn  🟡 78.0                           │
│ ☐     A6 Iklim Kebinekaan  🟡 72.0                           │
│ ☐     A3 Karakter          🟢 85.0                           │
│                                                              │
│            [Batal]  [Simpan Prioritas]                       │
└─────────────────────────────────────────────────────────────┘
```

#### Validasi

- Minimal 1, maksimal 3.
- Urutan prioritas (1, 2, 3) berdasarkan urutan klik.
- Setelah disimpan, `is_prioritas` di-set untuk indikator terpilih dan di-unset untuk lainnya.

### 1.5 Submit & Approval

#### Flow

```
[TPMPS klik "Submit untuk Persetujuan"]
    ├── Pre-check: minimal 1 prioritas
    ├── Pre-check: skor 6 indikator sudah diisi
    │
    ▼
identifikasi_status: status='submitted', submitted_at=now
    │
    ▼
[Notifikasi → Kepala Sekolah, Pengawas]
    │
    ▼
[Kepala Sekolah buka /identifikasi]
    ├── Tombol [Setujui]
    └── Tombol [Tolak + Catatan]
    │
    ▼
Jika Setujui: status='approved', M2 unlocked
Jika Tolak:   status='rejected', TPMPS bisa edit ulang & resubmit
```

### 1.6 Lampiran Rapor

```
/identifikasi/lampiran
┌─────────────────────────────────────────────────────────────┐
│ Lampiran Rapor Pendidikan                    [+ Upload]      │
├─────────────────────────────────────────────────────────────┤
│ 📄 Rapor-2025-A.pdf       1.2 MB    Diunggah 12 Aug 2025    │
│ 📷 Screenshot-A1.webp     245 KB    Diunggah 12 Aug 2025    │
│ 📄 Rapor-2024-Compare.pdf 980 KB    Diunggah 12 Aug 2025    │
└─────────────────────────────────────────────────────────────┘
```

Tipe diizinkan: PDF (max 2 MB), gambar (WebP/JPG, max 500 KB setelah kompresi).

---

## Modul 2 — Refleksi

### 2.1 Tujuan

1. Mengumpulkan persepsi/refleksi dari guru-guru terhadap indikator prioritas (asynchronous, individu).
2. Melakukan analisis akar masalah (RCA) secara terstruktur dengan salah satu dari 3 metode.
3. Menghasilkan **Peta Akar Masalah** yang divalidasi Kepala Sekolah.

### 2.2 Lembar Refleksi Individu

#### TPMPS Membuat Periode

```
/refleksi/lembar (TPMPS)
┌─────────────────────────────────────────────────────────────┐
│ Periode Refleksi Individu                  [+ Buat Periode] │
├─────────────────────────────────────────────────────────────┤
│ Refleksi Semester 1 — 2025/2026                              │
│   Status: ● terbuka  | Diisi: 28/40 (70%)                   │
│   Periode: 01 Sep 2025 - 15 Sep 2025                        │
│   [Lihat Agregat]  [Tutup Periode]                          │
│                                                              │
│ Refleksi Pra-Siklus — 2025/2026                              │
│   Status: ○ ditutup  | Diisi: 38/40                         │
│   [Lihat Agregat]                                            │
└─────────────────────────────────────────────────────────────┘
```

#### Form Buat Periode

```
┌─────────────────────────────────────────────┐
│ Buat Periode Refleksi                        │
├─────────────────────────────────────────────┤
│ Judul:    [Refleksi Semester 1]             │
│ Pengantar:                                   │
│ [textarea]                                   │
│                                             │
│ Pertanyaan Pemantik:                         │
│ ┌─────────────────────────────────────────┐ │
│ │ Q1: Apakah strategi pembelajaran        │ │
│ │     literasi yang Anda gunakan          │ │
│ │     efektif?                             │ │
│ │  [type: textarea] [✓ wajib]    [Hapus]  │ │
│ └─────────────────────────────────────────┘ │
│ ┌─────────────────────────────────────────┐ │
│ │ Q2: ...                                  │ │
│ └─────────────────────────────────────────┘ │
│ [+ Tambah Pertanyaan]                        │
│                                             │
│ Library pertanyaan default:                  │
│ ☐ Faktor penghambat literasi siswa           │
│ ☐ Pengamatan iklim keamanan kelas            │
│ ...                                          │
│                                             │
│        [Batal] [Simpan Draft] [Publikasikan] │
└─────────────────────────────────────────────┘
```

#### Guru Mengisi

Saat periode dibuka:
- Notifikasi in-app + (opsional) email ke semua user role `guru`, `tpmps`, `kepala_sekolah`.
- Halaman `/refleksi/lembar/saya` menampilkan periode aktif yang belum diisi.

```
/refleksi/lembar/saya
┌─────────────────────────────────────────────────────────────┐
│ Refleksi Semester 1 — 2025/2026                              │
│ Periode terbuka hingga 15 Sep 2025                           │
├─────────────────────────────────────────────────────────────┤
│ Q1. Apakah strategi pembelajaran literasi yang Anda          │
│     gunakan efektif?                                         │
│ [textarea]                                                   │
│                                                              │
│ Q2. Faktor apa yang menghambat capaian literasi siswa?       │
│ [textarea]                                                   │
│                                                              │
│              [Simpan Draft] [Kirim Jawaban]                  │
└─────────────────────────────────────────────────────────────┘
```

Aturan:
- Setelah submit, Guru masih bisa edit jawaban selama periode `open`.
- Setelah `closed`, jawaban terkunci.

#### Lihat Agregat (TPMPS, KepSek, Pengawas)

```
/refleksi/lembar/agregat/:period_id
┌─────────────────────────────────────────────────────────────┐
│ Agregat: Refleksi Semester 1                                 │
│ Diisi: 28 dari 40 (70%)            [✓ Anonim] [Identifikasi] │
├─────────────────────────────────────────────────────────────┤
│ Q1. Apakah strategi pembelajaran literasi efektif?           │
│ ─────────────────────────────────────────────                │
│ Guru #03: "Saya rasa cukup, tetapi siswa kurang aktif..."    │
│ Guru #07: "Belum, masih banyak siswa yang kesulitan..."      │
│ Guru #12: "..."                                              │
│ [→ Lihat semua 28 jawaban]                                   │
└─────────────────────────────────────────────────────────────┘
```

Toggle "Identifikasi" hanya tampil untuk Superuser & TPMPS, untuk follow-up.

### 2.3 Workspace RCA

#### Halaman RCA

```
/refleksi/rca
┌─────────────────────────────────────────────────────────────┐
│ Workspace Analisis Akar Masalah                              │
│ Indikator Prioritas Siklus 2025/2026:                        │
├─────────────────────────────────────────────────────────────┤
│ #1 A2 Numerasi                                  [Mulai →]    │
│    Status: belum dianalisis                                  │
│ #2 A5 Iklim Keamanan                            [Edit ✎]    │
│    Status: 5 Whys (lengkap)                                  │
│                                                              │
│  [Submit Peta Akar Masalah →]                                │
└─────────────────────────────────────────────────────────────┘
```

#### Pilih Metode

```
┌─────────────────────────────────────────────────────────────┐
│ A2 — Kemampuan Numerasi                                      │
│ Pilih metode analisis:                                       │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                  │
│  │  5 Whys  │  │ Fishbone │  │  Pohon   │                  │
│  │          │  │          │  │  Masalah │                  │
│  │ Form     │  │ Diagram  │  │ Diagram  │                  │
│  │ berundak │  │ 4 cabang │  │ 3 level  │                  │
│  └──────────┘  └──────────┘  └──────────┘                  │
└─────────────────────────────────────────────────────────────┘
```

#### Metode A: 5 Whys

```
┌─────────────────────────────────────────────────────────────┐
│ 5 Whys — A2 Kemampuan Numerasi                               │
├─────────────────────────────────────────────────────────────┤
│ Masalah: [Capaian Numerasi rendah (62)               ]       │
│                                                              │
│ Why 1: Mengapa Capaian Numerasi rendah?                      │
│         [Karena siswa kesulitan memahami soal cerita] ✎      │
│                                                              │
│ Why 2: Mengapa siswa kesulitan memahami soal cerita?         │
│         [Karena kemampuan literasi & numerasi terkait] ✎     │
│                                                              │
│ Why 3: Mengapa kemampuan literasi & numerasi terkait...?     │
│         [Karena pembelajaran terpisah, tidak terintegrasi] ✎ │
│                                                              │
│ Why 4: Mengapa pembelajaran terpisah?                        │
│         [Karena guru belum dilatih pembelajaran integratif]✎ │
│                                                              │
│ Why 5: Mengapa guru belum dilatih?                           │
│         [Karena tidak ada alokasi anggaran pelatihan]    ✎  │
│                                                              │
│ Akar Masalah: Tidak ada alokasi anggaran pelatihan...        │
│                                                              │
│ Cerita di balik data:                                        │
│ [textarea]                                                   │
│                                                              │
│ 🔒 Sedang diedit oleh Anda    [Simpan]                       │
└─────────────────────────────────────────────────────────────┘
```

#### Metode B: Fishbone

UI menggunakan **React Flow** dengan 4 cabang preset (Manusia, Metode, Material, Lingkungan). User dapat menambah/edit node penyebab di tiap cabang.

```
                    ┌─────────────────────────┐
                    │  Capaian Numerasi 62    │
                    └────────┬────────────────┘
              MANUSIA        │           METODE
   ┌──── Guru kurang variatif─┤
   ├──── Motivasi siswa low ──┤    ├── Mengajar monoton ─┐
                              │    ├── Tidak ada SOP ───┤
                              │    │                     │
   ─────────────────────────► ●  ◄─────────────────────────
                              │    │                     │
                              ├── Buku kurang ──────────┤
                              ├── Alat peraga rusak ────┤
              MATERIAL        │          LINGKUNGAN
                              │
                    ┌─────────┴───────────────┐
                    │   Akar Masalah Terpilih │
                    │ - Guru kurang variatif  │
                    │ - Tidak ada SOP         │
                    └─────────────────────────┘
```

Aksi:
- Klik cabang → muncul popover untuk menambah penyebab.
- Klik node penyebab → toggle "tandai sebagai akar masalah".
- Drag & drop untuk reposisi (pure visual, tidak mengubah data).

#### Metode C: Pohon Masalah

UI hirarkis dengan React Flow:

```
        ┌───────────────────┐ ┌───────────────────┐
        │ Skor Numerasi     │ │ Siswa tidak suka  │   <- Daun (Gejala)
        │ rendah            │ │ matematika        │
        └─────────┬─────────┘ └────────┬──────────┘
                  │                    │
                  └──────────┬─────────┘
                             ▼
                  ┌─────────────────────────┐
                  │ Pembelajaran Numerasi   │      <- Batang (Masalah Utama)
                  │ tidak menarik           │
                  └─────────┬───────────────┘
                            │
              ┌─────────────┼──────────────┐
              ▼             ▼              ▼
       ┌──────────┐  ┌──────────┐   ┌──────────┐
       │ Metode   │  │ Guru     │   │ Tidak    │   <- Akar (Penyebab)
       │ kuno     │  │ kurang   │   │ ada alat │
       │          │  │ pelatihan│   │ peraga   │
       └──────────┘  └──────────┘   └──────────┘
```

#### Locking RCA

Setiap workspace RCA hanya bisa diedit oleh satu user pada satu waktu (soft lock 120 detik):
- Jika user lain membuka editor: ditampilkan banner "Sedang diedit oleh [Nama] (terakhir 30 detik lalu). [Refresh]".
- Superuser dapat klik "Override Lock" → audit log entry.

#### Submit Peta Akar Masalah

```
[TPMPS klik "Submit Peta Akar Masalah"]
    ├── Pre-check: setiap indikator prioritas punya RCA workspace
    ├── Pre-check: setiap RCA punya akar masalah terisi
    │
    ▼
refleksi_status: status='submitted'
    │
    ▼
[Notifikasi → KepSek, Pengawas]
    │
    ▼
[KepSek approve/reject di /refleksi/peta]
```

---

## Modul 3 — Benahi (Perencanaan & Pelaksanaan)

### 3.1 Tujuan

1. Mengubah akar masalah menjadi program aksi dengan format SMART.
2. Melakukan auto-routing antara RKT (tanpa biaya, berbasis aset) dan ARKAS (dengan biaya).
3. Mengelola pelaksanaan via Kanban Board.
4. Mendokumentasikan pelaksanaan dengan jurnal + foto bukti.

### 3.2 Halaman Daftar Program

```
/benahi/program
┌─────────────────────────────────────────────────────────────┐
│ Program Siklus 2025/2026                  [+ Tambah Program]│
├─────────────────────────────────────────────────────────────┤
│ FILTER: [Semua ▾] [RKT] [ARKAS] [Indikator ▾]                │
├─────────────────────────────────────────────────────────────┤
│ ┌────────────────────────────────────────────────────────┐  │
│ │ #1 Pelatihan Guru Numerasi Integratif       [ARKAS]    │  │
│ │ Indikator: A2 Numerasi | Target: 80% | Sep-Nov 2025    │  │
│ │ Anggaran: Rp 5.000.000 (BOS)                           │  │
│ │ Progress: 12/15 kegiatan ▓▓▓▓▓▓▓░ 80%                  │  │
│ │ [Detail] [Edit] [Hapus (draft)]                        │  │
│ └────────────────────────────────────────────────────────┘  │
│ ┌────────────────────────────────────────────────────────┐  │
│ │ #2 Pojok Baca Berbasis Komunitas             [RKT]     │  │
│ │ Indikator: A1 Literasi | Target: 90% | Aug-Des 2025    │  │
│ │ Aset: Modal Sosial, Modal Manusia                      │  │
│ │ Progress: 8/10 kegiatan ▓▓▓▓▓▓▓▓░ 80%                  │  │
│ └────────────────────────────────────────────────────────┘  │
│                                                              │
│        [Submit untuk Persetujuan Kepala Sekolah]             │
└─────────────────────────────────────────────────────────────┘
```

### 3.3 Form Buat Program (SMART)

```
┌─────────────────────────────────────────────────────────────┐
│ Buat Program                                                 │
├─────────────────────────────────────────────────────────────┤
│ Judul: [Pelatihan Guru Numerasi Integratif]                 │
│ Berdasarkan akar masalah dari RCA: ▾                        │
│ [A2 — Tidak ada alokasi anggaran pelatihan]                 │
│                                                              │
│ ── SMART ──────────────────────────────────────────         │
│ S — Specific (Spesifik):                                     │
│ [Pelatihan integrasi literasi-numerasi untuk 20 guru        │
│  selama 3 minggu di sekolah, difasilitasi oleh ahli...]     │
│                                                              │
│ M — Measurable (Terukur):                                    │
│ Target: [80] dengan unit [persen ▾]                          │
│ → 80% guru ikut pelatihan                                    │
│                                                              │
│ A — Achievable (Dapat Dicapai):                              │
│ ◉ Ya  ○ Tidak                                                │
│ Rasionalitas:                                                │
│ [Sekolah memiliki anggaran BOS dan pemateri internal...]    │
│                                                              │
│ R — Relevant (Indikator yang disasar):                       │
│ [A2 — Kemampuan Numerasi ▾]                                  │
│                                                              │
│ T — Time-bound:                                              │
│ Mulai: [2025-09-01]    Selesai: [2025-11-15]                │
│                                                              │
│ ── Routing ────────────────────────────────────────         │
│ ☑ Membutuhkan biaya (akan masuk ARKAS)                       │
│   Jumlah: [Rp 5.000.000]                                     │
│   Sumber: [Dana BOS ▾]                                       │
│   Deskripsi anggaran:                                        │
│   [Honorarium pemateri 2 jt, konsumsi 1.5 jt, ATK 1 jt...]  │
│                                                              │
│ ☐ Tanpa biaya (akan masuk RKT, wajib pilih aset di bawah)    │
│                                                              │
│ ── Pemetaan Aset (jika RKT) ────────────────────────         │
│ [+ Tambah Aset]                                              │
│ ─ Modal Manusia: [Guru penggerak literasi yang ada]          │
│ ─ Modal Sosial: [Komunitas baca dan paguyuban orang tua]     │
│                                                              │
│            [Batal]  [Simpan Draft]                           │
└─────────────────────────────────────────────────────────────┘
```

#### Validasi

- `smart_specific`: minimal 20 karakter.
- `smart_measurable_target`: > 0.
- `smart_measurable_unit`: enum.
- `smart_achievable_rationale`: minimal 20 karakter.
- `smart_relevant_indikator_id`: harus ada.
- `smart_timebound_end ≥ smart_timebound_start`.
- Jika `needs_budget = 1`: `budget_amount > 0`, `budget_description` tidak kosong, `budget_source` ada.
- Jika `needs_budget = 0`: minimal 1 entry di `program_aset`.

### 3.4 Kanban Board

```
/benahi/program/:id/kanban
┌─────────────────────────────────────────────────────────────┐
│ Pelatihan Guru Numerasi Integratif                           │
├─────────────────────────────────────────────────────────────┤
│  TO-DO (3)        │  IN-PROGRESS (2)  │  DONE (10)           │
│ ─────────────────│ ──────────────────│ ─────────────────── │
│ ┌──────────────┐ │ ┌───────────────┐│ ┌─────────────────┐  │
│ │Persiapan     │ │ │Sesi 2: Praktik││ │Pra-test guru   │  │
│ │bahan ajar    │ │ │PBL Numerasi   ││ │Tgl: 01/09/25   │  │
│ │@Bu Ani       │ │ │@Pak Joko      ││ │📷 3 bukti       │  │
│ │📅 12/09/25   │ │ │📅 20/09/25    ││ │✓ 03/09/25       │  │
│ └──────────────┘ │ └───────────────┘│ └─────────────────┘  │
│ ┌──────────────┐ │                  │ ┌─────────────────┐  │
│ │Konsumsi      │ │                  │ │Sesi 1: Materi  │  │
│ │@Pak Joko     │ │                  │ │@Bu Ani         │  │
│ │📅 15/09/25   │ │                  │ │📷 5 bukti       │  │
│ └──────────────┘ │                  │ │✓ 10/09/25       │  │
│                  │                  │ └─────────────────┘  │
│ [+ Tambah Tugas] │                  │                      │
└─────────────────────────────────────────────────────────────┘
```

#### Aksi

- TPMPS: tambah/edit/hapus kartu, assign ke user.
- Guru: drag kartu yang di-assign ke dirinya antar kolom.
- Klik kartu → buka detail + dokumentasi.

### 3.5 Detail Kegiatan & Dokumentasi (Mobile-First)

```
/benahi/kegiatan/:id (mobile view)
┌─────────────────────────┐
│ ← Pelatihan Numerasi    │
├─────────────────────────┤
│ Sesi 2: Praktik PBL     │
│ Numerasi                │
│                         │
│ PIC: @Pak Joko          │
│ Tenggat: 20 Sep 2025    │
│ Status: 🟡 In-Progress  │
│                         │
│ Deskripsi:              │
│ Praktik pembelajaran    │
│ berbasis masalah...     │
│                         │
│ ── Dokumentasi ──       │
│ + Tambah Jurnal         │
│                         │
│ ╭─ 18 Sep 2025 ─────╮   │
│ │ "Sesi pertama hari│   │
│ │ ini berjalan baik,│   │
│ │ siswa antusias..."│   │
│ │                   │   │
│ │ [📷] [📷] [📷]    │   │
│ │ [+ Foto] [+ PDF]  │   │
│ │ Link: drive.google│   │
│ ╰───────────────────╯   │
│                         │
│ [✓ Tandai Selesai]      │
└─────────────────────────┘
```

Upload foto:
1. Pilih file dari galeri/kamera.
2. Client compress: resize 1280px max, WebP, target ≤ 500 KB.
3. Tampilkan preview + tombol [Upload].
4. Upload langsung ke R2 via presigned URL.
5. Setelah confirm: muncul thumbnail di jurnal.

### 3.6 Submit Set Program

```
[TPMPS klik "Submit untuk Persetujuan"]
    ├── Pre-check: minimal 1 program valid
    ├── Pre-check: setiap program memiliki kegiatan minimal 1
    │
    ▼
benahi_status: status='submitted'
    │
    ▼
[Notif KepSek + Pengawas]
    │
    ▼
[KepSek approve/reject]
```

---

## Modul 4 — Monev (Monitoring dan Evaluasi)

### 4.1 Tujuan

Mengukur efektivitas program "Benahi" menggunakan kerangka **CIPP** (Context, Input, Process, Product).

### 4.2 Generate Instrumen

```
/monev/instrumen
┌─────────────────────────────────────────────────────────────┐
│ Instrumen Monev — Siklus 2025/2026                           │
│ [Generate Instrumen Otomatis]                                │
└─────────────────────────────────────────────────────────────┘
```

Saat klik "Generate Instrumen Otomatis":
- Untuk setiap program di siklus aktif, sistem buat `monev_instrumen` + `monev_item` dari template default.
- Idempotent: tidak duplikat jika sudah ada.

#### Template Pertanyaan Default (per program)

**Context (4 pertanyaan):**

1. Apakah program ini sesuai dengan akar masalah indikator [X]?
2. Apakah program ini selaras dengan visi-misi sekolah?
3. Apakah kebutuhan guru/siswa terpetakan dengan tepat?
4. Apakah kondisi awal (baseline) terdokumentasi dengan baik?

**Input (4 pertanyaan):**

1. Apakah SDM yang terlibat memiliki kompetensi memadai?
2. Apakah anggaran/aset tercukupi untuk pelaksanaan?
3. Apakah sarana-prasarana siap digunakan?
4. Apakah waktu yang dialokasikan realistis?

**Process (4 pertanyaan):**

1. Apakah pelaksanaan sesuai jadwal (T pada SMART)?
2. Apakah komunikasi antar pelaksana berjalan efektif?
3. Apakah ada hambatan yang diatasi tepat waktu?
4. Apakah dokumentasi pelaksanaan lengkap?

**Product (4 pertanyaan):**

1. Apakah target M (Measurable) tercapai?
2. Apakah dampak terlihat pada indikator [X]?
3. Apakah ada perubahan perilaku siswa/guru yang teramati?
4. Apakah hasil ini berkelanjutan?

Total: 16 pertanyaan per program. Skor 1-4 (Likert).

### 4.3 Halaman Pengisian Instrumen

```
/monev/instrumen/:id
┌─────────────────────────────────────────────────────────────┐
│ Monev: Pelatihan Guru Numerasi Integratif                    │
├─────────────────────────────────────────────────────────────┤
│ ── Context ──────────────────────────────────────           │
│ 1. Apakah program ini sesuai dengan akar masalah A2?         │
│    1 ○ 2 ○ 3 ○ 4 ●     Catatan: [Sangat sesuai...]          │
│                                                              │
│ 2. Apakah program selaras dengan visi-misi sekolah?          │
│    1 ○ 2 ○ 3 ● 4 ○                                           │
│                                                              │
│ ── Input ────────────────────────────────────────           │
│ ...                                                          │
│                                                              │
│ ── Process ──────────────────────────────────────           │
│ ...                                                          │
│                                                              │
│ ── Product ──────────────────────────────────────           │
│ ...                                                          │
│                                                              │
│ [Simpan Draft]                                               │
└─────────────────────────────────────────────────────────────┘
```

### 4.4 Dashboard Target vs Capaian

```
/monev/dashboard
┌─────────────────────────────────────────────────────────────┐
│ Dashboard Monev — Siklus 2025/2026                           │
├─────────────────────────────────────────────────────────────┤
│ Persentase Keterlaksanaan: 80% (40 dari 50 kegiatan Done)    │
│ ▓▓▓▓▓▓▓▓░░ 80%                                               │
│                                                              │
│ ── Per Program ──                                            │
│ ┌───────────────────────────────────────────────────────┐   │
│ │ Pelatihan Numerasi                Target: 80%          │   │
│ │ Capaian Kanban: 80% (12/15)                            │   │
│ │ Skor CIPP: C 3.5 | I 3.0 | P 2.8 | Pr 3.2             │   │
│ │ ▓▓▓▓▓▓▓░░ 80%                                          │   │
│ └───────────────────────────────────────────────────────┘   │
│ ┌───────────────────────────────────────────────────────┐   │
│ │ Pojok Baca                          Target: 90%        │   │
│ │ Capaian Kanban: 80% (8/10)                             │   │
│ │ Skor CIPP: C 3.0 | I 3.0 | P 3.5 | Pr 3.0              │   │
│ │ ▓▓▓▓▓▓▓░░ 80%   (Gap: 10%)                            │   │
│ └───────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 4.5 Hambatan & Rekomendasi

```
/monev/summary
┌─────────────────────────────────────────────────────────────┐
│ Hambatan & Rekomendasi — Siklus 2025/2026                    │
├─────────────────────────────────────────────────────────────┤
│ Hambatan (apa yang belum tercapai):                          │
│ [textarea]                                                   │
│ - Target Numerasi 80% baru tercapai 75% karena 2 guru        │
│   tidak ikut pelatihan akhir...                              │
│                                                              │
│ Rekomendasi untuk Siklus Berikutnya:                         │
│ [textarea]                                                   │
│ - Lanjutkan pelatihan numerasi dengan pendalaman PBL         │
│ - Tambah supervisi pasca-pelatihan                           │
│                                                              │
│        [Simpan]  [Submit untuk Persetujuan]                  │
└─────────────────────────────────────────────────────────────┘
```

### 4.6 Alur Approval

Sama dengan modul lainnya: TPMPS submit → KepSek approve/reject.

---

## Modul 5 — Berbagi Praktik Baik

### 5.1 Tujuan

1. Menggenerasi Laporan Evaluasi Diri (LED) dengan 1 klik.
2. Mendokumentasikan praktik baik dengan format STAR.
3. Mendapat apresiasi & komentar dari Pengawas.

### 5.2 Generator LED

```
/berbagi/led
┌─────────────────────────────────────────────────────────────┐
│ Laporan Evaluasi Diri (LED)                                  │
│ Siklus 2025/2026                                             │
├─────────────────────────────────────────────────────────────┤
│ ✅ M1 Identifikasi: approved                                 │
│ ✅ M2 Refleksi: approved                                     │
│ ✅ M3 Benahi: approved                                       │
│ ✅ M4 Monev: approved                                        │
│                                                              │
│ Ringkasan akan mencakup:                                     │
│ - Identitas Sekolah                                          │
│ - Capaian 6 indikator + 3 prioritas                          │
│ - Peta Akar Masalah (3 indikator)                            │
│ - Daftar program (RKT + ARKAS)                               │
│ - Hasil Monev CIPP per program                               │
│ - Praktik Baik yang dipublikasi                              │
│                                                              │
│            [⬇ Unduh LED PDF]                                 │
└─────────────────────────────────────────────────────────────┘
```

#### Implementasi

- Frontend memanggil `GET /api/berbagi/led/data?siklus_id=` → JSON bundle.
- Frontend render `<LEDDocument data={...}>` menggunakan `@react-pdf/renderer`.
- Trigger download via `<PDFDownloadLink>` atau `pdf().toBlob()`.

#### Struktur LED PDF

1. Sampul (logo, nama sekolah, NPSN, tahun ajaran).
2. Identitas Sekolah.
3. Ringkasan Eksekutif.
4. Bagian I: Identifikasi (tabel 6 indikator + Δ + status).
5. Bagian II: Refleksi (Peta Akar Masalah per indikator prioritas).
6. Bagian III: Benahi (daftar program, kegiatan, dokumentasi).
7. Bagian IV: Monev (skor CIPP + dashboard).
8. Bagian V: Praktik Baik (ringkasan STAR).
9. Lampiran: Daftar Hadir Refleksi Individu (jika dilampirkan).

### 5.3 Katalog Praktik Baik

```
/berbagi/praktik-baik
┌─────────────────────────────────────────────────────────────┐
│ Praktik Baik Sekolah                  [+ Tambah Praktik]    │
│ Siklus: [2025/2026 ▾]                                        │
├─────────────────────────────────────────────────────────────┤
│ ┌────────────────┐ ┌────────────────┐ ┌────────────────┐   │
│ │ [Foto utama]   │ │ [Foto utama]   │ │ [Foto utama]   │   │
│ │                │ │                │ │                │   │
│ │ Pojok Baca     │ │ PBL Numerasi   │ │ Iklim Kelas... │   │
│ │ Komunitas      │ │ Integratif     │ │                │   │
│ │ ─────────      │ │ ─────────      │ │ ─────────      │   │
│ │ Penulis: TPMPS │ │ Penulis: Bu Ani│ │ Penulis: Joko  │   │
│ │ ❤ 5  💬 3      │ │ ❤ 8  💬 5      │ │ ❤ 3  💬 1      │   │
│ │ [Recommended ★]│ │                │ │                │   │
│ └────────────────┘ └────────────────┘ └────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 5.4 Form Buat Praktik Baik (STAR)

```
┌─────────────────────────────────────────────────────────────┐
│ Tambah Praktik Baik                                          │
├─────────────────────────────────────────────────────────────┤
│ Judul: [Pojok Baca Komunitas]                                │
│ Terkait Program: [Pojok Baca Berbasis Komunitas ▾]           │
│                                                              │
│ ☐ Auto-fill dari modul terkait                               │
│                                                              │
│ S — Situasi:                                                 │
│ [Capaian literasi sekolah berada di skor 70...]             │
│ (auto-fill dari M1 prioritas + M2 RCA terkait)               │
│                                                              │
│ T — Tantangan:                                               │
│ [textarea — input manual]                                    │
│                                                              │
│ A — Aksi:                                                    │
│ [Membentuk pojok baca dengan partisipasi orang tua...]      │
│ (auto-fill dari M3 program + aset)                           │
│                                                              │
│ R — Refleksi (Hasil):                                        │
│ [Setelah 3 bulan, capaian literasi naik...]                 │
│ (auto-fill dari M4 dashboard skor terkait)                   │
│                                                              │
│ Foto Pendukung:                                              │
│ [+ Upload]                                                   │
│                                                              │
│        [Simpan Draft]  [Publikasikan]                        │
└─────────────────────────────────────────────────────────────┘
```

#### Auto-fill Logic

Server endpoint `POST /api/berbagi/praktik-baik/:id/auto-fill` mengembalikan:

```json
{
  "star_situasi_suggested": "Pada Identifikasi siklus 2025/2026, indikator A1 Literasi berskor [skor]... Berdasarkan Refleksi (RCA), akar masalah adalah [akar]...",
  "star_aksi_suggested": "Program [judul program] dilaksanakan dengan SMART target [M]. Aset yang didayagunakan: [list aset]. Kegiatan utama: [list kegiatan dengan jurnal terlama]...",
  "star_refleksi_suggested": "Hasil Monev menunjukkan keterlaksanaan [%]. Skor CIPP: Context [c], Input [i], Process [p], Product [pr]. [Hambatan & rekomendasi summary]"
}
```

User dapat memilih untuk menggunakan saran (klik tombol "Gunakan Saran") atau menulis dari nol.

### 5.5 Halaman Detail Praktik Baik

```
/berbagi/praktik-baik/:id
┌─────────────────────────────────────────────────────────────┐
│ ← Kembali                                                    │
│                                                              │
│ # Pojok Baca Komunitas                                       │
│ Oleh: TPMPS Sekolah XYZ | 12 Sep 2025 | ❤ 5 | 💬 3          │
│ Status: ● Dipublikasikan  [⭐ Recommended by Pengawas]      │
│                                                              │
│ [Foto utama]                                                 │
│                                                              │
│ ## Situasi                                                   │
│ Capaian literasi sekolah berada di skor 70...                │
│                                                              │
│ ## Tantangan                                                 │
│ ...                                                          │
│                                                              │
│ ## Aksi                                                      │
│ ...                                                          │
│                                                              │
│ ## Refleksi (Hasil)                                          │
│ ...                                                          │
│                                                              │
│ ── Foto Tambahan ──                                          │
│ [📷] [📷] [📷] [📷]                                          │
│                                                              │
│ ── Apresiasi & Komentar ──                                   │
│ ❤ Beri apresiasi (Anda belum)                                │
│                                                              │
│ ┌─ Pengawas Sekolah ──────────────────[Apresiasi Pengawas]┐ │
│ │ "Praktik yang menginspirasi! Saya merekomendasikan..."  │ │
│ │ 13 Sep 2025                                             │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                              │
│ ┌─ Bu Ani ────────────────────────────────────────────────┐ │
│ │ "Saya juga ingin coba di kelas saya..."                 │ │
│ └─────────────────────────────────────────────────────────┘ │
│   ↳ ┌─ TPMPS ────────────────────────────────────────────┐ │
│      │ "Ayo, kita diskusikan minggu depan..."             │ │
│      └────────────────────────────────────────────────────┘ │
│                                                              │
│ [Tulis komentar...]                                          │
└─────────────────────────────────────────────────────────────┘
```

### 5.6 Notifikasi Pengawas

Saat praktik baik dipublikasikan:
- Notifikasi in-app + email ke semua user role `pengawas`.
- Pengawas membuka URL → menulis komentar khusus dengan flag `is_apresiasi = 1`.
- Komentar `is_apresiasi` tampil dengan badge khusus.

---

## Aturan Antar-Modul (Linear Progression Rinci)

| Modul | Pre-condition (untuk non-superuser) |
|---|---|
| M1 | Siklus aktif tersedia + SK TPMPS terupload |
| M2 | M1.identifikasi_status.status = 'approved' |
| M3 | M2.refleksi_status.status = 'approved' |
| M4 | M3.benahi_status.status = 'approved' |
| M5 — LED | M4.monev_summary.status = 'approved' |
| M5 — Praktik Baik | M3.benahi_status.status = 'approved' (cukup, tidak butuh M4) |

Saat pre-condition tidak terpenuhi:

- Tab modul muncul disabled di sidebar.
- Akses URL langsung → halaman menampilkan banner: "Modul ini terkunci. Selesaikan [Modul Sebelumnya] terlebih dahulu."

Superuser dapat mengakses semua modul kapan saja (override). Setiap aksi Superuser yang melewati progression tercatat di `audit_log` dengan flag `state_override = true`.

---

## Aturan Antar-Siklus (Historical Read-Only)

- Siklus dengan `status = 'selesai'`:
  - Semua endpoint update mengembalikan 409 (`STATE_INVALID`) untuk non-superuser.
  - Halaman frontend tampilkan banner "Siklus ini telah ditutup. Mode baca-saja."
  - Komentar baru pada modul siklus selesai tetap dimungkinkan (sebagai catatan retrospektif), tapi tidak ada notifikasi.
  - Praktik baik dari siklus selesai tetap bisa diapresiasi.
- Superuser dapat mengubah data siklus selesai untuk koreksi (audit dengan flag).

---

## Notifikasi Detail

Lihat tabel di [docs/03-rbac-matrix.md](03-rbac-matrix.md#4-trigger-notifikasi).

Setiap notifikasi:
- Disimpan di `notifications`.
- Trigger badge bell di header (polling 30 detik).
- Email opsional jika user punya `email` dan event termasuk daftar yang di-emailkan (approval & assignment saja).
