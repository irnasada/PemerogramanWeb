# Full-Stack Web Boilerplate

A modern full-stack web application boilerplate using Vite (React), Golang, and PostgreSQL, fully containerized with Docker for various environments.

## 🚀 Teknologi yang Digunakan

*   **Frontend**: React, TypeScript, Vite
*   **Backend**: Golang, Gin Framework, GORM
*   **Database**: PostgreSQL
*   **DevOps**: Docker, Docker Compose, GitHub Actions (CI/CD)

## 📁 Struktur Proyek

```text
.
├── backend/                  # Source code Golang (Gin + GORM)
│   ├── main.go               # Entrypoint Backend
│   └── Dockerfile            # Dockerfile Backend
├── frontend/                 # Source code Frontend (Vite + React)
│   ├── src/                  # Source code React (.tsx)
│   ├── Dockerfile.dev        # Dockerfile untuk Local Development
│   └── Dockerfile            # Dockerfile untuk Production (Multi-stage + Nginx)
├── .github/workflows/        # Konfigurasi GitHub Actions
├── docker-compose.dev.yml    # Konfigurasi Docker Local Development
├── docker-compose.staging.yml# Konfigurasi Docker Staging
└── docker-compose.prod.yml   # Konfigurasi Docker Production
```

## 🛠️ Persiapan Awal

1.  Pastikan **Docker Desktop** atau Docker Engine telah terpasang di sistem Anda.
2.  Duplikasi file environment (opsional untuk dev, karena sudah ada nilai default).
    ```bash
    cp .env.example .env
    ```

## 💻 Menjalankan di Lokal (Development)

Untuk menjalankan seluruh stack pada env localhost Anda (dengan fitur Hot-Reloading dan file sync):

```bash
docker compose -f docker-compose.dev.yml up --build
```

Setelah semua container aktif ("running"):
- **Frontend App**: Kunjungi [http://localhost:5173](http://localhost:5173)
- **Backend API**: Kunjungi [http://localhost:8080/api/health](http://localhost:8080/api/health)
- **Database**: Port lokal `5432` terhubung ke PostgreSQL.

> **Tips Pengembangan**: Setiap kali Anda melakukan *save* pada file di dalam folder `frontend/` atau `backend/`, Docker akan mencoba memproses perubahannya secara instan. 

## 🌐 Mode Staging

Environment staging mensimulasikan lingkungan production namun biasanya digunakan untuk pengetesan/QA internal.

```bash
docker compose -f docker-compose.staging.yml up --build -d
```
Pada mode staging, Frontend akan di-build secara terkompilasi menggunakan Nginx (berjalan di Port 80 container).

## 🚀 Mode Production

Untuk deploy ke server Production yang sesungguhnya. Konfigurasi ini memiliki auto-restart rules dan dioptimisasi. Frontend juga akan mensupport pemetaan port `80` (HTTP) dan `443` (HTTPS) secara *by design* (sertifikat SSL bisa ditambahkan di konfigurasi proxy).

```bash
docker compose -f docker-compose.prod.yml up --build -d
```

## 🔄 CI/CD (GitHub Actions)

Repositori ini sudah memiliki file `.github/workflows/ci.yml`. Saat Anda melakukan `git push` ke cabang `main`, GitHub Actions akan secara otomatis menjalankan:
1. Pengecekan build **Golang**.
2. Pengecekan build **Vite React**.

Ini digunakan untuk memastikan tidak ada kode bermasalah (error syntax) yang di-deploy ke server utama.
