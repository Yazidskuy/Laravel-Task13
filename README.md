# Task Management

Aplikasi to-do list sederhana berbasis Laravel. Dari halaman utama bisa tambah tugas, lihat daftar tugas, edit tugas (termasuk ganti status), dan hapus tugas.

## Fitur

- Tambah tugas: nama tugas dan deskripsi wajib diisi
- Daftar tugas dalam tabel, status ditampilkan sebagai badge (`pending` = kuning, `completed` = hijau)
- Edit tugas lewat halaman terpisah, status bisa diganti antara `pending` dan `completed`
- Hapus tugas langsung dari daftar
- Pesan sukses setelah tambah, edit, dan hapus

## Teknologi

- PHP 8.2+ dan Laravel 12
- MySQL
- Bootstrap 5 (lewat CDN) untuk tampilan

## Cara menjalankan

1. Masuk ke folder project ini, lalu jalankan:

   ```
   composer install
   ```

2. Salin file `.env.example` menjadi `.env`, buat database baru (misalnya `task_management`), lalu sesuaikan bagian `DB_*` di `.env`.
3. Generate app key dan jalankan migration:

   ```
   php artisan key:generate
   php artisan migrate
   ```

4. Jalankan server:

   ```
   php artisan serve
   ```

   Aplikasi bisa dibuka di `http://localhost:8000`.

## Struktur penting

- `app/Http/Controllers/TaskController.php` - semua logic tugas: index, store, edit, update, delete
- `app/Models/Task.php` - model Task, field yang boleh diisi: `name`, `description`, `status`
- `routes/web.php` - route `/`, `POST /tasks`, `GET /tasks/{id}/edit`, `PUT /tasks/{id}`, `DELETE /tasks/{id}`
- `resources/views/tasks/index.blade.php` - halaman utama (form tambah + daftar tugas)
- `resources/views/tasks/edit.blade.php` - halaman edit tugas
- `database/migrations/2026_12_14_164319_create_tasks_table.php` - tabel tasks: `name`, `description`, `status` (enum pending/completed, default pending)
