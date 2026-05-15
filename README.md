# Smart Waste Management Monitoring (SWMM) - Sistem Monitoring Tempat Sampah Pintar Berbasis IoT

Repositori ini dibuat untuk memenuhi tugas Projek Akhir Praktikum Internet of Things (IoT), Program Studi Informatika, Universitas Mulawarman (2026).

---

## Anggota Kelompok

| Nama | NIM |
| :-- | :-- |
| Christian Farrel A. P. | 2309106032 |
| Zulfikar Heriansyah | 2309106033 |
| Muhammad Rafly Pratama O. | 2309106043 |

---

## Judul Projek Akhir

**Smart Waste Management Monitoring (SWMM) Berbasis ESP32, MQTT, Thinger.io, Telegram Bot, dan Kodular**

---

## Deskripsi Projek

Projek ini merupakan sistem Internet of Things (IoT) berupa tempat sampah pintar (*Smart Waste Management Monitoring*) yang mampu melakukan monitoring kondisi tempat sampah secara *real-time* serta pengendalian penutup otomatis berbasis ESP32.

Sistem memanfaatkan beberapa sensor seperti sensor ultrasonik, sensor suhu dan kelembapan DHT11, serta sensor gas MQ-2 untuk memantau kondisi lingkungan tempat sampah. Data sensor kemudian dikirimkan melalui protokol MQTT menuju platform Thinger.io dan aplikasi Kodular sehingga dapat dipantau dari jarak jauh.

Selain monitoring, sistem juga mendukung kontrol otomatis maupun manual terhadap penutup tempat sampah menggunakan motor servo. Penutup akan terbuka otomatis ketika terdapat objek atau tangan terdeteksi oleh sensor ultrasonik eksternal.

Fitur utama pada sistem ini meliputi:

1. **Monitoring Real-Time**
   - Monitoring suhu lingkungan.
   - Monitoring kelembapan.
   - Monitoring kadar gas/bau.
   - Monitoring kapasitas isi tempat sampah.

2. **Kontrol Penutup Otomatis**
   - Penutup terbuka otomatis ketika ada objek terdeteksi.
   - Penutup tertutup otomatis setelah beberapa detik.

3. **Integrasi MQTT dan Thinger.io**
   - Data sensor dikirim secara *real-time* menggunakan MQTT.
   - Dashboard monitoring menggunakan Thinger.io.

4. **Integrasi Telegram Bot**
   - Mengirim notifikasi otomatis ketika kondisi berbahaya terdeteksi.
   - Mendukung perintah:
     - `/open`
     - `/close`
     - `/status`
     - `/help`

5. **Monitoring Melalui Kodular**
   - Menampilkan data sensor secara *real-time*.
   - Menampilkan status penutup tempat sampah.
   - Kontrol buka/tutup tempat sampah dari aplikasi.

---

## Pembagian Tugas

| Nama | Deskripsi Tugas |
| :-- | :-- |
| Christian Farrel A. P. | Merancang skematik rangkaian, membangun perangkat IoT, serta pengujian perangkat |
| Zulfikar Heriansyah | Dokumentasi projek, perekaman dan editing video demonstrasi, membantu pengujian sistem |
| Muhammad Rafly Pratama O. | Pemrograman ESP32, integrasi MQTT, Thinger.io, Telegram Bot, serta pembuatan aplikasi Kodular |

---

## Komponen yang Digunakan

Berikut adalah komponen perangkat keras (*hardware*) yang digunakan:

* 1x ESP32 Dev Board
* 2x Sensor Ultrasonik HC-SR04
* 1x Sensor DHT11
* 1x Sensor Gas MQ-2
* 1x Motor Servo
* 1x Breadboard / Project Board
* Kabel Jumper Male-to-Male, Female-to-Female, dan Male-to-Female
* Tempat Sampah Miniatur

### Platform dan Software

* Arduino IDE
* MQTT
* Thinger.io
* Kodular
* Telegram Bot

---

## Cara Kerja Sistem

### 1. Monitoring Kapasitas Sampah
Sensor ultrasonik internal digunakan untuk membaca jarak permukaan sampah terhadap tutup tempat sampah. Nilai tersebut dikonversi menjadi persentase kapasitas isi.

### 2. Monitoring Lingkungan
Sensor DHT11 membaca suhu dan kelembapan lingkungan, sedangkan sensor MQ-2 mendeteksi kadar gas atau bau dari sampah.

### 3. Sistem Penutup Otomatis
Sensor ultrasonik eksternal mendeteksi keberadaan tangan atau objek di depan tempat sampah. Ketika objek terdeteksi, servo membuka penutup secara otomatis selama beberapa detik.

### 4. Notifikasi Telegram
Apabila:
- Suhu terlalu tinggi,
- Kelembapan terlalu tinggi,
- Gas melebihi ambang batas,
- Kapasitas hampir penuh,

maka sistem akan mengirimkan peringatan otomatis melalui Telegram Bot.

### 5. Monitoring Dashboard
Seluruh data sensor dikirim menuju dashboard Thinger.io dan aplikasi Kodular menggunakan MQTT sehingga dapat dipantau secara *real-time*.

---

## Board Schematic

![Board Schematic](link-gambar-board-schematic)

> *Board schematic dirancang menggunakan Wokwi / Fritzing.*

---

## File Kodular

File `.aia` Kodular disertakan pada repositori untuk kebutuhan pengujian dan pengembangan aplikasi monitoring.

---

## Video Demonstrasi

Berikut adalah video demonstrasi sistem yang menampilkan proses monitoring, notifikasi Telegram, dan kontrol otomatis tempat sampah pintar.

**Tonton Video Demo di YouTube:**  
[**Klik di sini untuk menonton**](link-video-youtube)

---

## Teknologi yang Digunakan

- ESP32
- MQTT Protocol
- Thinger.io
- Telegram Bot API
- Kodular
- Arduino IDE
- IoT Monitoring System

---

## Kesimpulan

Projek Smart Waste Management Monitoring (SWMM) berhasil mengimplementasikan konsep Internet of Things (IoT) untuk monitoring dan kontrol tempat sampah pintar secara *real-time*. Sistem mampu melakukan monitoring lingkungan, mendeteksi kapasitas sampah, mengontrol penutup otomatis, serta mengirimkan notifikasi jarak jauh melalui Telegram Bot dan MQTT.
