# CoinCash

**CoinCash** adalah sistem manajemen tabungan pintar berbasis *Internet of Things* (IoT) yang mengintegrasikan perangkat keras lokal dengan *web dashboard* pemantau secara *real-time*. Proyek ini dirancang menggunakan arsitektur *multi-layer* untuk mengotomatisasi pencatatan finansial sekaligus memberikan proteksi keamanan fisik tingkat tinggi.

### 🧠 Cara Kerja & Arsitektur Sistem
Sistem berjalan secara terintegrasi melalui alur berikut:
1. **Device Layer (ESP32 & Sensors)**: Perangkat fisik menggunakan *microcontroller* ESP32 yang mengoordinasikan sensor warna TCS34725 untuk mendeteksi nominal uang kertas secara otomatis, serta menampilkan status saldo pada layar LCD 16x2.
2. **Network Layer (Secure Transmission)**: Data transaksi dikirimkan secara instan ke server via jaringan Wi-Fi menggunakan protokol HTTP POST yang diamankan dengan *Bearer Token Authentication*.
3. **Server & Client Layer (Laravel Dashboard)**: Server berbasis Framework Laravel dan database MySQL menerima data untuk divisualisasikan ke *web dashboard* pengguna (menampilkan grafik saldo, akumulasi transaksi, dan target tabungan) dengan rata-rata latensi hanya **1.54 detik**.
4. **Security & Lockout Mechanism**: Pintu fisik celengan diamankan oleh motor servo SG90 yang dikontrol via kartu RFID RC522. Jika sistem mendeteksi percobaan akses ilegal sebanyak 3 kali berturut-turut, alat akan membunyikan alarm *buzzer*, mengunci fisik selama 15 menit (*lockout*), dan langsung mengirimkan log anomali berstatus *critical* ke website.    
