# SSO Kepri

SSO Kepri adalah **OpenID Provider (OP)** terpusat untuk aplikasi Pemerintah
Provinsi Kepulauan Riau. Aplikasi cukup menjadi **relying party (RP)** OIDC;
autentikasi, sesi, password, MFA admin, dan audit ditangani SSO.

```text
Pengguna → Aplikasi (RP) → SSO Kepri → login + consent → authorization code
                                      → token exchange
                                      → aplikasi membuat session lokal
```

## Prinsip

1. **AuthN only** — SSO menentukan siapa pengguna; role/permission tetap di
   database aplikasi.
2. **OIDC/OAuth 2.0 standar** — authorization code + PKCE S256.
3. **Identitas stabil** — `sub` adalah UUID teknis; `nip` adalah business key.
4. **Client eksplisit** — redirect URI, scope, dan secret didaftarkan admin.
5. **Tidak ada migrasi password lama** — SSO Kepri adalah greenfield.

## Lingkungan

| Lingkungan | Issuer | Status |
|------------|--------|--------|
| Staging | `https://sso.sandbox.kepriprov.go.id` | Aktif |
| Produksi | `https://sso.kepriprov.go.id` | **Belum aktif** sampai cutover diumumkan |

> Selalu gunakan nilai dari `/.well-known/openid-configuration`, jangan
> hardcode endpoint selain sebagai konfigurasi awal. Staging dan produksi
> adalah issuer yang berbeda; token/klaim tidak boleh dicampur.

Admin staging: `https://admin.sandbox.kepriprov.go.id`.

## Dokumen lama tidak berlaku

Panduan lama SSO Kepri (Goiabada) memakai `/auth/authorize`, `/auth/token`,
scope `authserver:*`, `acr_values`, dan klaim yang berbeda. Jangan memakai
panduan itu untuk implementasi baru. Kontrak yang berlaku adalah discovery
document dan halaman-halaman di situs ini.

## Mulai dari sini

1. [Mulai cepat](getting-started.md)
2. [Endpoint OIDC](endpoints.md)
3. [Scope & claims](scopes.md)
4. [Registrasi client](client-registration.md)
5. [Alur authorization code](authorization-code-flow.md)

## Dukungan

Untuk pendaftaran client, perubahan redirect URI, atau masalah akun ASN,
hubungi admin SSO/OPD melalui kanal yang ditetapkan Diskominfo Kepri. Jangan
mengirim client secret, refresh token, atau ID token penuh ke tiket bantuan.
