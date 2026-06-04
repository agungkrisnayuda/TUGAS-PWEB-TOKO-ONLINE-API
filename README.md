I Komang Gede Agung Krisna Yuda Kurniawan
2401010030
Sistem Informasi

# Toko Online API

RESTful API Toko Online menggunakan Laravel & Sanctum

## Tech Stack
- Laravel 11
- Laravel Sanctum
- MySQL

## Instalasi

```bash
git clone https://github.com/agungkrisnayuda/TUGAS-PWEB-TOKO-ONLINE-API.git
cd TUGAS-PWEB-TOKO-ONLINE-API
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```

## Endpoints

| Method | URL | Keterangan |
|--------|-----|-----------|
| POST | /api/auth/register | Register |
| POST | /api/auth/login | Login |
| POST | /api/auth/logout | Logout |
| GET/POST | /api/products | List & buat produk |
| GET/PUT/DELETE | /api/products/{id} | Detail, edit, hapus produk |
| GET/POST | /api/users | List & buat user |
| GET/PUT/DELETE | /api/users/{id} | Detail, edit, hapus user |
| GET/POST | /api/transactions | List & buat transaksi |
| GET/PUT/DELETE | /api/transactions/{id} | Detail, edit, hapus transaksi |
EOF

git add README.md
git commit -m "add README"
git push
