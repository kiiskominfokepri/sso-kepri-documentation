# Mobile, native & SPA

## Pilih arsitektur

| Jenis aplikasi | Client type | Token exchange |
|----------------|-------------|----------------|
| iOS/Android/desktop native | Public | Langsung dari aplikasi, tanpa secret |
| SPA browser + backend | Confidential di BFF | BFF menukar code; browser tidak melihat token |
| SPA browser tanpa backend | Public | **Tidak didukung default**: auth-server belum mengirim CORS; gunakan BFF/proxy |

Jangan menaruh client secret di aplikasi mobile, desktop, atau JavaScript
browser.

## Native apps

Gunakan system browser, bukan embedded WebView:

- iOS: `ASWebAuthenticationSession`
- Android: Custom Tabs / AppAuth
- Desktop: browser sistem + loopback/custom scheme

Redirect URI didaftarkan **exact match**, misalnya:

```text
id.kepri.app:/oauth/callback
```

Atau universal link:

```text
https://app.kepriprov.go.id/auth/callback
```

Alur:

1. Buat `state`, `nonce`, PKCE verifier/challenge.
2. Buka authorization endpoint di system browser.
3. Terima callback dan validasi `state`.
4. Tukar code di token endpoint tanpa client secret.
5. Validasi ID token (signature, `iss`, `aud`, `exp`, `nonce`).
6. Simpan token di Keychain/Keystore, bukan plaintext.
7. Mapping user dan session lokal.
8. Logout aplikasi + RP-initiated logout.

Refresh token boleh disimpan di secure storage hanya jika `offline_access`
disetujui. Token tetap dapat dicabut jika session SSO dicabut.

## SPA dengan BFF

Pola yang disarankan:

```text
Browser → BFF (session cookie) → SSO authorization code + PKCE
                              → token exchange (secret di BFF)
                              → session server-side
```

Browser tidak menerima access/refresh token. BFF yang memanggil SSO dan
menyimpan secret.

## SPA tanpa backend

Auth-server belum mengaktifkan CORS untuk `/oauth/token`. Browser SPA di origin
berbeda tidak dapat menukar authorization code langsung. Pilihan:

- gunakan BFF/server-side proxy;
- host aplikasi dan token exchange pada origin yang sama dengan proxy;
- jangan menggunakan implicit flow (tidak didukung).

## Checklist

- [ ] Client type `public` (native) atau confidential di BFF
- [ ] PKCE S256
- [ ] State/nonce
- [ ] Redirect URI custom scheme/universal link terdaftar exact
- [ ] System browser, bukan WebView
- [ ] Token di secure storage
- [ ] Refresh token hanya jika `offline_access`
- [ ] Logout aplikasi + SSO
- [ ] Tidak ada client secret di binary/browser
