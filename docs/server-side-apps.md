# Server-side apps

Pola ini berlaku untuk Laravel, CodeIgniter, Rails, Express, Go, atau backend
lain yang dapat menyimpan client secret.

## Konfigurasi

Gunakan issuer dan endpoint dari discovery, bukan path hardcode lama:

```text
SSO_ISSUER=https://sso.sandbox.kepriprov.go.id
SSO_CLIENT_ID=...
SSO_CLIENT_SECRET=...
SSO_REDIRECT_URI=https://app.example.go.id/auth/callback
SSO_POST_LOGOUT_URI=https://app.example.go.id/
```

Scopes:

```text
openid profile email kepri
```

Tambahkan `offline_access` hanya jika aplikasi membutuhkan refresh token.

## Route aplikasi

Minimal ada dua route:

| Route | Fungsi |
|-------|--------|
| `GET /auth/login` | buat state/nonce/PKCE, redirect ke SSO |
| `GET /auth/callback` | validasi state, tukar code, buat session lokal |

Logout aplikasi juga harus memanggil end-session SSO.

## Alur implementasi

```text
/auth/login:
  state = random
  nonce = random
  verifier = random 43–128 chars
  challenge = BASE64URL(SHA256(verifier))
  simpan state, nonce, verifier di session
  redirect ke authorization_endpoint + params

/auth/callback:
  tolak jika error
  validasi state
  POST token_endpoint (code, redirect_uri, verifier)
  validasi ID token (signature, iss, aud, exp, nonce)
  mapping user: sub → fallback nip
  buat session aplikasi
  redirect ke dashboard
```

Jangan membuat session aplikasi sebelum validasi ID token dan pengecekan user
lokal.

## Laravel

Laravel Socialite dapat dipakai lewat custom provider OIDC/OAuth2. Pastikan:

- Endpoint diambil dari discovery, bukan `/auth/*`.
- `usesPKCE = true` dan method `S256`.
- `state`/`nonce` divalidasi.
- ID token diverifikasi dengan library JWT, bukan hanya di-decode.
- Mapping memakai `sub`; fallback `nip`.
- Role tetap dari tabel role Laravel.

Pola provider lama di dokumentasi Goiabada **tidak boleh** dipakai apa adanya:
path endpoint, PKCE, dan mapping user-nya berbeda.

Contoh konfigurasi:

```php
// config/services.php
'sso-kepri' => [
    'issuer' => env('SSO_ISSUER'),
    'client_id' => env('SSO_CLIENT_ID'),
    'client_secret' => env('SSO_CLIENT_SECRET'),
    'redirect' => env('SSO_REDIRECT_URI'),
],
```

Controller callback secara konseptual:

```php
$claims = $oidc->exchangeCodeAndValidate($request->query('code'), $session);
$user = User::where('sso_sub', $claims['sub'])->first()
    ?? User::where('nip', $claims['nip'] ?? null)->first();

abort_unless($user && $user->isActive(), 403, 'Akun tidak terdaftar di aplikasi.');

$user->forceFill(['sso_sub' => $claims['sub']])->save();
Auth::login($user);
```

Ini pseudocode: sesuaikan dengan library OIDC dan model user aplikasi.

## Menyimpan token

- ID token: dapat disimpan di session server untuk `id_token_hint` saat logout.
- Access token: hanya jika aplikasi memanggil API yang membutuhkan Bearer.
- Refresh token: server-side, terenkripsi bila memungkinkan.
- Jangan menaruh token di cookie yang dapat dibaca JavaScript.

## Error handling

- `state` tidak cocok → tolak callback.
- `invalid_grant` → mulai login ulang.
- User tidak ada/inactive → 403 dengan pesan yang tidak membocorkan detail.
- Jangan log code, access token, ID token, atau refresh token.

## Checklist

- [ ] Secret hanya server-side
- [ ] Redirect URI exact
- [ ] PKCE S256
- [ ] State/nonce
- [ ] Verifikasi signature dan claims ID token
- [ ] Mapping `sub`/`nip`
- [ ] Role dari DB lokal
- [ ] Logout SSO
- [ ] Refresh token test (jika dipakai)
