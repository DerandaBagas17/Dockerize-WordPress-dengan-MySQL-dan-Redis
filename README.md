# Laporan Praktikum: Dockerize WordPress, MySQL, dan Redis

Proyek ini mendemonstrasikan penggunaan Docker Compose untuk menjalankan stack WordPress dengan database MySQL dan caching menggunakan Redis.

## 1. Langkah-langkah Menjalankan Stack
1. Pastikan Docker Desktop sudah berjalan.
2. Buka terminal di folder proyek.
3. Jalankan perintah: `docker-compose up -d`.
![run stack](screenshoot/docker%20compose.png)


### Bukti Containers Running
![Status Container](screenshoot/docker-ps.png)

---

## 2. Instalasi WordPress
Setelah container berjalan, akses `http://localhost:8000` untuk melakukan instalasi.
###
![Installation Page](screenshoot/instalation%20wp%201.png)

## 3. Halaman Dashboard
![Dashboard WordPress](screenshoot/Dashboard%20wp.png)

---

## 4. Konfigurasi Redis Object Cache
Untuk mengaktifkan Redis, dilakukan konfigurasi pada `wp-config.php` dan aktivasi melalui plugin.

### Verifikasi Redis CLI (Ping Test)
![Redis Ping Test](screenshoot/CLI%20Redis%20Ping%20Test.png)

### Status Redis Terhubung
![Redis Connected](screenshoot/redis%20connected.png) 
*(Ganti dengan screenshot status Connected hijau jika ada)*

---

## 4. Jawaban Pertanyaan Evaluasi

### Kenapa perlu volume untuk MySQL?
Volume diperlukan untuk **Data Persistency**. Tanpa volume, semua postingan dan database akan hilang saat container dihapus. Dengan volume, data disimpan di folder lokal `./mysql_data`.

### Apa fungsi `depends_on`?
Fungsi ini mengatur **urutan startup**. WordPress memerlukan MySQL dan Redis untuk berfungsi, sehingga `depends_on` memastikan MySQL dan Redis menyala lebih dulu sebelum WordPress.

### Bagaimana cara WordPress container connect ke MySQL?
WordPress terhubung melalui **Network Bridge Docker** menggunakan nama layanan (`mysql`) sebagai hostname, bukan alamat IP manual.

### Apa keuntungan pakai Redis untuk WordPress?
1. **Peningkatan Kecepatan**: Mengurangi waktu muat halaman karena data diambil dari RAM (Object Cache).
2. **Mengurangi Beban Database**: MySQL tidak perlu memproses query yang sama secara berulang.

---