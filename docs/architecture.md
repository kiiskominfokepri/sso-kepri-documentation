# Arsitektur & batas tanggung jawab

## Komponen

```text
Browser / aplikasi native
        │
        ▼
Aplikasi (relying party, mis. SAKIP)
        │  redirect authorize
        ▼
SSO Kepri auth-server
  ├─ login, consent, password reset
  ├─ session SSO + audit
  ├─ authorization code + PKCE
  └─ token, userinfo, JWKS, logout
        │
        ▼
PostgreSQL SSO
  users, OPD, credentials, sessions, clients,
  authorization codes, refresh tokens, audit, settings
```

Admin SSO (`Identity Admin`) adalah aplikasi Vue yang memakai session SSO dan
tabel `admin_users`; ia mengelola user, OPD, client, import, audit, dan
settings.

## Batas tanggung jawab

| SSO Kepri | Aplikasi (RP) |
|-----------|----------------|
| Siapa pengguna (`sub`, NIP, OPD) | Role dan permission |
| Login, password, MFA admin opsional | MFA/OTP aplikasi sendiri |
| Consent dan session SSO | Session dan cookie aplikasi |
| Access/ID token dan refresh token | Menyimpan token di server sendiri |
| Audit login dan perubahan akun | Audit aktivitas bisnis aplikasi |

SSO **tidak** mengeluarkan role, permission, atau keputusan otorisasi aplikasi.

## Token

| Token | Format | Fungsi |
|-------|--------|--------|
| ID token | JWT RS256 | Identitas pengguna untuk RP |
| Access token | JWT RS256 (`typ: at+jwt`) | Bearer untuk UserInfo/API yang trust SSO |
| Refresh token | Opaque | Rotasi refresh, hanya untuk `offline_access` |
| Authorization code | Opaque, sekali pakai | Ditukar di token endpoint |

Default TTL: access/ID token **15 menit**, refresh **8 jam**, authorization
code **2 menit**, session idle **1 jam**, session absolute **8 jam**. Nilai
dapat dikonfigurasi operator.

## Session dan refresh

- Session SSO disimpan di PostgreSQL dan cookie HttpOnly.
- Refresh token terikat pada session SSO yang menerbitkannya.
- Mencabut session dari halaman Keamanan atau admin ikut mencabut refresh token
  yang terikat pada session tersebut.
- Refresh token berputar setiap kali dipakai; reuse token lama akan mencabut
  family-nya.
- Access token yang sudah terbit tetap valid sampai `exp`; tidak ada
  revocation/introspection endpoint pada versi ini.

## Lingkungan

- **Staging** aktif di `https://sso.sandbox.kepriprov.go.id`.
- **Produksi** belum diaktifkan; jangan mengarahkan client production ke
  staging.

## Legacy

Engine Goiabada tidak dilanjutkan. Endpoint, scope, ACR, dan model klaim
Goiabada tidak menjadi kontrak SSO Kepri. Gunakan discovery document.
