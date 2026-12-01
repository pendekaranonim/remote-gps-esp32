REMOTE GPS ESP32 - WEB APP AWAL

Isi:
- index.html: dashboard Web App responsif untuk Safari/iPhone dan desktop.
- Mendukung mode demo (koordinat simulasi).
- Mendukung MQTT melalui WebSocket Secure (WSS).
- Menampilkan marker peta dan data GPS dari JSON MQTT.

CARA MEMBUKA:
1. Ekstrak ZIP.
2. Buka index.html di browser untuk melihat dashboard dan mode demo.
3. Untuk akses dari iPhone melalui internet, unggah index.html ke hosting HTTPS statis.
   Contoh layanan yang memiliki paket gratis: GitHub Pages atau Cloudflare Pages.
4. Untuk MQTT, isi hostname, port WSS, path, username, password, serta topik dari broker MQTT Anda.

FORMAT JSON TOPIK gps/device01/location:
{
  "latitude": -8.123456,
  "longitude": 113.123456,
  "speed": 0,
  "satellites": 9,
  "gps_fix": true
}

TOPIK perintah: gps/device01/control
Payload START/STOP:
{"command":"START","source":"iphone-web","timestamp":"..."}

CATATAN PENTING:
- Halaman ini belum terhubung ke ESP32 karena firmware dan broker belum dikonfigurasi.
- Tombol START/STOP mengirim perintah MQTT jika koneksi tersedia; firmware ESP32 nantinya harus membaca topik control dan menerapkan perintah.
- Mode demo hanya menampilkan koordinat contoh, bukan lokasi perangkat.
- MQTT broker harus mendukung WebSocket Secure (WSS). Port 8884 adalah contoh yang umum dipakai beberapa layanan, bukan jaminan untuk semua broker.
- Gunakan broker privat dengan TLS dan autentikasi. Jangan gunakan broker publik untuk koordinat lokasi pribadi.
- Peta dan library dimuat dari CDN, sehingga perlu internet.
