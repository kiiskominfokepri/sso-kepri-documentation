# Troubleshooting

## Error OAuth/OIDC

| Error | Biasanya karena | Tindakan |
|-------|-----------------|----------|
| `invalid_request` | Parameter hilang, PKCE tidak ada, redirect tidak cocok | Periksa request dan registrasi URI |
| `unsupported_response_type` | Memakai selain `code` | Gunakan authorization code |
| `invalid_scope` | `openid` tidak diminta/tidak diizinkan | Minta scope yang disetujui client |
| `login_required` | `prompt=none` tetapi belum login | Jangan paksa `none` atau login ulang |
| `consent_required` | `prompt=none` tetapi consent belum ada | Tampilkan consent normal |
| `access_denied` | User inactive/ditolak | Periksa status user |
| `invalid_grant` | Code/verifier/redirect salah, code expired, refresh dicabut | Mulai ulang flow/login |
| `invalid_client` | Client/secret salah atau inactive | Periksa credential dan status client |
| `invalid_token` | Bearer access token invalid/expired | Ambil token baru atau login ulang |
| HTTP 429 | Rate limit login/token | Hormati `Retry-After` |

Redirect URI yang tidak terdaftar biasanya menghasilkan halaman error SSO,
bukan redirect ke aplikasi.

## Discovery/issuer

- `iss` di token harus **sama persis** dengan `issuer` discovery.
- Jangan mencampur staging dan produksi.
- Ambil JWKS dari `jwks_uri`; cache dengan TTL wajar dan tangani rotasi `kid`.
- Jangan hardcode endpoint `/auth/*` dari dokumentasi lama.

## Login berhasil, callback gagal

1. Pastikan redirect URI di request sama persis dengan registrasi.
2. Pastikan `code_verifier` yang dikirim saat token exchange adalah pasangan
   `code_challenge` saat authorize.
3. Pastikan code belum dipakai dan belum lewat 2 menit.
4. Pastikan client aktif dan secret benar (confidential).
5. Pastikan callback memvalidasi `state`, bukan hanya code.

## Claim tidak muncul

- `name`/`preferred_username` memerlukan scope `profile`.
- `email`/`email_verified` memerlukan scope `email` dan email user terisi.
- `nip`/`opd_kode`/`opd_nama` memerlukan scope `kepri`.
- `opd_id` tidak dikeluarkan.
- Role tidak pernah menjadi claim SSO.

## Refresh gagal

- `offline_access` harus diminta saat authorize dan ada di allowed scopes.
- Refresh token berputar; jangan memakai token lama.
- Mencabut session SSO akan membuat refresh terkait ditolak.
- Reuse token lama akan mencabut family.

## Aplikasi tidak muncul di portal

Periksa di Admin → Client OAuth:

- client aktif;
- `portal_visible` aktif;
- Homepage URL valid (HTTPS di staging/production, bukan loopback/private);
- akses portal `all` atau grant NIP cocok.

## Status portal degraded

`/healthz` mengembalikan `503` jika probe PostgreSQL gagal. Periksa database,
koneksi pool, dan log auth-server. Portal akan menampilkan gangguan sistem.

## Logout tidak menghapus session aplikasi

RP-initiated logout hanya menghapus session SSO. Aplikasi tetap harus
menghapus session lokalnya sendiri. Sebaliknya, access token JWT tetap valid
sampai `exp` walau session SSO sudah dicabut.

## Informasi yang aman dikirim saat melapor

Sertakan:

- waktu kejadian (WIB), issuer/staging, client_id;
- endpoint/flow yang dipakai;
- kode error dan `state` (bukan token);
- screenshot tanpa token/secret.

Jangan kirim client secret, refresh token, access token, ID token penuh, atau
password.
