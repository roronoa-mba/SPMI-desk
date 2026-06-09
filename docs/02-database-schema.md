# 02 — Database Schema (Cloudflare D1 / SQLite)

> Skema lengkap basis data untuk aplikasi SPMI. Menggunakan SQLite (D1). Semua tabel diakses melalui Drizzle ORM dengan migrasi yang reproducible.

---

## 1. Konvensi Umum

| Konvensi | Detail |
|---|---|
| Primary key | `TEXT` berisi nanoid 21 karakter (`id`). Dipilih dibanding UUID karena lebih pendek dan tetap collision-resistant. |
| Timestamp | `TEXT` ISO 8601 (`datetime('now')` di SQLite). Dibungkus helper Drizzle agar muncul sebagai `Date` di TypeScript. |
| Boolean | `INTEGER` (0/1). SQLite tidak punya tipe boolean native. |
| Soft delete | Kolom `deleted_at TEXT NULL`. Hanya untuk tabel pilihan (lihat detail). |
| Versioning | Kolom `version INTEGER DEFAULT 1` untuk optimistic locking. |
| Audit | Setiap mutasi penting menulis ke `audit_log`. |
| Foreign key | `ON DELETE` umumnya `RESTRICT`. `ON DELETE CASCADE` hanya untuk tabel anak yang tidak punya makna sendiri (mis. `program_aset`). |
| Index | Setiap FK punya index. Kolom yang sering di-`WHERE` punya index khusus. |

---

## 2. ERD (Conceptual)

```
┌──────────┐     ┌──────────────┐
│  users   │◀────│  sessions    │
└────┬─────┘     └──────────────┘
     │
     │ 1..N created_by, approved_by, assigned_to, dst.
     │
     ▼
┌──────────┐
│ siklus   │── 1 ──┬── M1: capaian_indikator (per indikator)
└──────────┘       │           └── identifikasi_status (1:1 per siklus)
                   │
                   ├── M2: refleksi_period ──── refleksi_individu (per user)
                   │       rca_workspace (per indikator prioritas)
                   │       refleksi_status (1:1 per siklus)
                   │
                   ├── M3: program ── program_aset (jika RKT)
                   │       │       └── kegiatan ── dokumentasi
                   │       └── benahi_status (1:1 per siklus)
                   │
                   ├── M4: monev_instrumen ── monev_item
                   │       └── monev_summary (1:1 per siklus)
                   │
                   └── M5: praktik_baik

(Cross-cutting)
school_info (1 row), indikator_master (seed),
comments (polymorphic), notifications (per user),
attachments (polymorphic metadata file R2),
audit_log
```

---

## 3. Tabel: Auth & User Management

### `users`

```sql
CREATE TABLE users (
  id              TEXT PRIMARY KEY,
  username        TEXT NOT NULL UNIQUE,           -- lowercase, alfanumerik + _
  password_hash   TEXT NOT NULL,                  -- format: pbkdf2$<iter>$<salt_hex>$<hash_hex>
  must_change_password INTEGER NOT NULL DEFAULT 1,
  name            TEXT NOT NULL,
  email           TEXT,                           -- opsional, untuk notif email
  role            TEXT NOT NULL,                  -- 'superuser'|'kepala_sekolah'|'tpmps'|'guru'|'pengawas'
  jabatan         TEXT,                           -- bebas, mis. "Wakil Kurikulum"
  is_active       INTEGER NOT NULL DEFAULT 1,
  last_login_at   TEXT,
  created_by      TEXT REFERENCES users(id),
  created_at      TEXT NOT NULL DEFAULT (datetime('now')),
  updated_at      TEXT NOT NULL DEFAULT (datetime('now')),
  CHECK (role IN ('superuser','kepala_sekolah','tpmps','guru','pengawas')),
  CHECK (is_active IN (0,1)),
  CHECK (must_change_password IN (0,1))
);

CREATE INDEX idx_users_role ON users(role);
CREATE INDEX idx_users_active ON users(is_active);
```

**Aturan:**

- Hanya Superuser yang dapat membuat/mengubah `users`.
- `password_hash` menggunakan PBKDF2 SHA-256 dengan minimum 100.000 iterasi dan salt 16 byte.
- `must_change_password = 1` saat user dibuat. Setelah login pertama, user wajib mengubah password.
- Hanya boleh ada **maksimal 1 user dengan role `kepala_sekolah`** dalam satu instance — divalidasi di service layer (bukan DB constraint, agar Superuser bisa transisi).
- Maksimal 1 Superuser direkomendasikan, tetapi tidak dipaksa di level DB.

### `sessions`

```sql
CREATE TABLE sessions (
  id              TEXT PRIMARY KEY,
  user_id         TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  token_hash      TEXT NOT NULL UNIQUE,           -- SHA-256 dari token, bukan token plaintext
  ip_address      TEXT,
  user_agent      TEXT,
  expires_at      TEXT NOT NULL,
  created_at      TEXT NOT NULL DEFAULT (datetime('now')),
  last_used_at    TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE INDEX idx_sessions_token_hash ON sessions(token_hash);
CREATE INDEX idx_sessions_user_id ON sessions(user_id);
CREATE INDEX idx_sessions_expires ON sessions(expires_at);
```

**Aturan:**

- Token plaintext **tidak pernah disimpan**. Hanya hash-nya.
- Saat verifikasi, hash token dari cookie dan bandingkan dengan `token_hash`.
- Cron-like cleanup (atau lazy delete saat insert baru) untuk session yang expired.

---

## 4. Tabel: School Info & Siklus

### `school_info`

```sql
CREATE TABLE school_info (
  id              TEXT PRIMARY KEY,
  npsn            TEXT,
  nama            TEXT NOT NULL,
  jenjang         TEXT,                           -- 'SD'|'SMP'|'SMA'|'SMK'|'lainnya'
  alamat          TEXT,
  kelurahan       TEXT,
  kecamatan       TEXT,
  kota_kabupaten  TEXT,
  provinsi        TEXT,
  kode_pos        TEXT,
  telepon         TEXT,
  email           TEXT,
  website         TEXT,
  kepala_sekolah_user_id TEXT REFERENCES users(id),
  sk_tpmps_url    TEXT,                           -- R2 URL
  sk_tpmps_uploaded_at TEXT,
  logo_url        TEXT,
  updated_by      TEXT REFERENCES users(id),
  updated_at      TEXT NOT NULL DEFAULT (datetime('now'))
);
```

**Aturan:**

- Hanya satu baris (singleton). Service layer memastikan tidak ada baris kedua.
- Modul operasional terkunci jika `sk_tpmps_url` belum terisi.
- Hanya Superuser dan TPMPS yang dapat mengubah.

### `siklus`

```sql
CREATE TABLE siklus (
  id              TEXT PRIMARY KEY,
  tahun_ajaran    TEXT NOT NULL UNIQUE,           -- '2025/2026'
  label           TEXT,                           -- 'Siklus SPMI 2025/2026'
  status          TEXT NOT NULL DEFAULT 'aktif',  -- 'aktif'|'selesai'
  is_active       INTEGER NOT NULL DEFAULT 0,     -- hanya 1 baris boleh 1
  catatan         TEXT,
  created_by      TEXT NOT NULL REFERENCES users(id),
  created_at      TEXT NOT NULL DEFAULT (datetime('now')),
  closed_by       TEXT REFERENCES users(id),
  closed_at       TEXT,
  CHECK (status IN ('aktif','selesai')),
  CHECK (is_active IN (0,1))
);

CREATE UNIQUE INDEX idx_siklus_active ON siklus(is_active) WHERE is_active = 1;
```

**Aturan:**

- Index parsial memastikan hanya 1 siklus aktif pada satu waktu (level DB).
- Setelah `status = 'selesai'`, semua data terkait siklus tersebut menjadi read-only (di-enforce di service layer).
- Hanya Superuser yang bisa membuat siklus baru atau menutup siklus.

---

## 5. Tabel: Modul 1 — Identifikasi

### `indikator_master`

```sql
CREATE TABLE indikator_master (
  id              TEXT PRIMARY KEY,
  kode            TEXT NOT NULL UNIQUE,           -- 'A1','A2',...
  nama            TEXT NOT NULL,
  deskripsi       TEXT,
  urutan          INTEGER NOT NULL,
  is_active       INTEGER NOT NULL DEFAULT 1
);

CREATE INDEX idx_indikator_urutan ON indikator_master(urutan);
```

**Seed (6 indikator wajib):**

| kode | nama | urutan |
|---|---|---|
| A1 | Kemampuan Literasi | 1 |
| A2 | Kemampuan Numerasi | 2 |
| A3 | Karakter | 3 |
| A4 | Kualitas Pembelajaran | 4 |
| A5 | Iklim Keamanan Satuan Pendidikan | 5 |
| A6 | Iklim Kebinekaan | 6 |

### `capaian_indikator`

```sql
CREATE TABLE capaian_indikator (
  id              TEXT PRIMARY KEY,
  siklus_id       TEXT NOT NULL REFERENCES siklus(id) ON DELETE CASCADE,
  indikator_id    TEXT NOT NULL REFERENCES indikator_master(id),
  skor_tahun_ini  REAL,
  skor_tahun_lalu REAL,
  delta           REAL,                           -- skor_tahun_ini - skor_tahun_lalu
  status_warna    TEXT,                           -- 'merah'|'kuning'|'hijau'
  catatan         TEXT,
  is_prioritas    INTEGER NOT NULL DEFAULT 0,
  prioritas_urutan INTEGER,                       -- 1,2,3 untuk urutan prioritas
  updated_by      TEXT REFERENCES users(id),
  updated_at      TEXT NOT NULL DEFAULT (datetime('now')),
  UNIQUE (siklus_id, indikator_id),
  CHECK (status_warna IS NULL OR status_warna IN ('merah','kuning','hijau')),
  CHECK (is_prioritas IN (0,1))
);

CREATE INDEX idx_capaian_siklus ON capaian_indikator(siklus_id);
CREATE INDEX idx_capaian_prioritas ON capaian_indikator(siklus_id, is_prioritas);
```

**Aturan:**

- Saat siklus baru dibuat, sistem otomatis insert 6 baris kosong (1 per indikator).
- `skor_tahun_lalu` otomatis di-isi dari `capaian_indikator.skor_tahun_ini` siklus sebelumnya jika ada.
- `delta` dihitung di service layer saat update.
- `status_warna` ditentukan dengan threshold konfigurable (default: <60 merah, 60-80 kuning, >80 hijau). Threshold disimpan sebagai konstanta aplikasi, dapat dipindah ke `app_config` di masa depan.
- Maksimal 3 baris per `siklus_id` boleh punya `is_prioritas = 1`.

### `identifikasi_status`

```sql
CREATE TABLE identifikasi_status (
  id              TEXT PRIMARY KEY,
  siklus_id       TEXT NOT NULL UNIQUE REFERENCES siklus(id) ON DELETE CASCADE,
  status          TEXT NOT NULL DEFAULT 'draft',  -- 'draft'|'submitted'|'approved'|'rejected'
  catatan_rejection TEXT,
  submitted_by    TEXT REFERENCES users(id),
  submitted_at    TEXT,
  approved_by     TEXT REFERENCES users(id),
  approved_at     TEXT,
  CHECK (status IN ('draft','submitted','approved','rejected'))
);
```

---

## 6. Tabel: Modul 2 — Refleksi

### `refleksi_period`

```sql
CREATE TABLE refleksi_period (
  id              TEXT PRIMARY KEY,
  siklus_id       TEXT NOT NULL REFERENCES siklus(id) ON DELETE CASCADE,
  judul           TEXT NOT NULL,
  pengantar       TEXT,
  pertanyaan_json TEXT NOT NULL,                  -- JSON: [{id, label, type, required}]
  status          TEXT NOT NULL DEFAULT 'draft',  -- 'draft'|'open'|'closed'
  opened_at       TEXT,
  closed_at       TEXT,
  created_by      TEXT NOT NULL REFERENCES users(id),
  created_at      TEXT NOT NULL DEFAULT (datetime('now')),
  CHECK (status IN ('draft','open','closed'))
);

CREATE INDEX idx_refleksi_period_siklus ON refleksi_period(siklus_id);
```

**Struktur `pertanyaan_json`:**

```json
[
  {
    "id": "q1",
    "label": "Apakah strategi pembelajaran literasi yang Anda terapkan efektif?",
    "type": "textarea",
    "required": true
  },
  {
    "id": "q2",
    "label": "Faktor apa yang menghambat pencapaian literasi siswa?",
    "type": "textarea",
    "required": false
  }
]
```

### `refleksi_individu`

```sql
CREATE TABLE refleksi_individu (
  id              TEXT PRIMARY KEY,
  period_id       TEXT NOT NULL REFERENCES refleksi_period(id) ON DELETE CASCADE,
  user_id         TEXT NOT NULL REFERENCES users(id),
  jawaban_json    TEXT NOT NULL,                  -- JSON: {q1: "...", q2: "..."}
  submitted_at    TEXT NOT NULL DEFAULT (datetime('now')),
  UNIQUE (period_id, user_id)
);

CREATE INDEX idx_refleksi_individu_period ON refleksi_individu(period_id);
CREATE INDEX idx_refleksi_individu_user ON refleksi_individu(user_id);
```

**Aturan:**

- Satu user hanya bisa submit satu kali per period (UNIQUE constraint).
- Jika user ingin mengubah, gunakan UPDATE (bukan insert baru).
- Update hanya boleh saat `period.status = 'open'`.

### `rca_workspace`

```sql
CREATE TABLE rca_workspace (
  id              TEXT PRIMARY KEY,
  siklus_id       TEXT NOT NULL REFERENCES siklus(id) ON DELETE CASCADE,
  indikator_id    TEXT NOT NULL REFERENCES indikator_master(id),
  metode          TEXT NOT NULL,                  -- '5whys'|'fishbone'|'pohon_masalah'
  judul_masalah   TEXT NOT NULL,                  -- diisi otomatis dari indikator prioritas
  data_json       TEXT NOT NULL,                  -- struktur per metode (lihat below)
  catatan_konteks TEXT,                           -- "cerita di balik data"
  version         INTEGER NOT NULL DEFAULT 1,
  locked_by       TEXT REFERENCES users(id),
  locked_at       TEXT,
  locked_until    TEXT,                           -- soft lock TTL
  created_by      TEXT NOT NULL REFERENCES users(id),
  created_at      TEXT NOT NULL DEFAULT (datetime('now')),
  updated_by      TEXT REFERENCES users(id),
  updated_at      TEXT NOT NULL DEFAULT (datetime('now')),
  UNIQUE (siklus_id, indikator_id),
  CHECK (metode IN ('5whys','fishbone','pohon_masalah'))
);
```

**Struktur `data_json` per metode:**

**5 Whys:**

```json
{
  "masalah": "Capaian Literasi rendah",
  "whys": [
    "Mengapa capaian literasi rendah? — Karena pembelajaran membosankan",
    "Mengapa pembelajaran membosankan? — Karena guru kurang variatif",
    "Mengapa guru kurang variatif? — Karena kurang pelatihan",
    "Mengapa kurang pelatihan? — Karena alokasi anggaran rendah",
    "Mengapa alokasi anggaran rendah? — Karena tidak diprioritaskan"
  ],
  "akar_masalah": "Tidak diprioritaskan dalam perencanaan anggaran"
}
```

**Fishbone (4 cabang wajib):**

```json
{
  "masalah_utama": "Capaian Literasi rendah",
  "kategori": {
    "manusia": [
      "Kompetensi guru bahasa Indonesia kurang",
      "Motivasi siswa rendah"
    ],
    "metode": [
      "Cara mengajar monoton",
      "Tidak ada SOP literasi"
    ],
    "material": [
      "Buku bacaan kurang",
      "Pojok baca tidak tertata"
    ],
    "lingkungan": [
      "Kelas bising",
      "Pencahayaan kurang"
    ]
  },
  "akar_masalah_terpilih": ["Kompetensi guru bahasa Indonesia kurang", "Tidak ada SOP literasi"]
}
```

**Pohon Masalah (3 level):**

```json
{
  "daun_gejala": [
    "Skor literasi turun",
    "Siswa tidak suka membaca"
  ],
  "batang_masalah_utama": "Budaya literasi sekolah rendah",
  "akar_penyebab": [
    "Kurang fasilitas baca",
    "Guru kurang teladan baca",
    "Orangtua tidak mendukung"
  ]
}
```

### `refleksi_status`

```sql
CREATE TABLE refleksi_status (
  id              TEXT PRIMARY KEY,
  siklus_id       TEXT NOT NULL UNIQUE REFERENCES siklus(id) ON DELETE CASCADE,
  status          TEXT NOT NULL DEFAULT 'draft',
  catatan_rejection TEXT,
  submitted_by    TEXT REFERENCES users(id),
  submitted_at    TEXT,
  approved_by     TEXT REFERENCES users(id),
  approved_at     TEXT,
  CHECK (status IN ('draft','submitted','approved','rejected'))
);
```

---

## 7. Tabel: Modul 3 — Benahi

### `program`

```sql
CREATE TABLE program (
  id              TEXT PRIMARY KEY,
  siklus_id       TEXT NOT NULL REFERENCES siklus(id) ON DELETE CASCADE,
  rca_workspace_id TEXT REFERENCES rca_workspace(id),
  judul           TEXT NOT NULL,

  -- SMART
  smart_specific  TEXT NOT NULL,
  smart_measurable_target REAL NOT NULL,
  smart_measurable_unit TEXT NOT NULL,            -- 'persen'|'jumlah'|'skor'|'rasio'
  smart_achievable_flag INTEGER NOT NULL,         -- 1=ya, 0=tidak
  smart_achievable_rationale TEXT NOT NULL,
  smart_relevant_indikator_id TEXT NOT NULL REFERENCES indikator_master(id),
  smart_timebound_start TEXT NOT NULL,            -- YYYY-MM-DD
  smart_timebound_end   TEXT NOT NULL,            -- YYYY-MM-DD

  -- Routing
  needs_budget    INTEGER NOT NULL DEFAULT 0,     -- 0=RKT, 1=ARKAS
  budget_amount   REAL,
  budget_description TEXT,
  budget_source   TEXT,                           -- 'BOS'|'Sumbangan'|'CSR'|'Lainnya'

  -- Lock
  version         INTEGER NOT NULL DEFAULT 1,
  locked_by       TEXT REFERENCES users(id),
  locked_at       TEXT,
  locked_until    TEXT,

  -- Audit
  created_by      TEXT NOT NULL REFERENCES users(id),
  created_at      TEXT NOT NULL DEFAULT (datetime('now')),
  updated_by      TEXT REFERENCES users(id),
  updated_at      TEXT NOT NULL DEFAULT (datetime('now')),

  CHECK (needs_budget IN (0,1)),
  CHECK (smart_achievable_flag IN (0,1)),
  CHECK (smart_measurable_unit IN ('persen','jumlah','skor','rasio')),
  CHECK (smart_measurable_target >= 0),
  CHECK (smart_timebound_end >= smart_timebound_start)
);

CREATE INDEX idx_program_siklus ON program(siklus_id);
CREATE INDEX idx_program_indikator ON program(smart_relevant_indikator_id);
CREATE INDEX idx_program_routing ON program(siklus_id, needs_budget);
```

**Aturan:**

- Jika `needs_budget = 1`, `budget_amount` wajib > 0.
- Jika `needs_budget = 0`, minimal harus ada 1 baris di `program_aset` (di-enforce di service layer).

### `program_aset`

```sql
CREATE TABLE program_aset (
  id              TEXT PRIMARY KEY,
  program_id      TEXT NOT NULL REFERENCES program(id) ON DELETE CASCADE,
  jenis_modal     TEXT NOT NULL,
  deskripsi       TEXT NOT NULL,
  created_at      TEXT NOT NULL DEFAULT (datetime('now')),
  CHECK (jenis_modal IN (
    'manusia','sosial','fisik','lingkungan_alam',
    'finansial','politik','agama_budaya'
  ))
);

CREATE INDEX idx_program_aset_program ON program_aset(program_id);
```

**Seed `7 Modal Utama` (sebagai konstanta aplikasi):**

| jenis_modal | label | deskripsi |
|---|---|---|
| `manusia` | Modal Manusia | Pengetahuan, keterampilan guru penggerak, siswa berprestasi, orang tua ahli |
| `sosial` | Modal Sosial | Norma, aturan, komunitas belajar (KKG/MGMP), paguyuban, kemitraan |
| `fisik` | Modal Fisik | Bangunan, ruang kelas, perpustakaan, laboratorium, sarana olahraga |
| `lingkungan_alam` | Modal Lingkungan/Alam | Potensi alam sekitar, taman, kebun, geografi |
| `finansial` | Modal Finansial | Dana BOS, sumbangan sukarela/CSR, koperasi |
| `politik` | Modal Politik | Relasi/kemitraan dengan instansi (Puskesmas, Polsek, Kepala Desa) |
| `agama_budaya` | Modal Agama dan Budaya | Tokoh agama, tradisi kearifan lokal, sanggar seni |

### `kegiatan`

```sql
CREATE TABLE kegiatan (
  id              TEXT PRIMARY KEY,
  program_id      TEXT NOT NULL REFERENCES program(id) ON DELETE CASCADE,
  judul           TEXT NOT NULL,
  deskripsi       TEXT,
  assigned_to     TEXT REFERENCES users(id),
  kanban_status   TEXT NOT NULL DEFAULT 'todo',   -- 'todo'|'in_progress'|'done'
  due_date        TEXT,
  completed_at    TEXT,
  urutan          INTEGER NOT NULL DEFAULT 0,
  created_by      TEXT NOT NULL REFERENCES users(id),
  created_at      TEXT NOT NULL DEFAULT (datetime('now')),
  updated_at      TEXT NOT NULL DEFAULT (datetime('now')),
  CHECK (kanban_status IN ('todo','in_progress','done'))
);

CREATE INDEX idx_kegiatan_program ON kegiatan(program_id);
CREATE INDEX idx_kegiatan_assigned ON kegiatan(assigned_to);
CREATE INDEX idx_kegiatan_status ON kegiatan(program_id, kanban_status);
```

### `dokumentasi`

```sql
CREATE TABLE dokumentasi (
  id              TEXT PRIMARY KEY,
  kegiatan_id     TEXT NOT NULL REFERENCES kegiatan(id) ON DELETE CASCADE,
  user_id         TEXT NOT NULL REFERENCES users(id),
  jurnal          TEXT,
  link_dokumen    TEXT,
  created_at      TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE INDEX idx_dokumentasi_kegiatan ON dokumentasi(kegiatan_id);
```

> Foto bukti tidak disimpan di tabel ini — ada di `attachments` dengan `module_type = 'kegiatan'`, `module_ref_id = kegiatan.id`.

### `benahi_status`

```sql
CREATE TABLE benahi_status (
  id              TEXT PRIMARY KEY,
  siklus_id       TEXT NOT NULL UNIQUE REFERENCES siklus(id) ON DELETE CASCADE,
  status          TEXT NOT NULL DEFAULT 'draft',
  catatan_rejection TEXT,
  submitted_by    TEXT REFERENCES users(id),
  submitted_at    TEXT,
  approved_by     TEXT REFERENCES users(id),
  approved_at     TEXT,
  CHECK (status IN ('draft','submitted','approved','rejected'))
);
```

---

## 8. Tabel: Modul 4 — Monev

### `monev_instrumen`

```sql
CREATE TABLE monev_instrumen (
  id              TEXT PRIMARY KEY,
  siklus_id       TEXT NOT NULL REFERENCES siklus(id) ON DELETE CASCADE,
  program_id      TEXT NOT NULL REFERENCES program(id) ON DELETE CASCADE,
  generated_at    TEXT NOT NULL DEFAULT (datetime('now')),
  generated_by    TEXT NOT NULL REFERENCES users(id),
  UNIQUE (siklus_id, program_id)
);

CREATE INDEX idx_monev_instrumen_siklus ON monev_instrumen(siklus_id);
```

**Aturan:**

- Satu instrumen per program. Generated otomatis saat TPMPS klik "Generate Instrumen Monev" untuk siklus aktif.
- Pertanyaan default per aspek CIPP di-template di service layer (lihat `docs/05-modul-spec.md`).

### `monev_item`

```sql
CREATE TABLE monev_item (
  id              TEXT PRIMARY KEY,
  instrumen_id    TEXT NOT NULL REFERENCES monev_instrumen(id) ON DELETE CASCADE,
  aspek_cipp      TEXT NOT NULL,                  -- 'context'|'input'|'process'|'product'
  pertanyaan      TEXT NOT NULL,
  skor            INTEGER,                        -- 1-4 (Likert)
  catatan         TEXT,
  urutan          INTEGER NOT NULL DEFAULT 0,
  updated_by      TEXT REFERENCES users(id),
  updated_at      TEXT,
  CHECK (aspek_cipp IN ('context','input','process','product')),
  CHECK (skor IS NULL OR (skor BETWEEN 1 AND 4))
);

CREATE INDEX idx_monev_item_instrumen ON monev_item(instrumen_id);
CREATE INDEX idx_monev_item_aspek ON monev_item(instrumen_id, aspek_cipp);
```

### `monev_summary`

```sql
CREATE TABLE monev_summary (
  id              TEXT PRIMARY KEY,
  siklus_id       TEXT NOT NULL UNIQUE REFERENCES siklus(id) ON DELETE CASCADE,
  persen_keterlaksanaan REAL,                     -- auto-calc dari kanban Done %
  skor_context    REAL,                           -- avg skor aspek context
  skor_input      REAL,
  skor_process    REAL,
  skor_product    REAL,
  hambatan        TEXT NOT NULL DEFAULT '',
  rekomendasi     TEXT NOT NULL DEFAULT '',
  status          TEXT NOT NULL DEFAULT 'draft',
  catatan_rejection TEXT,
  submitted_by    TEXT REFERENCES users(id),
  submitted_at    TEXT,
  approved_by     TEXT REFERENCES users(id),
  approved_at     TEXT,
  updated_at      TEXT NOT NULL DEFAULT (datetime('now')),
  CHECK (status IN ('draft','submitted','approved','rejected'))
);
```

---

## 9. Tabel: Modul 5 — Berbagi

### `praktik_baik`

```sql
CREATE TABLE praktik_baik (
  id              TEXT PRIMARY KEY,
  siklus_id       TEXT NOT NULL REFERENCES siklus(id) ON DELETE CASCADE,
  program_id      TEXT REFERENCES program(id),    -- opsional, jika dari program tertentu
  author_id       TEXT NOT NULL REFERENCES users(id),
  judul           TEXT NOT NULL,

  -- Format STAR
  star_situasi    TEXT NOT NULL,
  star_tantangan  TEXT NOT NULL,
  star_aksi       TEXT NOT NULL,
  star_refleksi   TEXT NOT NULL,                  -- hasil & pembelajaran

  status          TEXT NOT NULL DEFAULT 'draft',  -- 'draft'|'published'
  published_at    TEXT,
  view_count      INTEGER NOT NULL DEFAULT 0,
  apresiasi_count INTEGER NOT NULL DEFAULT 0,     -- denormalisasi dari comments tipe 'apresiasi'

  created_at      TEXT NOT NULL DEFAULT (datetime('now')),
  updated_at      TEXT NOT NULL DEFAULT (datetime('now')),
  CHECK (status IN ('draft','published'))
);

CREATE INDEX idx_praktik_baik_siklus ON praktik_baik(siklus_id);
CREATE INDEX idx_praktik_baik_author ON praktik_baik(author_id);
CREATE INDEX idx_praktik_baik_status ON praktik_baik(status);
```

> Foto pendukung di `attachments` dengan `module_type = 'praktik_baik'`.

---

## 10. Tabel Cross-Module

### `comments`

```sql
CREATE TABLE comments (
  id              TEXT PRIMARY KEY,
  module_type     TEXT NOT NULL,                  -- lihat enum module_type
  module_ref_id   TEXT NOT NULL,
  user_id         TEXT NOT NULL REFERENCES users(id),
  parent_id       TEXT REFERENCES comments(id) ON DELETE CASCADE,
  content         TEXT NOT NULL,
  is_apresiasi    INTEGER NOT NULL DEFAULT 0,     -- khusus praktik baik
  created_at      TEXT NOT NULL DEFAULT (datetime('now')),
  updated_at      TEXT,
  deleted_at      TEXT,
  CHECK (module_type IN (
    'identifikasi','refleksi_period','refleksi_individu','rca',
    'program','kegiatan','dokumentasi',
    'monev_instrumen','monev_summary',
    'praktik_baik','school_info'
  )),
  CHECK (is_apresiasi IN (0,1))
);

CREATE INDEX idx_comments_module ON comments(module_type, module_ref_id);
CREATE INDEX idx_comments_user ON comments(user_id);
CREATE INDEX idx_comments_parent ON comments(parent_id);
```

### `notifications`

```sql
CREATE TABLE notifications (
  id              TEXT PRIMARY KEY,
  user_id         TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  type            TEXT NOT NULL,                  -- enum notification_type
  title           TEXT NOT NULL,
  message         TEXT,
  module_type     TEXT,
  module_ref_id   TEXT,
  url_path        TEXT,                           -- in-app deep link
  is_read         INTEGER NOT NULL DEFAULT 0,
  created_at      TEXT NOT NULL DEFAULT (datetime('now')),
  read_at         TEXT,
  CHECK (is_read IN (0,1)),
  CHECK (type IN (
    'approval_needed','approved','rejected',
    'task_assigned','task_completed',
    'comment_received','apresiasi_received',
    'refleksi_period_open','refleksi_period_close',
    'praktik_baik_published','password_changed','siklus_activated'
  ))
);

CREATE INDEX idx_notifications_user ON notifications(user_id, is_read);
CREATE INDEX idx_notifications_created ON notifications(created_at);
```

### `attachments`

```sql
CREATE TABLE attachments (
  id              TEXT PRIMARY KEY,
  module_type     TEXT NOT NULL,
  module_ref_id   TEXT NOT NULL,
  file_path       TEXT NOT NULL,                  -- path di R2
  file_name       TEXT NOT NULL,                  -- nama asli (sanitized)
  file_size       INTEGER NOT NULL,               -- bytes
  mime_type       TEXT NOT NULL,
  uploaded_by     TEXT NOT NULL REFERENCES users(id),
  uploaded_at     TEXT NOT NULL DEFAULT (datetime('now')),
  deleted_at      TEXT,                           -- soft delete; lazy purge from R2
  CHECK (module_type IN (
    'sk_tpmps','rapor_lampiran','rca','kegiatan',
    'dokumentasi','praktik_baik','school_logo'
  )),
  CHECK (file_size > 0)
);

CREATE INDEX idx_attachments_module ON attachments(module_type, module_ref_id);
CREATE INDEX idx_attachments_uploaded_by ON attachments(uploaded_by);
```

**Konvensi path R2:**

```
{module_type}/{siklus_id|"_global"}/{module_ref_id}/{nanoid}-{slug}.{ext}

Contoh:
  sk_tpmps/_global/school_info/abc123-sk-tpmps.pdf
  rapor_lampiran/sik_2025/cap_xyz/abc123-rapor-2025.pdf
  kegiatan/sik_2025/keg_xyz/abc123-foto-pelatihan.webp
```

### `audit_log`

```sql
CREATE TABLE audit_log (
  id              TEXT PRIMARY KEY,
  user_id         TEXT REFERENCES users(id),
  action          TEXT NOT NULL,                  -- enum action
  module_type     TEXT,
  module_ref_id   TEXT,
  detail_json     TEXT,                           -- diff atau ringkasan
  ip_address      TEXT,
  user_agent      TEXT,
  created_at      TEXT NOT NULL DEFAULT (datetime('now')),
  CHECK (action IN (
    'login_success','login_failed','logout',
    'user_created','user_updated','user_deactivated','user_password_reset',
    'password_changed',
    'siklus_created','siklus_activated','siklus_closed',
    'create','update','delete',
    'submit','approve','reject',
    'lock_acquired','lock_released',
    'file_uploaded','file_deleted',
    'publish','unpublish'
  ))
);

CREATE INDEX idx_audit_user ON audit_log(user_id);
CREATE INDEX idx_audit_module ON audit_log(module_type, module_ref_id);
CREATE INDEX idx_audit_created ON audit_log(created_at);
```

---

## 11. Tabel `app_config` (Konfigurasi Sistem)

```sql
CREATE TABLE app_config (
  key             TEXT PRIMARY KEY,
  value           TEXT NOT NULL,                  -- JSON jika kompleks
  description     TEXT,
  updated_by      TEXT REFERENCES users(id),
  updated_at      TEXT NOT NULL DEFAULT (datetime('now'))
);
```

**Seed key awal:**

| key | value (default) | description |
|---|---|---|
| `threshold_warna_hijau` | `80` | Skor minimum untuk status "hijau" |
| `threshold_warna_kuning` | `60` | Skor minimum untuk "kuning" (di bawah ini = merah) |
| `lock_ttl_seconds` | `120` | TTL soft lock RCA & Program |
| `session_ttl_seconds` | `604800` | 7 hari |
| `password_min_length` | `8` | Minimal panjang password |
| `notif_polling_seconds` | `30` | Frekuensi polling notif |
| `max_file_size_image` | `512000` | 500 KB |
| `max_file_size_pdf` | `2097152` | 2 MB |

---

## 12. View / Query Pattern Umum

### Query: Status semua modul untuk siklus aktif

```sql
SELECT
  s.id, s.tahun_ajaran,
  COALESCE(i.status, 'draft') AS m1_status,
  COALESCE(r.status, 'draft') AS m2_status,
  COALESCE(b.status, 'draft') AS m3_status,
  COALESCE(m.status, 'draft') AS m4_status
FROM siklus s
LEFT JOIN identifikasi_status i ON i.siklus_id = s.id
LEFT JOIN refleksi_status     r ON r.siklus_id = s.id
LEFT JOIN benahi_status       b ON b.siklus_id = s.id
LEFT JOIN monev_summary       m ON m.siklus_id = s.id
WHERE s.is_active = 1;
```

### Query: Capaian indikator + comparison ke siklus sebelumnya

```sql
SELECT
  im.kode, im.nama,
  c.skor_tahun_ini, c.skor_tahun_lalu, c.delta, c.status_warna,
  c.is_prioritas, c.prioritas_urutan
FROM capaian_indikator c
JOIN indikator_master im ON im.id = c.indikator_id
WHERE c.siklus_id = ?
ORDER BY im.urutan;
```

### Query: Progress Kanban per siklus

```sql
SELECT
  p.id AS program_id, p.judul,
  COUNT(k.id) AS total_kegiatan,
  SUM(CASE WHEN k.kanban_status='done' THEN 1 ELSE 0 END) AS done,
  SUM(CASE WHEN k.kanban_status='in_progress' THEN 1 ELSE 0 END) AS in_progress,
  SUM(CASE WHEN k.kanban_status='todo' THEN 1 ELSE 0 END) AS todo
FROM program p
LEFT JOIN kegiatan k ON k.program_id = p.id
WHERE p.siklus_id = ?
GROUP BY p.id, p.judul;
```

### Query: Notifikasi belum dibaca user

```sql
SELECT * FROM notifications
WHERE user_id = ? AND is_read = 0
ORDER BY created_at DESC
LIMIT 50;
```

---

## 13. Migrasi & Versioning

### Tools

- **Drizzle Kit** (`drizzle-kit generate`) — generate SQL migration dari schema TypeScript.
- **Wrangler** (`wrangler d1 migrations apply`) — apply migrasi ke D1.

### Konvensi nama file

```
migrations/
├── 0000_initial_schema.sql
├── 0001_add_audit_log.sql
├── 0002_seed_indikator_master.sql
└── ...
```

### CI/CD

- Pull request → migrasi di-apply ke `spmi-preview`.
- Merge ke main → migrasi di-apply ke `spmi-prod` setelah approval manual.

---

## 14. Strategi Cleanup & Retention

| Tabel | Strategi |
|---|---|
| `sessions` | Otomatis dihapus saat expired (lazy cleanup pada insert baru atau cron). |
| `audit_log` | Retain 2 tahun, kemudian arsip ke R2 (file JSON kompresi). |
| `notifications` | Hapus yang `is_read = 1` dan `created_at > 90 hari`. |
| `attachments` (deleted_at NOT NULL) | Cron weekly: hapus file di R2 lalu hapus row. |
| Siklus selesai | Tidak dihapus. Tetap bisa dibaca read-only. |

---

## 15. Total Estimasi Kapasitas (5 Tahun)

| Tabel | Row/siklus | Total 5 Tahun | Ukuran rata-rata | Total bytes |
|---|---|---|---|---|
| users | ~50 (statis) | ~50 | 500 B | 25 KB |
| sessions | ~5000 (rolling) | ~5000 | 300 B | 1.5 MB |
| capaian_indikator | 6 | 30 | 200 B | 6 KB |
| refleksi_individu | 40 | 200 | 2 KB | 400 KB |
| rca_workspace | 3 | 15 | 5 KB | 75 KB |
| program | ~10 | ~50 | 1 KB | 50 KB |
| kegiatan | ~50 | ~250 | 500 B | 125 KB |
| dokumentasi | ~100 | ~500 | 1 KB | 500 KB |
| monev_item | ~120 | ~600 | 300 B | 180 KB |
| praktik_baik | ~5 | ~25 | 5 KB | 125 KB |
| comments | ~200 | ~1000 | 300 B | 300 KB |
| notifications | ~2000 | ~10000 | 250 B | 2.5 MB |
| attachments (metadata) | ~150 | ~750 | 300 B | 225 KB |
| audit_log | ~10000 | ~50000 | 300 B | 15 MB |
| **Total D1** | | | | **~20 MB** |
| **Total R2 (file)** | ~500 MB | ~2.5 GB | | |

Kesimpulan: Free tier D1 (5 GB) dan R2 (10 GB) sangat aman untuk minimal 5 tahun operasi.
