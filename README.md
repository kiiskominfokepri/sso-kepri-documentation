# SSO Kepri Documentation

Dokumentasi publik untuk **SSO Kepri** — OpenID Provider milik Pemerintah
Provinsi Kepulauan Riau. Dokumen ini menggantikan panduan lama berbasis
Goiabada (`/auth/*`, scope `authserver:*`, dan klaim lama).

- Situs: <https://kiiskominfokepri.github.io/sso-kepri-documentation/>
- Source: `docs/`
- Generator: MkDocs Material

## Pratinjau lokal

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
mkdocs serve
```

Buka <http://127.0.0.1:8000/>.

## Struktur

| Area | Isi |
|------|-----|
| Untuk Integrator | Discovery, endpoint, scope/claims, alur OIDC, registrasi client, contoh integrasi |
| Untuk Operator | Admin SSO, client, user, sesi, settings, audit |
| Tentang | Status lingkungan, batas tanggung jawab, lisensi |

Push ke `master` membangun situs dengan `mkdocs build --strict` lalu
mendeploy ke branch `gh-pages`.
