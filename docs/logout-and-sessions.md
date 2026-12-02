# Logout & sesi

## Dua session yang berbeda

- **Session aplikasi**: cookie/session milik RP.
- **Session SSO**: cookie HttpOnly milik SSO, berlaku lintas aplikasi di
  domain yang sama.

Logout dari aplikasi tidak otomatis menghapus session SSO. Sebaliknya, logout
SSO tidak menghapus session aplikasi yang sudah terlanjur dibuat.

## RP-initiated logout

1. Hapus session aplikasi.
2. Redirect browser ke:

```text
{end_session_endpoint}
  ?id_token_hint={id_token}
  &post_logout_redirect_uri=https://app.example.go.id/
  &client_id={client_id}
  &state={optional}
```

`post_logout_redirect_uri` harus terdaftar exact di client. `client_id` boleh
dihilangkan jika dapat diturunkan dari `id_token_hint`, tetapi mengirimkannya
lebih eksplisit.

SSO akan:

- memvalidasi `id_token_hint` bila ada;
- mencabut session SSO;
- mencabut refresh token yang terikat pada session tersebut;
- mencabut refresh token user untuk client tersebut;
- redirect ke `post_logout_redirect_uri` dengan `state` jika valid.

Jika tidak ada `post_logout_redirect_uri`, SSO menampilkan halaman session
berakhir.

## Access token setelah logout

Access token adalah JWT dengan TTL pendek (default 15 menit). Setelah logout,
access token yang sudah terbit **tetap valid sampai `exp`**. Tidak ada
revocation/introspection endpoint saat ini; jangan mengandalkan pencabutan
instan access token.

## Session di portal

Pengguna yang login ke portal SSO dapat:

- melihat sesi aktif;
- mencabut satu sesi lain;
- mencabut semua sesi lain;
- mengganti password (semua sesi lain dan refresh token dicabut).

Session yang dicabut tidak dapat dipakai untuk authorize berikutnya. Refresh
token yang terikat pada session itu juga ditolak.

## Refresh token

- Opaque, hanya untuk scope `offline_access`.
- Berputar saat dipakai; token lama menjadi tidak valid.
- Reuse token lama dianggap serangan dan mencabut family.
- Terikat ke session SSO; mencabut session membuat refresh gagal.
- Untuk confidential client, simpan di server. Untuk native, simpan di secure
  storage.

## Logout lokal SSO

Halaman portal juga menyediakan tombol **Keluar** yang memanggil logout lokal
SSO, mencabut session dan refresh token terkait, lalu menampilkan halaman
session berakhir.

## Checklist

- [ ] Clear session aplikasi sebelum redirect logout SSO
- [ ] Simpan `id_token` server-side untuk hint
- [ ] Daftarkan post-logout URI exact
- [ ] Tangani `state` pada redirect logout
- [ ] Jangan berharap access token langsung mati setelah logout
- [ ] Uji session revoke dari portal/admin
