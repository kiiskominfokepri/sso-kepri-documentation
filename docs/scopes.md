# Scope & claims

## Scope yang didukung

| Scope | Isi |
|-------|-----|
| `openid` | Wajib OIDC; menghasilkan ID token dan `sub` |
| `profile` | `name`, `preferred_username` |
| `email` | `email`, `email_verified` |
| `kepri` | `nip`, `opd_kode`, `opd_nama` |
| `offline_access` | Mengizinkan refresh token |

Scope lain (`address`, `phone`, `groups`, `attributes`, resource permission
ala Goiabada) **tidak didukung**. Role aplikasi tidak pernah menjadi scope atau
claim SSO.

Setiap client punya `allowed_scopes`. Request di luar daftar akan dipotong;
`openid` otomatis ditambahkan jika client mengizinkannya. Client harus
meminta scope yang sudah disetujui admin.

## Claims

| Claim | ID token | Access token | UserInfo | Syarat |
|-------|----------|--------------|----------|--------|
| `sub` | Ya | Ya | Ya | selalu |
| `iss`, `aud`, `exp`, `iat` | Ya | Ya | — | selalu |
| `auth_time` | Ya | — | — | selalu |
| `nonce` | Ya | — | — | jika dikirim saat authorize |
| `name` | Ya | Ya | Ya | scope `profile` |
| `preferred_username` | Ya | Ya | Ya | scope `profile`, jika diisi |
| `email` | Ya | Ya | Ya | scope `email`, jika diisi |
| `email_verified` | Ya | Ya | Ya | scope `email`, jika email ada |
| `nip` | Ya | Ya | Ya | scope `kepri` |
| `opd_kode` | Ya | Ya | Ya | scope `kepri` |
| `opd_nama` | Ya | Ya | Ya | scope `kepri` |
| `client_id`, `scope`, `jti` | — | Ya | — | access token |

Catatan: `opd_id` **tidak** dikeluarkan saat ini. Gunakan `opd_kode` dan
`opd_nama`, atau simpan mapping OPD di aplikasi.

## Token

- **ID token**: JWT RS256, `aud` = `client_id`, berisi identitas dan
  `auth_time`; `nonce` hanya jika diminta.
- **Access token**: JWT RS256 dengan header `typ: at+jwt`, `aud` =
  `client_id`, berisi `client_id`, `scope`, `jti`, dan claim sesuai scope.
- **Refresh token**: opaque; jangan decode. Simpan hanya di server (confidential)
  atau secure storage (native).
- **UserInfo**: mengembalikan claim sesuai `scope` yang tertanam di access token.

`offline_access` harus diminta saat authorize agar refresh token diterbitkan.
Refresh hanya boleh meminta subset scope awal.

## Contoh ID token (decoded)

```json
{
  "iss": "https://sso.sandbox.kepriprov.go.id",
  "sub": "8f1c2e6a-4b3d-4c9a-9e2f-1a0b3c4d5e6f",
  "aud": "sakip-kepri",
  "exp": 1760000000,
  "iat": 1759999100,
  "auth_time": 1759999080,
  "nonce": "n-0S6_WzA2Mj",
  "name": "Budi Santoso",
  "preferred_username": "198001012010011001",
  "email": "budi.santoso@kepriprov.go.id",
  "email_verified": true,
  "nip": "198001012010011001",
  "opd_kode": "DISKOMINFO",
  "opd_nama": "Dinas Komunikasi dan Informatika"
}
```

## Mapping user

```text
sub  → user.sso_sub   (primary)
nip  → user.nip       (business key / fallback)
name/email/OPD → profil lokal (opsional)
role/permission → database aplikasi, bukan token
```

Jangan memakai email sebagai satu-satunya kunci. Jangan auto-provision akun
admin dari klaim SSO.
