# Operasi Admin

Halaman ini untuk operator SSO, bukan untuk pengguna akhir.

## Akses

Admin masuk melalui SSO dan harus terdaftar di `admin_users` dengan role yang
sesuai (mis. `superadmin`). Admin MFA bersifat opsional dan dikendalikan
operator lewat `ADMIN_MFA_MODE=off|optional`; tidak ada mode wajib.

- Staging: `https://admin.sandbox.kepriprov.go.id`
- Produksi: belum aktif sampai cutover.

## Client OAuth

Saat membuat/mengedit client:

| Field | Dampak |
|-------|--------|
| Client ID | Identifier OAuth; tidak dapat diubah saat edit |
| Nama, deskripsi, ikon | Label dan katalog portal |
| Homepage URL | Syarat tampil di portal; harus HTTPS di staging/production |
| Redirect URIs | Exact match authorization callback |
| Post-logout URIs | Exact match logout callback |
| Tipe client | Confidential atau public |
| Require PKCE | Selalu diperlukan oleh server |
| Allowed scopes | Scope yang boleh diminta |
| Tampilkan di portal | Visibilitas katalog |
| Akses portal | Semua ASN atau NIP terpilih |
| Status | Active/inactive |

Secret hanya ditampilkan sekali. Rotasi secret langsung mengganti secret lama.
Jangan pernah menyimpan secret di repository atau mengirimnya lewat kanal
publik.

## User & OPD

- User memiliki NIP, nama, email, OPD, status, dan flag wajib ganti password.
- Menonaktifkan user mencabut session dan refresh token.
- Reset password menghasilkan password sementara atau password yang diberikan
  operator, serta mencabut session/refresh token.
- Import CSV menggunakan header `nip,nama,opd_kode,status,email`; OPD harus
  sudah ada.

## Session

Admin dapat melihat dan mencabut session user. Mencabut session juga mencabut
refresh token yang terikat pada session tersebut. Access token yang sudah
terbit tetap valid sampai `exp`.

## Settings

Settings disimpan di database dan berlaku tanpa deploy:

- password policy (min length, huruf besar/kecil/angka/simbol, history, lockout);
- rate limit login/token/forgot-password;
- template email;
- branding.

Perubahan password policy langsung memengaruhi form ganti/reset password.
Cache settings pendek; muat ulang halaman bila baru berubah.

## Audit

Audit mencatat login sukses/gagal, perubahan password, tindakan admin, dan
revoke session. Jangan memasukkan password/token ke metadata audit.

## Health & monitoring

- `GET /healthz`: `200`/`503` + status database.
- Portal menampilkan status aktif/degraded berdasarkan probe yang sama.
- Pantau kegagalan login, 429, dan error token endpoint.
- Pastikan backup PostgreSQL dan rotasi secret/keys memiliki prosedur.

## Checklist perubahan production

- [ ] Client production terpisah dari dev/staging
- [ ] Redirect/post-logout final terdaftar
- [ ] Secret di secret manager
- [ ] HTTPS/TLS valid
- [ ] Backup dan restore diuji
- [ ] Monitoring `/healthz` dan error rate
- [ ] Prosedur rollback disepakati
- [ ] Tidak ada kredensial dev di production
