# 📌 Temukan Informasi Berdasarkan Nomor Telepon 😮

<p align="center">⚠️ Hanya untuk Tujuan Edukasi</p>

---

# 📞 AskaraTrack - Alat Intelijen Nomor Telepon

AskaraTrack adalah alat berbasis OSINT yang sederhana namun memiliki kemampuan cukup kuat, dibuat menggunakan Python untuk mengumpulkan informasi dasar dari nomor telepon di seluruh dunia. Cocok digunakan untuk keperluan edukasi dan penelitian keamanan siber.

> 🔧 Dibuat oleh: **Dyan Hendryana**

---

## ⚙️ Fitur

- 📍 Mengetahui lokasi nomor telepon (tingkat provinsi/wilayah)
- 📡 Mendeteksi nama operator seluler (Airtel, Jio, AT&T, Vodafone, dan lainnya)
- 📞 Mengidentifikasi jenis nomor telepon (Seluler, Telepon Rumah, VoIP)
- 🕰️ Mengetahui zona waktu nomor telepon
- 🌐 Menampilkan format nomor nasional dan internasional
- ✅ Memeriksa validitas nomor telepon
- 🔠 Analisis kode awalan (prefix) dan kode area
- 🏙️ Menampilkan kota/provinsi/wilayah (perkiraan berdasarkan pemetaan prefix)
- 🚫 Bagian fitur yang masih berupa placeholder:
  - Laporan spam
  - Skor risiko
  - Informasi kebocoran data

---

## 🌍 Dukungan Internasional / Seluruh Negara

PhoneXtract mendukung nomor telepon dari **seluruh negara di dunia** menggunakan library `phonenumbers`.

**Wilayah yang didukung antara lain:**

| Wilayah | Contoh Negara |
|---|---|
| 🇮🇳 Asia Selatan | India, Pakistan, Bangladesh, Nepal, Sri Lanka |
| 🇺🇸 Amerika Utara | Amerika Serikat, Kanada, Meksiko |
| 🇬🇧 Eropa | Inggris, Jerman, Prancis, Italia, Spanyol, Rusia |
| 🇦🇪 Timur Tengah | UEA, Arab Saudi, Qatar, Kuwait |
| 🇨🇳 Asia Timur | Tiongkok, Jepang, Korea Selatan |
| 🇧🇷 Amerika Selatan | Brasil, Argentina, Kolombia |
| 🇿🇦 Afrika | Afrika Selatan, Nigeria, Kenya, Mesir |
| 🇦🇺 Oseania | Australia, Selandia Baru |

> ✅ **Selalu gunakan format internasional lengkap dengan kode negara.**

Contoh:
- `+14155552671` (Amerika Serikat)
- `+447911123456` (Inggris)
- `+919876543210` (India)

---

## ⚠️ Penjelasan Mengenai Akurasi — Harap Dibaca

> **Informasi yang ditampilkan oleh PhoneXtract TIDAK selalu 100% akurat.**

Berikut beberapa alasan mengapa hasil pemeriksaan terkadang berbeda:

- 📡 **Data operator:** Informasi operator mungkin sudah kedaluwarsa. Nomor telepon dapat berpindah dari satu operator ke operator lain (MNP - Mobile Number Portability). Oleh karena itu, operator yang ditampilkan mungkin merupakan operator asal, bukan operator yang sedang digunakan.
- 📍 **Data lokasi:** Berdasarkan kode awalan atau seri nomor telepon, bukan lokasi GPS pengguna secara real-time. Seseorang yang tinggal di Mumbai bisa saja menggunakan nomor dengan kode wilayah Delhi.
- 🌍 **Akurasi internasional:** Tingkat akurasi lokasi dan deteksi operator paling baik untuk nomor India. Untuk beberapa negara lain, informasinya mungkin terbatas.
- 🔢 **Pemetaan prefix:** Menggunakan basis data statis yang tidak diperbarui secara real-time.
- ✅ **Pemeriksaan validitas:** Hanya memastikan bahwa format nomor telepon sudah benar, tetapi TIDAK memastikan nomor tersebut masih aktif atau sedang digunakan.

> ⚡ Alat ini ditujukan hanya untuk keperluan edukasi dan penelitian. Selalu verifikasi informasi penting melalui sumber atau saluran resmi.

---

## 📲 Instalasi — Termux (Android)

### Langkah demi Langkah

```bash
pkg update && pkg upgrade -y
```

```bash
pkg install git -y
```

```bash
git clone https://github.com/thakur2309/phonextract.git
```

```bash
cd phonextract
```

```bash
pip install -r requirements.txt
```

```bash
python3 phonextract.py
```

### ⚡ Instalasi Satu Baris (Termux)

```bash
pkg update && pkg upgrade && pkg install git && git clone https://github.com/thakur2309/phonextract.git && cd phonextract && pip install -r requirements.txt && python3 phonextract.py
```

---

## 🐉 Instalasi — Kali Linux (Menggunakan venv)

> Pada Kali Linux, instalasi menggunakan `pip` secara langsung ke sistem biasanya dibatasi. Disarankan menggunakan **Python Virtual Environment (venv)** untuk menghindari kesalahan.

### Langkah 1 — Perbarui sistem

```bash
sudo apt update && sudo apt upgrade -y
```

### Langkah 2 — Instal paket yang diperlukan

```bash
sudo apt install python3-venv python3-pip git -y
```

### Langkah 3 — Clone repository

```bash
git clone https://github.com/thakur2309/phonextract.git
```

### Langkah 4 — Masuk ke folder proyek

```bash
cd phonextract
```

### Langkah 5 — Buat virtual environment

```bash
python3 -m venv venv
```

### Langkah 6 — Aktifkan virtual environment

```bash
source venv/bin/activate
```

> ✅ Jika berhasil, akan muncul tulisan `(venv)` di awal terminal. Ini menandakan virtual environment sudah aktif.

### Langkah 7 — Instal dependensi

```bash
pip install -r requirements.txt
```

### Langkah 8 — Jalankan program

```bash
python3 phonextract.py
```

### ⚡ Instalasi Satu Baris (Kali Linux)

```bash
sudo apt update && sudo apt install python3-venv python3-pip git -y && git clone https://github.com/thakur2309/phonextract.git && cd phonextract && python3 -m venv venv && source venv/bin/activate && pip install -r requirements.txt && python3 phonextract.py
```

### 🔁 Menjalankan Kembali di Lain Waktu — Kali Linux

Setiap kali ingin menggunakan program ini kembali:

```bash
cd phonextract
source venv/bin/activate
python3 phonextract.py
```

### ❌ Menonaktifkan Virtual Environment

```bash
deactivate
```

---

## 🖥️ Instalasi — Ubuntu / Debian / Parrot OS

```bash
sudo apt update && sudo apt install python3-venv python3-pip git -y
git clone https://github.com/thakur2309/phonextract.git
cd phonextract
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python3 phonextract.py
```

---

## 🪟 Instalasi — Windows

### Persyaratan

- Python 3.x — Unduh melalui [python.org](https://www.python.org/downloads/)
- Git — Unduh melalui [git-scm.com](https://git-scm.com/)

### Lang
