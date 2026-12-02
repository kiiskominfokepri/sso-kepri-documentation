# Tentang SSO Kepri

SSO Kepri dikembangkan sebagai OpenID Provider internal Pemerintah Provinsi
Kepulauan Riau untuk menggantikan engine Goiabada. Fokusnya adalah autentikasi
ASN yang dapat diintegrasikan aplikasi lintas OPD tanpa membawa role aplikasi
ke dalam token.

## Ruang lingkup

- Login ASN, consent, dan session SSO
- OIDC authorization code + PKCE S256
- Access/ID token JWT dan refresh token opaque
- Portal ASN: katalog aplikasi, keamanan/session, riwayat login, bantuan
- Admin: user, OPD, client OAuth, settings, import, audit, session
- Audit dan hardening dasar (rate limit, CSP, cookie, session revocation)

## Di luar ruang lingkup

- Role/permission aplikasi
- MFA wajib untuk seluruh ASN
- Client credentials untuk service account
- Dynamic client registration
- Revocation/introspection endpoint
- Migrasi password dari engine lama

## Kontak

Untuk pendaftaran client dan insiden, gunakan kanal resmi Diskominfo Kepri.
Dokumentasi ini tidak memuat kredensial atau secret.

## Versi dokumentasi

Dokumentasi ini diperbarui **Desember 2026** untuk mengikuti implementasi
staging terbaru. Kontrak yang mengikat tetap adalah discovery document dan
perilaku server aktual. Jika ada perbedaan, discovery/implementasi menang.

## Lisensi

Lihat [Lisensi](license.md). Repository dokumentasi menggunakan Apache License
2.0.
