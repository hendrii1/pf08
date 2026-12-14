# Laravel Authentication (pf08) — Pemrograman Framework (Modul 08)

**Pengembang:**
- **Nama:** Muhammad Hendri Adi Fardana
- **NIM:** `1204220127`
- **Kelas:** `IS-05-01` — S1 Sistem Informasi, Telkom University Surabaya

---

## Ringkasan & Highlight Proyek

Implementasi autentikasi pengguna (**Login** dan **Register**) pada aplikasi web **Laravel** menggunakan **Laravel UI** (`bootstrap --auth`) serta basis data **MySQL** (`laravel_auth`), termasuk penyesuaian antarmuka *login* pada bagian latihan (*Employee Data Master*).

- **Scaffolding & Alur Auth:** Mengonfigurasi rute, *controller* (`LoginController`, `RegisterController`), dan *view* Blade (`login.blade.php`, `register.blade.php`) untuk pendaftaran dan *login* pengguna.
- **Integrasi Database:** Menghubungkan aplikasi ke MySQL (`laravel_auth`) dan menjalankan migrasi tabel (termasuk `users`).
- **Kustomisasi Tampilan:** Menyesuaikan halaman *login* pada sesi latihan/aplikasi *Employee Data Master* dengan navigasi dan *logout* setelah masuk.

## Tautan & Stack Utama

- **Repository GitHub:** `https://github.com/hendrii1/pf08`
- **Teknologi:** Laravel, PHP, Laravel UI, Bootstrap, Blade, MySQL

## Cara Menjalankan

1. Konfigurasikan basis data MySQL (`laravel_auth`) pada `.env` dan jalankan migrasi:
   ```bash
   php artisan migrate