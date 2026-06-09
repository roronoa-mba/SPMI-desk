# 03 — Role-Based Access Control (RBAC) Matrix

> Matriks lengkap permission per role untuk setiap modul, fitur, dan operasi.

---

## 1. Daftar Role

| Code | Nama | Deskripsi |
|---|---|---|
| `superuser` | Superuser / System Admin | Penanggung jawab aplikasi. Akses penuh ke semua fitur. |
| `kepala_sekolah` | Kepala Sekolah | Approver/Reviewer setiap output modul. |
| `tpmps` | TPMPS | Penggerak utama siklus IRBB. CRUD operasional. |
| `guru` | Guru / Tendik | Kontributor: refleksi individu, eksekusi Kanban, upload bukti. |
| `pengawas` | Pengawas Sekolah | Reviewer eksternal. View + komentar. |

---

## 2. Prinsip Permission

### 2.1 Superuser = Akses Penuh

**Aturan utama**: Superuser memiliki akses ke **SEMUA** operasi yang dapat dilakukan oleh role lain. Implementasi:

```typescript
// middleware/rbac.ts
function hasPermission(user: User, action: string, resource: string): boolean {
  // Superuser short-circuit: selalu allowed
  if (user.role === 'superuser') return true;

  // Cek matriks permission untuk role lain
  return permissionMatrix[user.role]?.[resource]?.includes(action) ?? false;
}
```

Selain semua aksi role lain, Superuser memiliki **kewenangan eksklusif**:

- Membuat, mengubah, menonaktifkan akun pengguna.
- Reset password user lain.
- Mengubah role user.
- Membuat siklus tahun ajaran baru, mengaktifkan, atau menutup siklus.
- Melihat audit log lengkap.
- **Override locking**: dapat melepas soft lock yang dipegang user lain (untuk recovery).
- **Override state machine**: dapat melewati `linear progression` jika perlu (mis. memperbaiki data siklus berjalan). Aksi ini tetap tercatat di audit log dengan flag khusus.

### 2.2 Linear Progression (Berlaku Untuk Non-Superuser)

| Modul | Bisa diakses jika |
|---|---|
| M1 — Identifikasi | Selalu (saat siklus aktif). |
| M2 — Refleksi | M1 berstatus `approved`. |
| M3 — Benahi | M2 berstatus `approved`. |
| M4 — Monev | M3 berstatus `approved`. |
| M5 — Berbagi | M4 berstatus `approved` (untuk LED). Praktik baik dapat ditulis kapan pun setelah M3 approved. |

> Superuser tidak terikat aturan ini.

### 2.3 Read-Only untuk Siklus Selesai

Setelah `siklus.status = 'selesai'`, semua data terkait menjadi read-only **untuk semua role kecuali Superuser** (Superuser tetap bisa edit untuk koreksi data; aksinya tercatat).

---

## 3. Matriks Permission Tingkat Modul

Format kolom: `C` = Create, `R` = Read, `U` = Update, `D` = Delete, `A` = Approve, `S` = Submit untuk approval, `P` = Publish, `*` = semua.

### 3.1 Auth & Profil Pribadi

| Operasi | superuser | kepala_sekolah | tpmps | guru | pengawas |
|---|---|---|---|---|---|
| Login | ✅ | ✅ | ✅ | ✅ | ✅ |
| Logout | ✅ | ✅ | ✅ | ✅ | ✅ |
| Lihat profil sendiri | ✅ | ✅ | ✅ | ✅ | ✅ |
| Ubah password sendiri | ✅ | ✅ | ✅ | ✅ | ✅ |
| Ubah nama, email, jabatan sendiri | ✅ | ✅ | ✅ | ✅ | ✅ |

### 3.2 User Management

| Operasi | superuser | kepala_sekolah | tpmps | guru | pengawas |
|---|---|---|---|---|---|
| Lihat daftar user | ✅ | view nama+role | view nama+role | view nama+role | view nama+role |
| Buat user baru | ✅ | ❌ | ❌ | ❌ | ❌ |
| Edit user (kecuali password) | ✅ | ❌ | ❌ | ❌ | ❌ |
| Reset password user lain | ✅ | ❌ | ❌ | ❌ | ❌ |
| Ubah role user | ✅ | ❌ | ❌ | ❌ | ❌ |
| Nonaktifkan/aktifkan user | ✅ | ❌ | ❌ | ❌ | ❌ |
| Lihat sesi aktif user | ✅ | ❌ | ❌ | ❌ | ❌ |
| Force logout user | ✅ | ❌ | ❌ | ❌ | ❌ |

> **Catatan:** Daftar user dengan nama+role dapat diakses semua role agar bisa di-assign sebagai PIC kegiatan, comment mention, dll. Email, jabatan, last_login_at hanya terlihat oleh Superuser.

### 3.3 Siklus & School Info

| Operasi | superuser | kepala_sekolah | tpmps | guru | pengawas |
|---|---|---|---|---|---|
| Lihat school_info | ✅ | ✅ | ✅ | ✅ | ✅ |
| Update school_info | ✅ | ❌ | ✅ | ❌ | ❌ |
| Upload SK TPMPS | ✅ | ❌ | ✅ | ❌ | ❌ |
| Lihat daftar siklus | ✅ | ✅ | ✅ | ✅ | ✅ |
| Buat siklus baru | ✅ | ❌ | ❌ | ❌ | ❌ |
| Aktifkan siklus | ✅ | ❌ | ❌ | ❌ | ❌ |
| Tutup siklus | ✅ | ❌ | ❌ | ❌ | ❌ |
| Lihat siklus historis | ✅ | ✅ | ✅ | ✅ | ✅ |

### 3.4 Modul 1 — Identifikasi

| Operasi | superuser | kepala_sekolah | tpmps | guru | pengawas |
|---|---|---|---|---|---|
| Lihat capaian & dashboard | ✅ | ✅ | ✅ | ✅ | ✅ |
| Input/edit skor capaian | ✅ | ❌ | ✅ | ❌ | ❌ |
| Tandai indikator prioritas | ✅ | ❌ | ✅ | ❌ | ❌ |
| Upload lampiran rapor | ✅ | ❌ | ✅ | ❌ | ❌ |
| Submit untuk approval | ✅ | ❌ | ✅ | ❌ | ❌ |
| Approve / Reject | ✅ | ✅ | ❌ | ❌ | ❌ |
| Komentar | ✅ | ✅ | ✅ | ❌ | ✅ |

### 3.5 Modul 2 — Refleksi

#### 3.5.1 Lembar Refleksi Individu

| Operasi | superuser | kepala_sekolah | tpmps | guru | pengawas |
|---|---|---|---|---|---|
| Buat refleksi_period | ✅ | ❌ | ✅ | ❌ | ❌ |
| Edit period (saat draft) | ✅ | ❌ | ✅ | ❌ | ❌ |
| Open/Close period | ✅ | ❌ | ✅ | ❌ | ❌ |
| Isi lembar refleksi sendiri | ✅ | ✅ | ✅ | ✅ | ❌ |
| Lihat agregat semua jawaban | ✅ | ✅ | ✅ | ❌ | ✅ |
| Lihat jawaban individu user lain | ✅ | view (anonim) | view (anonim) | ❌ | view (anonim) |
| Lihat jawaban sendiri | ✅ | ✅ | ✅ | ✅ | ❌ |

> Guru hanya melihat jawaban mereka sendiri. KepSek/TPMPS/Pengawas dapat melihat agregat. Identitas guru di-anonim-kan secara default; Superuser/TPMPS dapat melihat identitas dengan toggle eksplisit (untuk follow-up).

#### 3.5.2 RCA Workspace

| Operasi | superuser | kepala_sekolah | tpmps | guru | pengawas |
|---|---|---|---|---|---|
| Lihat RCA | ✅ | ✅ | ✅ | ✅ | ✅ |
| Buat RCA per indikator prioritas | ✅ | ❌ | ✅ | ❌ | ❌ |
| Edit RCA (dengan locking) | ✅ | ❌ | ✅ | ❌ | ❌ |
| Override lock | ✅ | ❌ | ❌ | ❌ | ❌ |
| Submit Peta Akar Masalah | ✅ | ❌ | ✅ | ❌ | ❌ |
| Approve / Reject | ✅ | ✅ | ❌ | ❌ | ❌ |
| Komentar | ✅ | ✅ | ✅ | ❌ | ✅ |

### 3.6 Modul 3 — Benahi

#### 3.6.1 Program SMART + ABCD

| Operasi | superuser | kepala_sekolah | tpmps | guru | pengawas |
|---|---|---|---|---|---|
| Lihat daftar program | ✅ | ✅ | ✅ | ✅ | ✅ |
| Buat program | ✅ | ❌ | ✅ | ❌ | ❌ |
| Edit program (dengan locking) | ✅ | ❌ | ✅ | ❌ | ❌ |
| Hapus program (saat draft) | ✅ | ❌ | ✅ | ❌ | ❌ |
| Override lock | ✅ | ❌ | ❌ | ❌ | ❌ |
| Submit set program | ✅ | ❌ | ✅ | ❌ | ❌ |
| Approve / Reject | ✅ | ✅ | ❌ | ❌ | ❌ |
| Komentar | ✅ | ✅ | ✅ | ❌ | ✅ |

#### 3.6.2 Kanban (Kegiatan)

| Operasi | superuser | kepala_sekolah | tpmps | guru | pengawas |
|---|---|---|---|---|---|
| Lihat Kanban | ✅ | ✅ | ✅ | ✅ | ✅ |
| Tambah/edit/hapus kegiatan | ✅ | ❌ | ✅ | ❌ | ❌ |
| Assign kegiatan ke user | ✅ | ❌ | ✅ | ❌ | ❌ |
| Move kartu (own assigned) | ✅ | ❌ | ✅ | ✅ | ❌ |
| Move kartu (kegiatan orang lain) | ✅ | ❌ | ✅ | ❌ | ❌ |

#### 3.6.3 Dokumentasi & Bukti

| Operasi | superuser | kepala_sekolah | tpmps | guru | pengawas |
|---|---|---|---|---|---|
| Lihat dokumentasi | ✅ | ✅ | ✅ | ✅ | ✅ |
| Upload bukti (kegiatan own) | ✅ | ❌ | ✅ | ✅ | ❌ |
| Upload bukti (kegiatan orang lain) | ✅ | ❌ | ✅ | ❌ | ❌ |
| Tulis jurnal pelaksanaan (own) | ✅ | ❌ | ✅ | ✅ | ❌ |
| Edit jurnal sendiri (sebelum lock siklus) | ✅ | ❌ | ✅ | ✅ | ❌ |
| Hapus dokumentasi own | ✅ | ❌ | ✅ | ✅ | ❌ |
| Hapus dokumentasi orang lain | ✅ | ❌ | ✅ | ❌ | ❌ |

### 3.7 Modul 4 — Monev

| Operasi | superuser | kepala_sekolah | tpmps | guru | pengawas |
|---|---|---|---|---|---|
| Lihat instrumen Monev | ✅ | ✅ | ✅ | ✅ | ✅ |
| Generate instrumen Monev | ✅ | ❌ | ✅ | ❌ | ❌ |
| Isi/edit jawaban CIPP | ✅ | ❌ | ✅ | ❌ | ❌ |
| Isi hambatan & rekomendasi | ✅ | ❌ | ✅ | ❌ | ❌ |
| Submit Monev | ✅ | ❌ | ✅ | ❌ | ❌ |
| Approve / Reject Monev | ✅ | ✅ | ❌ | ❌ | ❌ |
| Lihat dashboard target vs capaian | ✅ | ✅ | ✅ | ✅ | ✅ |
| Komentar | ✅ | ✅ | ✅ | ❌ | ✅ |

### 3.8 Modul 5 — Berbagi

#### 3.8.1 Laporan Evaluasi Diri (LED)

| Operasi | superuser | kepala_sekolah | tpmps | guru | pengawas |
|---|---|---|---|---|---|
| Generate LED PDF | ✅ | ✅ | ✅ | ❌ | ❌ |
| Download LED PDF | ✅ | ✅ | ✅ | ✅ | ✅ |
| Lihat data sumber LED | ✅ | ✅ | ✅ | ✅ | ✅ |

#### 3.8.2 Praktik Baik

| Operasi | superuser | kepala_sekolah | tpmps | guru | pengawas |
|---|---|---|---|---|---|
| Lihat katalog | ✅ | ✅ | ✅ | ✅ | ✅ |
| Buat draft praktik baik | ✅ | ❌ | ✅ | ✅ | ❌ |
| Edit draft praktik baik (own) | ✅ | ❌ | ✅ | ✅ | ❌ |
| Edit draft praktik baik (orang lain) | ✅ | ❌ | ✅ | ❌ | ❌ |
| Publish praktik baik | ✅ | ❌ | ✅ | ❌ | ❌ |
| Unpublish praktik baik | ✅ | ❌ | ✅ | ❌ | ❌ |
| Lihat published | ✅ | ✅ | ✅ | ✅ | ✅ |
| Apresiasi (like) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Komentar (regular) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Komentar khusus "Apresiasi Pengawas" | ✅ | ❌ | ❌ | ❌ | ✅ |

> Guru dapat menulis praktik baik (mis. inovasi pembelajaran kelasnya), tapi publish hanya oleh TPMPS atau Superuser sebagai bentuk kurasi.

### 3.9 Komentar (Polymorphic)

| Operasi | superuser | kepala_sekolah | tpmps | guru | pengawas |
|---|---|---|---|---|---|
| Tulis komentar | ✅ | ✅ | ✅ | (modul tertentu) | ✅ |
| Edit komentar own | ✅ | ✅ | ✅ | ✅ | ✅ |
| Hapus komentar own | ✅ | ✅ | ✅ | ✅ | ✅ |
| Hapus komentar orang lain | ✅ | ❌ | ❌ | ❌ | ❌ |
| Reply ke komentar (threading) | ✅ | ✅ | ✅ | ✅ | ✅ |

> Hak Guru menulis komentar dibatasi pada modul tertentu (Praktik Baik, Dokumentasi sendiri). Pada modul approval (M1-M4), Guru hanya read.

### 3.10 Notifikasi

| Operasi | superuser | kepala_sekolah | tpmps | guru | pengawas |
|---|---|---|---|---|---|
| Lihat notifikasi sendiri | ✅ | ✅ | ✅ | ✅ | ✅ |
| Mark as read | ✅ | ✅ | ✅ | ✅ | ✅ |
| Mark all as read | ✅ | ✅ | ✅ | ✅ | ✅ |
| Hapus notifikasi sendiri | ✅ | ✅ | ✅ | ✅ | ✅ |
| Lihat notifikasi user lain | ✅ | ❌ | ❌ | ❌ | ❌ |

### 3.11 Audit Log

| Operasi | superuser | kepala_sekolah | tpmps | guru | pengawas |
|---|---|---|---|---|---|
| Lihat audit log lengkap | ✅ | ❌ | ❌ | ❌ | ❌ |
| Lihat audit log filter by user own | ✅ | ✅ | ✅ | ✅ | ✅ |
| Export audit log | ✅ | ❌ | ❌ | ❌ | ❌ |

---

## 4. Trigger Notifikasi

| Event | Penerima |
|---|---|
| M1 di-submit | Kepala Sekolah, Pengawas |
| M1 di-approve/reject | TPMPS, Superuser |
| Refleksi period dibuka | Semua Guru |
| Lembar Refleksi diisi | TPMPS (counter terupdate) |
| RCA di-submit | Kepala Sekolah, Pengawas |
| RCA di-approve/reject | TPMPS, Superuser |
| Program di-submit | Kepala Sekolah, Pengawas |
| Program di-approve/reject | TPMPS, Superuser |
| Kegiatan di-assign | User yang di-assign |
| Kegiatan move ke "Done" | TPMPS |
| Bukti diunggah pada kegiatan | TPMPS |
| Komentar baru | Author resource + thread participants |
| Apresiasi Pengawas pada Praktik Baik | Author Praktik Baik, TPMPS |
| Praktik Baik dipublish | Pengawas, semua user di sekolah |
| Monev di-submit | Kepala Sekolah, Pengawas |
| Monev di-approve/reject | TPMPS, Superuser |
| Siklus baru diaktifkan | Semua user |
| Password user direset oleh Superuser | User yang bersangkutan |

---

## 5. Implementasi RBAC di Code

### 5.1 Definisi Permission

```typescript
// packages/shared/src/constants/permissions.ts
export const PERMISSIONS = {
  // M1
  'identifikasi.read':   ['superuser','kepala_sekolah','tpmps','guru','pengawas'],
  'identifikasi.update': ['superuser','tpmps'],
  'identifikasi.submit': ['superuser','tpmps'],
  'identifikasi.approve':['superuser','kepala_sekolah'],

  // M2 — Refleksi Period
  'refleksi.period.create': ['superuser','tpmps'],
  'refleksi.period.open':   ['superuser','tpmps'],
  'refleksi.individu.fill': ['superuser','kepala_sekolah','tpmps','guru'],
  'refleksi.individu.read.aggregate': ['superuser','kepala_sekolah','tpmps','pengawas'],

  // M2 — RCA
  'rca.read':    ['superuser','kepala_sekolah','tpmps','guru','pengawas'],
  'rca.update':  ['superuser','tpmps'],
  'rca.submit':  ['superuser','tpmps'],
  'rca.approve': ['superuser','kepala_sekolah'],
  'rca.lock.override': ['superuser'],

  // M3
  'program.read':    ['superuser','kepala_sekolah','tpmps','guru','pengawas'],
  'program.create':  ['superuser','tpmps'],
  'program.update':  ['superuser','tpmps'],
  'program.delete':  ['superuser','tpmps'],
  'program.submit':  ['superuser','tpmps'],
  'program.approve': ['superuser','kepala_sekolah'],
  'kegiatan.create': ['superuser','tpmps'],
  'kegiatan.assign': ['superuser','tpmps'],
  'kegiatan.move.own': ['superuser','tpmps','guru'],
  'kegiatan.move.any': ['superuser','tpmps'],
  'dokumentasi.create.own': ['superuser','tpmps','guru'],
  'dokumentasi.delete.any': ['superuser','tpmps'],

  // M4
  'monev.generate': ['superuser','tpmps'],
  'monev.update':   ['superuser','tpmps'],
  'monev.submit':   ['superuser','tpmps'],
  'monev.approve':  ['superuser','kepala_sekolah'],

  // M5
  'led.generate': ['superuser','kepala_sekolah','tpmps'],
  'praktik_baik.create.draft': ['superuser','tpmps','guru'],
  'praktik_baik.publish': ['superuser','tpmps'],
  'praktik_baik.apresiasi.pengawas': ['superuser','pengawas'],

  // Admin
  'admin.user.create': ['superuser'],
  'admin.user.update': ['superuser'],
  'admin.user.deactivate': ['superuser'],
  'admin.user.reset_password': ['superuser'],
  'admin.siklus.create': ['superuser'],
  'admin.siklus.activate': ['superuser'],
  'admin.siklus.close': ['superuser'],
  'admin.audit.read': ['superuser'],
  'admin.session.force_logout': ['superuser'],
  'admin.lock.override': ['superuser'],
  'admin.state.override': ['superuser'],

  // Self
  'profile.read.self':   ['superuser','kepala_sekolah','tpmps','guru','pengawas'],
  'profile.update.self': ['superuser','kepala_sekolah','tpmps','guru','pengawas'],
  'password.change.self':['superuser','kepala_sekolah','tpmps','guru','pengawas'],
} as const;

export type PermissionKey = keyof typeof PERMISSIONS;
```

### 5.2 Helper

```typescript
// apps/api/src/middleware/rbac.ts
import { PERMISSIONS, type PermissionKey } from '@shared/constants/permissions';

export function can(role: string, permission: PermissionKey): boolean {
  // Superuser always allowed (defense-in-depth)
  if (role === 'superuser') return true;
  return (PERMISSIONS[permission] as readonly string[]).includes(role);
}

export const requirePermission = (permission: PermissionKey) =>
  async (c: Context, next: Next) => {
    const user = c.get('user');
    if (!user) return c.json({ error: 'Unauthorized' }, 401);
    if (!can(user.role, permission)) {
      return c.json({ error: 'Forbidden', required: permission }, 403);
    }
    await next();
  };
```

### 5.3 Frontend Helper

```typescript
// apps/web/src/lib/rbac.ts
export function useCan() {
  const { user } = useAuth();
  return (permission: PermissionKey) =>
    user ? can(user.role, permission) : false;
}

// Penggunaan di komponen
const can = useCan();
{can('program.create') && <Button>Tambah Program</Button>}
```

---

## 6. Rekap Akses Superuser

| Domain | Akses |
|---|---|
| User & Sesi | Penuh |
| Siklus | Penuh (create, activate, close) |
| Modul 1-5 | Semua aksi (read, write, submit, approve) |
| Komentar | Penuh (bisa hapus orang lain) |
| Dokumentasi & Bukti | Penuh |
| Praktik Baik | Penuh (termasuk publish) |
| Audit Log | Lengkap (semua user) |
| Lock Override | Ya (lepas lock RCA/Program user lain) |
| State Override | Ya (mengubah status modul tanpa flow normal — tercatat di audit) |
| Reset Password user | Ya |
| Force Logout user | Ya |

---

## 7. Catatan Keamanan

1. **Defense in depth**: Permission check di backend (otoritatif). Frontend hanya untuk UX (sembunyikan tombol).
2. **Audit trail**: Semua aksi Superuser yang menggunakan kewenangan eksklusif (override lock, override state, reset password) wajib tercatat di `audit_log` dengan flag eksplisit.
3. **Session per role**: Tidak ada role escalation otomatis. Jika Superuser ingin "berperan sebagai TPMPS", cukup gunakan akun masing-masing — tidak ada feature "impersonation" untuk meminimalkan risiko.
4. **Default deny**: Permission yang tidak terdaftar di matriks otomatis ditolak.
