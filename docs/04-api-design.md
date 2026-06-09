# 04 — API Design (REST)

> Daftar endpoint REST untuk seluruh aplikasi. Konvensi: JSON in, JSON out. Auth via session cookie. Validasi input dengan Zod (shared schema).

---

## 1. Konvensi Umum

### 1.1 Base URL

Semua endpoint di-prefix `/api`. Contoh: `/api/auth/login`.

### 1.2 Format Response

**Sukses:**

```json
{
  "data": { ... } | [ ... ],
  "meta": { "page": 1, "total": 42 }   // opsional, hanya untuk list
}
```

**Error:**

```json
{
  "error": {
    "code": "VALIDATION_ERROR" | "UNAUTHORIZED" | "FORBIDDEN" | "NOT_FOUND" | "CONFLICT" | "STATE_INVALID" | "LOCKED" | "VERSION_MISMATCH" | "INTERNAL",
    "message": "Pesan ramah pengguna (Bahasa Indonesia)",
    "details": { ... }                  // opsional, mis. field validation
  }
}
```

### 1.3 HTTP Status

| Status | Kode |
|---|---|
| 200 | Sukses (read, update) |
| 201 | Created |
| 204 | No content (delete sukses) |
| 400 | Validation error |
| 401 | Unauthorized (tidak login) |
| 403 | Forbidden (login tapi tidak punya hak) |
| 404 | Resource tidak ditemukan |
| 409 | Conflict (state invalid, version mismatch, unique violation) |
| 423 | Locked (record sedang diedit user lain) |
| 500 | Internal error |

### 1.4 Pagination

Endpoint list mendukung query: `?page=1&page_size=20&sort=created_at:desc`. Default `page_size=20`, max `100`.

### 1.5 Header

| Header | Deskripsi |
|---|---|
| `Cookie: session=<token>` | Authentication. Otomatis dikirim browser. |
| `Content-Type: application/json` | Untuk request body. |
| `If-Match: <version>` | Untuk optimistic locking pada UPDATE resource yang punya kolom `version`. |

### 1.6 Auth Middleware

Setiap route (kecuali `POST /api/auth/login` dan `GET /api/health`) memerlukan session valid.

---

## 2. Auth & Profil

### `POST /api/auth/login`

Body:
```json
{ "username": "string", "password": "string" }
```
Response 200:
```json
{
  "data": {
    "user": {
      "id": "...", "username": "...", "name": "...",
      "role": "superuser|...", "must_change_password": 0
    }
  }
}
```
Set cookie: `session=<token>; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=604800`.

Errors: 400 (validation), 401 (invalid credential), 403 (account inactive).

### `POST /api/auth/logout`
Hapus session di D1 dan clear cookie. Response 204.

### `GET /api/auth/me`
Response 200: user info + permission flags.
```json
{
  "data": {
    "user": { "id": "...", "name": "...", "role": "...", "must_change_password": 0 },
    "school_info_complete": true,
    "active_siklus": { "id": "...", "tahun_ajaran": "2025/2026" }
  }
}
```

### `POST /api/auth/change-password`
Body:
```json
{ "current_password": "...", "new_password": "..." }
```
Aturan: `new_password` minimal 8 karakter, harus berbeda dari current. Setelah sukses, set `users.must_change_password = 0`.

---

## 3. Admin: User Management (Superuser Only)

### `GET /api/admin/users`
Query: `?role=&is_active=&q=`
Response 200: list users dengan field lengkap.

### `POST /api/admin/users`
Body:
```json
{
  "username": "string",
  "name": "string",
  "email": "string|null",
  "role": "kepala_sekolah|tpmps|guru|pengawas|superuser",
  "jabatan": "string|null",
  "initial_password": "string"
}
```
Sistem set `must_change_password = 1`. Response 201 dengan user.

### `GET /api/admin/users/:id`
Response 200: detail user (tanpa password_hash).

### `PATCH /api/admin/users/:id`
Body partial: `name`, `email`, `role`, `jabatan`, `is_active`.
Response 200.

### `POST /api/admin/users/:id/reset-password`
Body:
```json
{ "new_password": "string" }
```
Set `must_change_password = 1`. Hapus semua sessions user. Audit log.
Response 204.

### `POST /api/admin/users/:id/force-logout`
Hapus semua sessions user. Audit log.
Response 204.

### `GET /api/admin/users/:id/sessions`
Response 200: list sesi aktif user (tanpa token plain).

---

## 4. Admin: Siklus Management (Superuser Only)

### `GET /api/admin/siklus`
Response 200: list semua siklus (sort tahun_ajaran desc).

### `POST /api/admin/siklus`
Body:
```json
{ "tahun_ajaran": "2025/2026", "label": "Siklus SPMI 2025/2026" }
```
Validasi: tahun_ajaran format `YYYY/YYYY`, unique. Tidak otomatis aktif.
Response 201.

### `POST /api/admin/siklus/:id/activate`
Aksi:
1. Set semua siklus lain `is_active = 0`, `status = 'selesai'` (jika belum).
2. Set siklus ini `is_active = 1`, `status = 'aktif'`.
3. Untuk setiap indikator master, insert baris `capaian_indikator` baru. `skor_tahun_lalu` diisi dari `capaian_indikator.skor_tahun_ini` siklus sebelumnya jika ada.
4. Kirim notifikasi ke semua user.
5. Audit log.

Response 200: siklus aktif baru + jumlah indikator yang di-bootstrap.

### `POST /api/admin/siklus/:id/close`
Set `status = 'selesai'`, `is_active = 0`. Audit log.
Response 200.

### `GET /api/admin/audit-log`
Query: `?user_id=&action=&from=&to=&page=&page_size=`
Response 200: list audit entries.

---

## 5. School Info

### `GET /api/school-info`
Response 200: school_info singleton.

### `PUT /api/school-info`
Body: semua field school_info.
Response 200.

### `POST /api/school-info/sk-tpmps`
Multistep upload (lihat §10 Files).
Setelah confirm: update `school_info.sk_tpmps_url` dan `sk_tpmps_uploaded_at`.

---

## 6. Modul 1 — Identifikasi

### `GET /api/identifikasi/capaian?siklus_id=`
Default `siklus_id` = aktif. Response 200:
```json
{
  "data": {
    "siklus": { "id": "...", "tahun_ajaran": "2025/2026" },
    "capaian": [
      {
        "id": "...", "indikator": { "kode": "A1", "nama": "Kemampuan Literasi" },
        "skor_tahun_ini": 75.5, "skor_tahun_lalu": 70.0, "delta": 5.5,
        "status_warna": "kuning", "is_prioritas": 0, "prioritas_urutan": null,
        "catatan": "..."
      }
      // ... 6 baris
    ],
    "status": { "status": "draft", "submitted_at": null, "approved_at": null }
  }
}
```

### `PUT /api/identifikasi/capaian/:id`
Body:
```json
{
  "skor_tahun_ini": 75.5,
  "skor_tahun_lalu": 70.0,
  "catatan": "..."
}
```
Server menghitung `delta` dan `status_warna` berdasarkan threshold dari `app_config`.
Response 200.

### `POST /api/identifikasi/prioritas`
Body:
```json
{
  "prioritas": [
    { "capaian_id": "...", "urutan": 1 },
    { "capaian_id": "...", "urutan": 2 }
  ]
}
```
Validasi: 1-3 item. Reset semua `is_prioritas = 0` lalu set yang dipilih.
Response 200.

### `GET /api/identifikasi/lampiran?siklus_id=`
List lampiran rapor (R2 attachments dengan `module_type = 'rapor_lampiran'`).

### `POST /api/identifikasi/submit`
Set `identifikasi_status.status = 'submitted'`. Trigger notifikasi ke Kepala Sekolah & Pengawas.
Pre-condition: minimal 1 prioritas dipilih.
Response 200.

### `POST /api/identifikasi/approve`
Body: `{ "decision": "approved" | "rejected", "catatan": "..." }`.
Pre-condition: status = `submitted`.
Response 200.

---

## 7. Modul 2 — Refleksi

### 7.1 Lembar Refleksi Individu

#### `GET /api/refleksi/period?siklus_id=`
List periode refleksi siklus tersebut.

#### `POST /api/refleksi/period`
Body:
```json
{
  "judul": "Refleksi Semester 1",
  "pengantar": "...",
  "pertanyaan": [
    { "id": "q1", "label": "...", "type": "textarea", "required": true }
  ]
}
```
Response 201.

#### `PATCH /api/refleksi/period/:id`
Edit period (hanya saat draft). Body partial.

#### `POST /api/refleksi/period/:id/open`
Set `status = 'open'`, `opened_at = now`. Trigger notifikasi ke semua Guru.

#### `POST /api/refleksi/period/:id/close`
Set `status = 'closed'`, `closed_at = now`.

#### `GET /api/refleksi/period/:id/jawaban-saya`
Response 200: jawaban user yang login (jika ada).

#### `POST /api/refleksi/period/:id/jawaban`
Body:
```json
{
  "jawaban_json": { "q1": "...", "q2": "..." }
}
```
Upsert berdasarkan `(period_id, user_id)`. Period harus `open`.
Response 200.

#### `GET /api/refleksi/period/:id/agregat`
Permission: superuser, kepala_sekolah, tpmps, pengawas.
Response 200:
```json
{
  "data": {
    "total_responses": 30,
    "total_target": 40,
    "completion_rate": 0.75,
    "per_question": [
      {
        "question_id": "q1",
        "label": "...",
        "answers": [
          { "user_anonim": "Guru #12", "jawaban": "..." }
        ]
      }
    ]
  }
}
```
Identitas dianonim default. Toggle `?identify=true` hanya untuk superuser/tpmps.

### 7.2 RCA Workspace

#### `GET /api/refleksi/rca?siklus_id=`
List RCA workspace untuk siklus tersebut (1 per indikator prioritas).

#### `POST /api/refleksi/rca`
Body:
```json
{
  "indikator_id": "...",
  "metode": "5whys|fishbone|pohon_masalah",
  "data_json": { ... },
  "catatan_konteks": "..."
}
```
Pre-condition: `indikator_id` harus ada di prioritas siklus aktif.
Response 201.

#### `PATCH /api/refleksi/rca/:id`
Header: `If-Match: <version>`.
Body: partial. Server: cek `version == current.version`, jika tidak match → 409 `VERSION_MISMATCH`.
Update + increment version. Response 200 (return new version).

#### `POST /api/refleksi/rca/:id/lock`
Acquire soft lock (TTL 120 detik).
- Jika `locked_until > now` dan `locked_by != current_user` → 423 `LOCKED` (return `locked_by_name`, `locked_until`).
- Jika `locked_by = current_user` → renew `locked_until`.
- Jika tidak ada lock → set lock.
Response 200.

#### `POST /api/refleksi/rca/:id/unlock`
Release lock. Hanya `locked_by` atau `superuser` yang bisa.
Response 204.

#### `POST /api/refleksi/submit`
Sama pola dengan identifikasi: ubah `refleksi_status.status = 'submitted'`.
Pre-condition: setiap indikator prioritas memiliki RCA workspace lengkap.

#### `POST /api/refleksi/approve`
Sama pola dengan identifikasi.

---

## 8. Modul 3 — Benahi

### 8.1 Program

#### `GET /api/benahi/program?siklus_id=`
List program. Response include `aset_count`, `kegiatan_count`, `progress`.

#### `POST /api/benahi/program`
Body:
```json
{
  "judul": "...",
  "rca_workspace_id": "...",
  "smart_specific": "...",
  "smart_measurable_target": 80,
  "smart_measurable_unit": "persen",
  "smart_achievable_flag": 1,
  "smart_achievable_rationale": "...",
  "smart_relevant_indikator_id": "...",
  "smart_timebound_start": "2025-08-01",
  "smart_timebound_end": "2025-12-15",
  "needs_budget": 0,
  "aset": [
    { "jenis_modal": "manusia", "deskripsi": "..." }
  ],
  "budget_amount": null,
  "budget_description": null,
  "budget_source": null
}
```
Validasi:
- Jika `needs_budget = 1`: `budget_amount > 0` & `budget_description` wajib.
- Jika `needs_budget = 0`: `aset` minimal 1.
Response 201.

#### `GET /api/benahi/program/:id`
Detail program + aset + kegiatan + progress.

#### `PATCH /api/benahi/program/:id`
Header `If-Match: <version>`. Optimistic lock seperti RCA.

#### `DELETE /api/benahi/program/:id`
Hanya jika `benahi_status.status` masih `draft`. Cascade ke aset & kegiatan.

#### `POST /api/benahi/program/:id/lock|unlock`
Sama dengan RCA.

#### `POST /api/benahi/submit`
Submit semua program siklus aktif untuk approval.
Pre-condition: minimal 1 program tervalidasi.

#### `POST /api/benahi/approve`
Approve/reject set program siklus.

### 8.2 Kegiatan (Kanban)

#### `GET /api/benahi/program/:id/kegiatan`
List kegiatan + assigned user info.

#### `POST /api/benahi/program/:id/kegiatan`
Body:
```json
{ "judul": "...", "deskripsi": "...", "assigned_to": "user_id|null", "due_date": "2025-09-01", "urutan": 0 }
```

#### `PATCH /api/benahi/kegiatan/:id`
Body partial. Untuk Guru, hanya boleh ubah `kanban_status` jika `assigned_to = own`.

#### `DELETE /api/benahi/kegiatan/:id`
Permission: superuser, tpmps.

#### `POST /api/benahi/kegiatan/:id/move`
Body: `{ "to_status": "todo|in_progress|done" }`.
Set `completed_at` jika `to_status = 'done'`.

### 8.3 Dokumentasi

#### `GET /api/benahi/kegiatan/:id/dokumentasi`
List dokumentasi + attachment metadata.

#### `POST /api/benahi/kegiatan/:id/dokumentasi`
Body:
```json
{ "jurnal": "...", "link_dokumen": "..." }
```
Response 201 dengan id dokumentasi.

#### `PATCH /api/benahi/dokumentasi/:id`
Edit jurnal (own atau tpmps/superuser).

#### `DELETE /api/benahi/dokumentasi/:id`

#### File upload terkait dokumentasi: lihat §10.

---

## 9. Modul 4 — Monev

### `POST /api/monev/generate?siklus_id=`
Generate instrumen Monev untuk siklus aktif. Untuk setiap program, buat `monev_instrumen` + `monev_item` (template default per aspek CIPP, lihat docs/05).
Idempotent: jika sudah ada, return existing.
Response 200.

### `GET /api/monev/instrumen?siklus_id=`
List instrumen + grouping per program.

### `GET /api/monev/instrumen/:id`
Detail instrumen + items.

### `PATCH /api/monev/item/:id`
Body:
```json
{ "skor": 3, "catatan": "..." }
```
Skor 1-4. Auto-update `monev_summary.skor_<aspek>` (avg).

### `GET /api/monev/dashboard?siklus_id=`
Response 200:
```json
{
  "data": {
    "total_program": 10,
    "kegiatan": { "total": 50, "done": 35, "in_progress": 10, "todo": 5 },
    "persen_keterlaksanaan": 70,
    "per_program": [
      {
        "program_id": "...", "judul": "...",
        "target": 80, "unit": "persen",
        "capaian_kanban": 70,
        "skor_cipp": { "context": 3.5, "input": 3.0, "process": 2.8, "product": 3.2 }
      }
    ]
  }
}
```

### `GET /api/monev/summary?siklus_id=`
Detail summary + status approval.

### `PUT /api/monev/summary`
Body: `{ "hambatan": "...", "rekomendasi": "..." }`.

### `POST /api/monev/submit`
### `POST /api/monev/approve`
Pola sama dengan modul lain.

---

## 10. Modul 5 — Berbagi

### 10.1 LED

#### `GET /api/berbagi/led/data?siklus_id=`
Response 200: bundle data dari M1-M4 untuk render PDF di client.
```json
{
  "data": {
    "school_info": { ... },
    "siklus": { ... },
    "identifikasi": { "capaian": [...], "prioritas": [...] },
    "refleksi": { "rca": [...], "agregat_lembar": { ... } },
    "benahi": { "program": [...], "kegiatan_summary": { ... } },
    "monev": { "summary": { ... }, "dashboard": { ... } },
    "praktik_baik": [{ "judul": "...", "star_situasi": "..." }]
  }
}
```

> Generate PDF dilakukan di frontend dengan @react-pdf/renderer. Backend tidak mengeluarkan PDF binary.

### 10.2 Praktik Baik

#### `GET /api/berbagi/praktik-baik?siklus_id=&status=`
List praktik baik. Default `status=published` untuk non-superuser/tpmps; full list untuk yang punya akses.

#### `POST /api/berbagi/praktik-baik`
Body:
```json
{
  "siklus_id": "...",
  "program_id": "...|null",
  "judul": "...",
  "star_situasi": "...",
  "star_tantangan": "...",
  "star_aksi": "...",
  "star_refleksi": "..."
}
```
Default `status = 'draft'`. Response 201.

#### `GET /api/berbagi/praktik-baik/:id`
Detail. Increment `view_count` (hanya untuk user selain author).

#### `PATCH /api/berbagi/praktik-baik/:id`

#### `DELETE /api/berbagi/praktik-baik/:id`
Hanya draft. Hard delete.

#### `POST /api/berbagi/praktik-baik/:id/publish`
Set `status = 'published'`, `published_at = now`. Trigger notifikasi ke Pengawas & seluruh user sekolah.

#### `POST /api/berbagi/praktik-baik/:id/unpublish`
Set `status = 'draft'`. Audit log.

#### `POST /api/berbagi/praktik-baik/:id/apresiasi`
Idempotent toggle apresiasi user. Update `praktik_baik.apresiasi_count`.
Response 200: `{ "apresiasi": true|false, "count": 12 }`.

#### `POST /api/berbagi/praktik-baik/:id/auto-fill`
Util: server kembalikan draft `star_situasi`, `star_aksi`, `star_refleksi` dari M1-M4 berdasarkan `program_id`.
```json
{
  "data": {
    "star_situasi_suggested": "...",
    "star_aksi_suggested": "...",
    "star_refleksi_suggested": "..."
  }
}
```

---

## 11. Files (Upload/Download)

### `POST /api/files/presign`
Body:
```json
{
  "module_type": "sk_tpmps|rapor_lampiran|rca|kegiatan|dokumentasi|praktik_baik|school_logo",
  "module_ref_id": "...",
  "file_name": "foto-pelatihan.webp",
  "mime_type": "image/webp",
  "file_size": 245678
}
```
Validasi:
- Permission upload pada module tersebut (lihat RBAC).
- `mime_type` whitelist: image/webp, image/jpeg, image/png, application/pdf.
- `file_size` ≤ batas (image: 500 KB, pdf: 2 MB).

Response 200:
```json
{
  "data": {
    "file_id": "...",                      // pre-record di attachments
    "upload_url": "https://r2-presigned-url",
    "expires_in": 600
  }
}
```

### `PUT <upload_url>` (langsung ke R2)
Browser PUT file ke presigned URL.

### `POST /api/files/confirm`
Body: `{ "file_id": "..." }`.
Server HEAD ke R2, validasi size match, set `attachments.uploaded_at` dan masukkan ke daftar terkait.
Response 200: attachment metadata final.

### `GET /api/files/:id`
Stream file dari R2 melalui Worker. Permission check: user harus punya read access ke `module_ref_id`.

### `GET /api/files/:id/url?ttl=300`
Generate presigned download URL (untuk gambar di `<img src>`).
Response 200: `{ "data": { "url": "...", "expires_in": 300 } }`.

### `DELETE /api/files/:id`
Soft delete (set `deleted_at`). Cron akan purge dari R2.

---

## 12. Comments (Polymorphic)

### `GET /api/comments?module_type=&module_ref_id=`
Tree komentar (parent + children). Sort by created_at asc.

### `POST /api/comments`
Body:
```json
{
  "module_type": "...",
  "module_ref_id": "...",
  "parent_id": "...|null",
  "content": "...",
  "is_apresiasi": 0
}
```

### `PATCH /api/comments/:id`
Hanya author. Update `content`, set `updated_at`.

### `DELETE /api/comments/:id`
Soft delete (set `deleted_at`).

---

## 13. Notifications

### `GET /api/notifications?unread_only=&page=`
List notifikasi user.

### `GET /api/notifications/unread-count`
Response 200: `{ "data": { "count": 5 } }`. Endpoint ini di-poll setiap 30 detik oleh client.

### `POST /api/notifications/:id/read`
Set `is_read = 1`, `read_at = now`.

### `POST /api/notifications/read-all`
Mark semua unread sebagai read.

### `DELETE /api/notifications/:id`

---

## 14. Dashboard Umum

### `GET /api/dashboard`
Endpoint ringkas untuk halaman utama. Response berbeda per role.

**Untuk superuser, kepala_sekolah, tpmps, pengawas:**
```json
{
  "data": {
    "siklus_aktif": { ... },
    "modul_status": {
      "m1": "approved", "m2": "submitted", "m3": "draft",
      "m4": "draft", "m5": "draft"
    },
    "ringkasan": {
      "indikator_prioritas": [...],
      "jumlah_program": 10,
      "progress_kanban": { "total": 50, "done": 35 },
      "praktik_baik_published": 2
    },
    "pending_actions": [
      { "type": "approval_needed", "label": "RCA menunggu approval", "url": "/refleksi/rca" }
    ]
  }
}
```

**Untuk guru:**
```json
{
  "data": {
    "siklus_aktif": { ... },
    "tugas_kanban": [ ... ],
    "lembar_refleksi_pending": [ ... ],
    "praktik_baik_drafts": [ ... ]
  }
}
```

---

## 15. Health & Meta

### `GET /api/health`
Response 200: `{ "status": "ok", "version": "1.0.0" }`. Tidak butuh auth.

### `GET /api/meta/indikator`
List 6 indikator master (cache-friendly).

### `GET /api/meta/aset`
List 7 modal (konstanta aplikasi).

### `GET /api/meta/permissions`
Response 200: matriks permission untuk role user yang sedang login (untuk frontend RBAC).

---

## 16. Concurrency: Optimistic Locking Detail

Resource dengan kolom `version`:

- `rca_workspace`
- `program`

Pola update:

```
1. Client GET resource → terima { version: N, ... }
2. Client edit, submit dengan header `If-Match: N`
3. Server transaction:
     UPDATE table SET ..., version = version + 1
     WHERE id = ? AND version = ?
4. Jika rows_affected = 0 → 409 VERSION_MISMATCH
5. Jika 1 → return new resource dengan version = N+1
```

Pola soft lock (UX hint):

```
1. Client buka editor → POST /lock
2. Server: jika tidak ada lock atau lock expired → set lock TTL 120s
3. Client setiap 60s POST /lock untuk refresh (heartbeat)
4. User selesai → POST /unlock
5. Jika user tutup browser tanpa unlock → lock expire otomatis
```

Lock tidak menghalangi update (version yang menjamin konsistensi). Lock hanya menampilkan pesan "Sedang diedit oleh [Nama]" sehingga user lain memilih tunggu atau override (superuser only).

---

## 17. Daftar Endpoint Ringkas

```
AUTH
  POST   /api/auth/login
  POST   /api/auth/logout
  GET    /api/auth/me
  POST   /api/auth/change-password

ADMIN
  GET    /api/admin/users
  POST   /api/admin/users
  GET    /api/admin/users/:id
  PATCH  /api/admin/users/:id
  POST   /api/admin/users/:id/reset-password
  POST   /api/admin/users/:id/force-logout
  GET    /api/admin/users/:id/sessions
  GET    /api/admin/siklus
  POST   /api/admin/siklus
  POST   /api/admin/siklus/:id/activate
  POST   /api/admin/siklus/:id/close
  GET    /api/admin/audit-log

SCHOOL INFO
  GET    /api/school-info
  PUT    /api/school-info

MODUL 1
  GET    /api/identifikasi/capaian
  PUT    /api/identifikasi/capaian/:id
  POST   /api/identifikasi/prioritas
  GET    /api/identifikasi/lampiran
  POST   /api/identifikasi/submit
  POST   /api/identifikasi/approve

MODUL 2
  GET    /api/refleksi/period
  POST   /api/refleksi/period
  PATCH  /api/refleksi/period/:id
  POST   /api/refleksi/period/:id/open
  POST   /api/refleksi/period/:id/close
  GET    /api/refleksi/period/:id/jawaban-saya
  POST   /api/refleksi/period/:id/jawaban
  GET    /api/refleksi/period/:id/agregat
  GET    /api/refleksi/rca
  POST   /api/refleksi/rca
  PATCH  /api/refleksi/rca/:id
  POST   /api/refleksi/rca/:id/lock
  POST   /api/refleksi/rca/:id/unlock
  POST   /api/refleksi/submit
  POST   /api/refleksi/approve

MODUL 3
  GET    /api/benahi/program
  POST   /api/benahi/program
  GET    /api/benahi/program/:id
  PATCH  /api/benahi/program/:id
  DELETE /api/benahi/program/:id
  POST   /api/benahi/program/:id/lock
  POST   /api/benahi/program/:id/unlock
  POST   /api/benahi/submit
  POST   /api/benahi/approve
  GET    /api/benahi/program/:id/kegiatan
  POST   /api/benahi/program/:id/kegiatan
  PATCH  /api/benahi/kegiatan/:id
  DELETE /api/benahi/kegiatan/:id
  POST   /api/benahi/kegiatan/:id/move
  GET    /api/benahi/kegiatan/:id/dokumentasi
  POST   /api/benahi/kegiatan/:id/dokumentasi
  PATCH  /api/benahi/dokumentasi/:id
  DELETE /api/benahi/dokumentasi/:id

MODUL 4
  POST   /api/monev/generate
  GET    /api/monev/instrumen
  GET    /api/monev/instrumen/:id
  PATCH  /api/monev/item/:id
  GET    /api/monev/dashboard
  GET    /api/monev/summary
  PUT    /api/monev/summary
  POST   /api/monev/submit
  POST   /api/monev/approve

MODUL 5
  GET    /api/berbagi/led/data
  GET    /api/berbagi/praktik-baik
  POST   /api/berbagi/praktik-baik
  GET    /api/berbagi/praktik-baik/:id
  PATCH  /api/berbagi/praktik-baik/:id
  DELETE /api/berbagi/praktik-baik/:id
  POST   /api/berbagi/praktik-baik/:id/publish
  POST   /api/berbagi/praktik-baik/:id/unpublish
  POST   /api/berbagi/praktik-baik/:id/apresiasi
  POST   /api/berbagi/praktik-baik/:id/auto-fill

FILES
  POST   /api/files/presign
  POST   /api/files/confirm
  GET    /api/files/:id
  GET    /api/files/:id/url
  DELETE /api/files/:id

COMMENTS
  GET    /api/comments
  POST   /api/comments
  PATCH  /api/comments/:id
  DELETE /api/comments/:id

NOTIFICATIONS
  GET    /api/notifications
  GET    /api/notifications/unread-count
  POST   /api/notifications/:id/read
  POST   /api/notifications/read-all
  DELETE /api/notifications/:id

DASHBOARD & META
  GET    /api/dashboard
  GET    /api/health
  GET    /api/meta/indikator
  GET    /api/meta/aset
  GET    /api/meta/permissions
```

Total: ~70 endpoint (cukup ringkas, sebagian besar mengikuti pola CRUD seragam).
