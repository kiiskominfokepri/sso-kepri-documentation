# Registrasi client

Client didaftarkan oleh operator melalui **Identity Admin**. Tidak ada dynamic
client registration publik.

- Staging admin: `https://admin.sandbox.kepriprov.go.id`
- Produksi: belum aktif sampai cutover.

## Data yang harus disiapkan

| Field | Keterangan |
|-------|------------|
| Client ID | Identifier unik, tidak bisa diubah setelah dibuat |
| Nama aplikasi | Nama yang tampil di consent/admin |
| Tipe client | `confidential` (server-side) atau `public` (tanpa secret) |
| Redirect URIs | Daftar callback **exact match**, satu per baris/koma |
| Post-logout redirect URIs | Daftar tujuan setelah logout, exact match |
| Allowed scopes | Minimal `openid`; rekomendasi `openid profile email kepri` |
| Require PKCE | Selalu aktif; server mewajibkan PKCE S256 |
| Homepage URL | Metadata portal, bukan redirect OAuth |
| Deskripsi & ikon | Metadata katalog portal ASN |
| Akses portal | Semua ASN atau pengguna terpilih (daftar NIP) |

## Confidential vs public

| | Confidential | Public |
|-|--------------|--------|
| Secret | Ada; tampil sekali saat dibuat/rotate | Tidak ada |
| Cocok untuk | Server-side web, BFF | Native/desktop, aplikasi tanpa backend aman |
| Client auth di token | Basic atau `client_secret_post` | Tanpa secret |
| PKCE | Wajib | Wajib |
| Simpan refresh token | Server-side | Secure storage perangkat |

**Jangan** menaruh secret di JavaScript browser, mobile app, atau repository.
Aplikasi SPA browser yang berbeda origin juga tidak dapat menukar code langsung
ke token endpoint kecuali ada BFF/proxy same-origin; gunakan backend.

## Redirect URI

Redirect URI dibandingkan string persis:

```text
https://app.kepriprov.go.id/auth/callback
```

Tidak ada wildcard, suffix matching, atau normalisasi trailing slash. Daftarkan
semua variasi yang benar-benar dipakai, misalnya:

```text
https://app.kepriprov.go.id/auth/callback
http://localhost:8080/auth/callback   # hanya development
```

Post-logout redirect juga harus terdaftar persis. Untuk native app, daftarkan
custom scheme/universal link yang dipakai, misalnya
`id.kepri.app:/oauth/callback`.

## Scope

Client hanya boleh meminta scope yang ada di `allowed_scopes`. Rekomendasi:

| Jenis aplikasi | Scope |
|----------------|-------|
| Web server-side | `openid profile email kepri` |
| Web + refresh | `openid profile email kepri offline_access` |
| Native/desktop | `openid profile email kepri` (refresh sesuai kebutuhan) |

`offline_access` tidak otomatis; harus diminta dan diizinkan client.

## Secret

- Secret hanya ditampilkan sekali saat pembuatan/rotate.
- Simpan di secret manager, bukan `.env` yang di-commit.
- Rotasi secret akan membuat secret lama tidak valid; lakukan koordinasi deploy.
- Jika secret bocor, rotate segera dan cabut session/refresh token terkait.

## Setelah registrasi

1. Dapatkan discovery document.
2. Implementasikan authorization code + PKCE.
3. Uji login, callback, mapping user, logout.
4. Uji penolakan user inactive/tidak terdaftar.
5. Uji refresh hanya jika memakai `offline_access`.

Untuk metadata katalog portal (homepage, deskripsi, ikon), lihat juga
[Operasi Admin](admin-operations.md).
