# Endpoint OIDC

Issuer staging:

```text
https://sso.sandbox.kepriprov.go.id
```

Endpoint di bawah berasal dari discovery staging. Produksi akan memakai issuer
sendiri setelah cutover.

| Endpoint | Method | Path |
|----------|--------|------|
| Discovery | GET | `/.well-known/openid-configuration` |
| JWKS | GET | `/.well-known/jwks.json` |
| Authorization | GET | `/oauth/authorize` |
| Token | POST | `/oauth/token` |
| UserInfo | GET/POST | `/oauth/userinfo` |
| End session | GET/POST | `/oauth/logout` |
| Health | GET | `/healthz` |

## Discovery

```bash
curl -sS https://sso.sandbox.kepriprov.go.id/.well-known/openid-configuration
```

Field penting saat ini:

- `response_types_supported`: `code`
- `grant_types_supported`: `authorization_code`, `refresh_token`
- `code_challenge_methods_supported`: `S256`
- `token_endpoint_auth_methods_supported`: `client_secret_basic`,
  `client_secret_post`
- `id_token_signing_alg_values_supported`: `RS256`
- scopes: `openid profile email kepri offline_access`

Jangan mengiklankan atau memakai `client_credentials`, implicit, password
grant, device code, atau revocation endpoint — belum tersedia.

## Authorization

`GET /oauth/authorize`

| Parameter | Wajib | Catatan |
|-----------|-------|---------|
| `client_id` | Ya | Client aktif |
| `redirect_uri` | Ya | Exact match daftar client |
| `response_type` | Ya | Hanya `code` |
| `scope` | Ya | Minimal `openid` |
| `state` | Sangat disarankan | Dikembalikan apa adanya |
| `nonce` | Disarankan | Masuk ke ID token jika dikirim |
| `code_challenge` | Ya | PKCE |
| `code_challenge_method` | Ya | Hanya `S256` |
| `prompt` | Tidak | `login`, `consent`, `none`; `none` tidak boleh digabung |
| `max_age` | Tidak | Detik; memaksa re-auth jika umur session melebihi |

Response sukses berupa redirect ke `redirect_uri` dengan `code` dan `state`
di query string. Tidak ada `response_mode` `form_post`/`fragment` yang
didukung.

Pada client/scope yang belum pernah disetujui, pengguna melihat layar consent.
Jika `prompt=none` dan login/consent belum ada, SSO mengembalikan
`login_required` atau `consent_required` ke redirect URI.

## Token

`POST /oauth/token` dengan
`Content-Type: application/x-www-form-urlencoded`.

### Authorization code

| Parameter | Wajib |
|-----------|-------|
| `grant_type=authorization_code` | Ya |
| `code` | Ya |
| `redirect_uri` | Ya, sama dengan authorize |
| `code_verifier` | Ya |
| client auth | Confidential: Basic atau `client_secret`; public: tanpa secret |

### Refresh token

| Parameter | Wajib |
|-----------|-------|
| `grant_type=refresh_token` | Ya |
| `refresh_token` | Ya |
| `scope` | Opsional; hanya subset scope awal |
| client auth | Sesuai tipe client |

Response authorization code berisi `access_token`, `token_type`, `expires_in`,
`id_token`, `scope`, dan `refresh_token` jika `offline_access` disetujui.
Refresh response memutar refresh token dan mengembalikan token baru.

Error menggunakan format OAuth JSON:

```json
{
  "error": "invalid_grant",
  "error_description": "Authorization code expired"
}
```

## UserInfo

`GET` atau `POST /oauth/userinfo` dengan:

```http
Authorization: Bearer <access_token>
```

Access token diverifikasi sebagai JWT RS256. Response berisi klaim sesuai scope
yang tertanam di token. Jangan memakai UserInfo sebagai pengganti validasi ID
token saat login.

## Logout

`GET` atau `POST /oauth/logout`:

| Parameter | Catatan |
|-----------|---------|
| `id_token_hint` | ID token yang diterbitkan SSO |
| `post_logout_redirect_uri` | Harus terdaftar di client |
| `client_id` | Diperlukan jika tidak dapat diturunkan dari ID token |
| `state` | Dikembalikan pada redirect logout |

Logout mencabut session SSO dan refresh token yang terikat. Access token yang
sudah terbit tetap berlaku sampai `exp`. Lihat [Logout & sesi](logout-and-sessions.md).

## Health

```bash
curl -sS https://sso.sandbox.kepriprov.go.id/healthz
```

`200` + `database:true` berarti auth-server dan PostgreSQL dapat dijangkau;
`503` + `status:"degraded"` berarti probe database gagal. Status ini dipakai
portal dan dapat dipakai monitoring.
