# Alur authorization code + PKCE

## Urutan

1. Aplikasi membuat `state`, `nonce`, dan PKCE verifier/challenge.
2. Browser diarahkan ke `/oauth/authorize`.
3. SSO memvalidasi client dan redirect URI.
4. Jika belum login, pengguna login di SSO.
5. Jika consent client/scope belum ada, pengguna menyetujui.
6. SSO redirect ke `redirect_uri` dengan `code` + `state`.
7. Aplikasi memvalidasi `state` dan menukar code di `/oauth/token` dengan
   `code_verifier`.
8. Aplikasi memvalidasi ID token, mapping user, dan membuat session lokal.
9. Saat logout, aplikasi memanggil `/oauth/logout`.

## PKCE

PKCE wajib untuk **semua** client, termasuk confidential.

```text
code_verifier  = 43–128 karakter acak
code_challenge = BASE64URL(SHA256(code_verifier))
method         = S256
```

Simpan verifier di server/session sampai callback. Jangan mengirim verifier
sebelum token exchange.

## Authorize

Contoh parameter:

```text
GET /oauth/authorize
  response_type=code
  client_id=...
  redirect_uri=https://app.example.go.id/auth/callback
  scope=openid profile email kepri
  state=...
  nonce=...
  code_challenge=...
  code_challenge_method=S256
```

`redirect_uri` harus sama persis dengan nilai yang didaftarkan. PKCE S256,
`response_type=code`, dan scope `openid` divalidasi.

`prompt` yang didukung:

- `login` — paksa login ulang
- `consent` — tampilkan consent
- `none` — tanpa interaksi; jika session/consent tidak ada, error ke redirect
- `none` tidak boleh digabung dengan nilai lain

`max_age` memaksa login ulang jika umur autentikasi melebihi nilai detik.

## Callback dan token exchange

Callback sukses:

```text
https://app.example.go.id/auth/callback?code=...&state=...
```

Callback error:

```text
https://app.example.go.id/auth/callback?error=access_denied&state=...
```

Selalu validasi `state` sebelum memproses code/error.

Token exchange confidential:

```bash
curl -sS -u "$CLIENT_ID:$CLIENT_SECRET" \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d grant_type=authorization_code \
  -d code="$CODE" \
  -d redirect_uri="$REDIRECT_URI" \
  -d code_verifier="$CODE_VERIFIER" \
  https://sso.sandbox.kepriprov.go.id/oauth/token
```

Public client tidak mengirim client secret. Client confidential juga dapat
mengirim `client_id`/`client_secret` di body.

## Validasi ID token

- Signature RS256 dengan key dari JWKS (`kid`)
- `iss` sama dengan issuer discovery
- `aud` memuat `client_id`
- `exp` belum lewat (clock skew kecil, misalnya 60 detik)
- `nonce` cocok dengan yang dikirim
- `auth_time` bila memakai `max_age`

Jangan hanya decode JWT tanpa verifikasi signature.

## Session aplikasi

Setelah validasi:

1. cari user lokal berdasarkan `sub`;
2. fallback ke `nip`; simpan `sub` jika cocok;
3. tolak jika user tidak terdaftar/inactive;
4. ambil role dari database aplikasi;
5. buat session lokal dan simpan `id_token` bila perlu untuk logout.

## Consent

Consent disimpan per user/client/scope. Scope baru atau `prompt=consent`
memunculkan layar persetujuan. Pengguna dapat memilih mengingat persetujuan.

## Refresh token

Refresh hanya tersedia jika `offline_access` disetujui dan ada di
`allowed_scopes` client. Refresh token berputar; token lama tidak boleh dipakai
lagi. Reuse terdeteksi akan mencabut family token.

Refresh token terikat ke session SSO. Jika session dicabut, refresh akan
ditolak dan aplikasi harus memulai login ulang.

## Kesalahan umum

| Error | Penyebab |
|-------|----------|
| `invalid_request` | Parameter hilang, PKCE tidak ada, redirect tidak cocok |
| `unsupported_response_type` | Selain `code` |
| `invalid_scope` | `openid` tidak diminta/tidak diizinkan |
| `login_required` | `prompt=none` tetapi belum login |
| `consent_required` | `prompt=none` tetapi consent belum ada |
| `invalid_grant` | Code/verifier/redirect salah, code kedaluwarsa, refresh dicabut |
| `invalid_client` | Client/secret salah atau inactive |

Redirect URI yang tidak terdaftar ditolak sebagai halaman error SSO, bukan
redirect ke URI asing.
