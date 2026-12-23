# Ngaji Now — Starter Website

## Menjalankan di Windows
1. Install Node.js versi LTS dari https://nodejs.org (pilih LTS).
2. Ekstrak ZIP ini ke folder yang mudah ditemukan, misalnya Desktop\ngajinow-website.
3. Buka folder tersebut, klik kanan area kosong lalu pilih Open in Terminal.
4. Jalankan `npm install` dan tunggu selesai.
5. Jalankan `npm run dev`.
6. Buka alamat lokal yang muncul di terminal, biasanya http://localhost:5173.
7. Untuk dashboard, tambahkan `#admin` di belakang alamat, misalnya http://localhost:5173/#admin.

## Penting
- Dashboard saat ini adalah prototipe lokal. Data konten disimpan di localStorage browser/perangkat yang digunakan.
- Belum ada login admin, database online, checkout, payment gateway, pengiriman otomatis produk digital, atau perlindungan transaksi. Jangan gunakan untuk menerima pembayaran sungguhan dulu.
- Sebelum publikasi, kita perlu menyambungkan autentikasi, database, penyimpanan gambar/file, dan backend pembayaran yang aman.
- Produk, harga, dan foto di katalog merupakan contoh sementara.
