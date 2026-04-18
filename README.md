# Deploy produksi (Docker + Nginx)

Stack: **MongoDB 7**, **Express API**, **Next.js (standalone)**, **Nginx** reverse proxy.

## Prasyarat

- Docker & Docker Compose v2
- Akses ke repo monorepo `barber/` (folder ini berada di `barber/barber-deployment/`)

## Cepat mulai

Dari **root repo** `barber/` (bukan dari dalam `barber-deployment/`):

```bash
cp barber-deployment/.env.example .env
# Edit .env — wajib: MONGO_ROOT_PASSWORD, MONGODB_URI (sesuai password), JWT_SECRET

docker compose -f barber-deployment/docker-compose.prod.yml --env-file .env up -d --build
```

Buka browser: `http://SERVER_IP` (atau `http://localhost` jika lokal).

- UI: `/`
- API: `/api/...`
- Health API: `GET /health`

## Variabel penting

| Variabel | Keterangan |
|----------|------------|
| `MONGODB_URI` | Harus memakai hostname `mongo` (nama service Compose), bukan `localhost`. |
| `NEXT_PUBLIC_API_URL` | Jika satu domain lewat Nginx, gunakan `/api`. Setelah mengubah ini, **build ulang** image `ui`. |
| `JWT_SECRET` | String acak kuat untuk produksi. |
| `HTTP_PORT` | Port host untuk Nginx (default `80`). |

## HTTPS (Let’s Encrypt) — ringkas

1. Pasang sertifikat di host (mis. `certbot certonly --standalone -d domain.com`) **saat container nginx berhenti**, atau gunakan [nginx-proxy + acme-companion](https://github.com/nginx-proxy/acme-companion).
2. Tambahkan volume ke service `nginx` untuk `fullchain.pem` & `privkey.pem`, lalu extend config dengan blok `listen 443 ssl` (contoh bisa ditambahkan di file terpisah `conf.d/ssl.conf`).

Untuk produksi publik, **selalu** aktifkan TLS.

## Perintah berguna

```bash
# Log
docker compose -f barber-deployment/docker-compose.prod.yml --env-file .env logs -f

# Stop
docker compose -f barber-deployment/docker-compose.prod.yml --env-file .env down

# Stop + hapus volume DB (hati-hati)
docker compose -f barber-deployment/docker-compose.prod.yml --env-file .env down -v
```

## Catatan `next.config.js`

Frontend memakai `output: 'standalone'` agar image Docker kecil dan cepat. Build UI membutuhkan perintah di atas (bukan `Dockerfile` lama di `barber-ui/` yang mode dev).

## Troubleshooting

- **UI tidak kena API**: pastikan `NEXT_PUBLIC_API_URL` sama dengan cara browser mengakses API (biasanya `/api` + satu domain).
- **Mongo gagal connect**: tunggu healthcheck `mongo` hijau; periksa `MONGODB_URI` dan `authSource=admin` jika pakai root user.
