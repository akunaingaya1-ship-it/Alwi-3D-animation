AI ANIMATION — Starter Project
================================

Isi:
- index.html: tampilan aplikasi AI Animation
- manifest.webmanifest + service-worker.js: dasar PWA agar bisa dipasang dari browser
- server.js: backend contoh yang aman untuk menerima permintaan animasi

PENTING:
Starter ini belum menghasilkan video AI sungguhan. Untuk itu perlu menghubungkan backend ke penyedia layanan generasi video/gambar dan mengisi API key di server (jangan pernah menaruh API key di index.html).

Cara mencoba tampilan:
1. Buka index.html di browser, atau jalankan server lokal.
2. Untuk menjalankan backend: pasang Node.js, lalu `npm install express multer`.
3. Jalankan `node server.js`.
4. Buka http://localhost:3000

Untuk APK Android:
Proyek ini adalah dasar aplikasi web/PWA. Agar menjadi APK, bungkus dengan Android Studio (misalnya WebView/Trusted Web Activity) atau gunakan layanan build Android. Build APK belum dibuat di paket ini.

Target desain: mobile-first, cocok sebagai prototipe di HP Android.
