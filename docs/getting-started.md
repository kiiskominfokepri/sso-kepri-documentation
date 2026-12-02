# Mulai cepat

Panduan minimum untuk menghubungkan aplikasi server-side ke SSO Kepri.

## 1. Siapkan informasi client

Minta admin SSO mendaftarkan client dan siapkan:

- `client_id`
- `client_secret` (hanya confidential/server-side)
- redirect URI **persis** (scheme, host, port, path, trailing slash)
- post-logout redirect URI **persis** (opsional tetapi disarankan)
- scope: minimal `openid`; rekomendasi `openid profile email kepri`
- `offline_access` hanya jika aplikasi membutuhkan refresh token

Lihat [Registrasi client](client-registration.md).

## 2. Ambil discovery

```bash
curl -sS https://sso.sandbox.kepriprov.go.id/.well-known/openid-configuration
```

Gunakan `issuer` dari response untuk validasi token. Jangan mencampur token
staging dengan produksi.

## 3. Buat authorization request

Aplikasi membuat:

- `state` acak, disimpan server-side/secure cookie
- `nonce` acak, disimpan untuk validasi ID token
- verifier PKCE 43–128 karakter
- `code_challenge = BASE64URL(SHA256(verifier))`

Redirect browser ke:

```text
{authorization_endpoint}
  ?response_type=code
  &client_id=...
  &redirect_uri=...
  &scope=openid%20profile%20email%20kepri
  &state=...
  &nonce=...
  &code_challenge=...
  &code_challenge_method=S256
```

PKCE **wajib** untuk semua client, termasuk confidential.

## 4. Tangani callback

Setelah pengguna login dan menyetujui consent, SSO mengirim:

```text
{redirect_uri}?code=...&state=...
```

Validasi `state`, lalu tukar code di token endpoint:

```bash
curl -sS -u "$CLIENT_ID:$CLIENT_SECRET" \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d grant_type=authorization_code \
  -d code="$CODE" \
  -d redirect_uri="$REDIRECT_URI" \
  -d code_verifier="$CODE_VERIFIER" \
  https://sso.sandbox.kepriprov.go.id/oauth/token
```

Public client tidak mengirim secret. Client authentication confidential dapat
memakai HTTP Basic atau `client_secret_post`.

## 5. Validasi dan mapping

Minimal validasi ID token:

- signature RS256 via JWKS
- `iss` = issuer discovery
- `aud` = `client_id`
- `exp` belum lewat (clock skew kecil)
- `nonce` cocok

Mapping user:

1. cari user lokal berdasarkan `sub`;
2. jika belum ada, cari berdasarkan `nip` lalu simpan `sub`;
3. jika tetap tidak ada, tolak — jangan auto-provision admin;
4. role tetap dari database aplikasi.

## 6. Buat session aplikasi

Simpan `sub`, `nip`, profil yang diperlukan, dan `id_token` (jika akan memakai
RP-initiated logout) di session server-side. Jangan menaruh client secret,
refresh token, atau access token di browser.

## 7. Logout

Clear session aplikasi, lalu redirect ke `end_session_endpoint` dengan
`id_token_hint` dan `post_logout_redirect_uri` yang terdaftar. Lihat
[Logout & sesi](logout-and-sessions.md).

## Checklist

- [ ] Redirect URI exact match
- [ ] PKCE S256 aktif
- [ ] `state` dan `nonce` divalidasi
- [ ] Signature/issuer/audience/exp ID token divalidasi
- [ ] Mapping memakai `sub`, fallback `nip`
- [ ] Role dari DB aplikasi, bukan claim SSO
- [ ] HTTPS di staging/produksi
- [ ] Secret hanya di server/secret manager
- [ ] Logout aplikasi + SSO teruji
