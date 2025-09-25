# Dapur Cerdas: Sistem Rekomendasi Resep

![Cooking Animation](https://media.giphy.com/media/3o7TKR2bA4i7P212Fy/giphy.gif)

Selamat datang di **Dapur Cerdas**, aplikasi cerdas yang membantu Anda menemukan resep masakan yang sempurna berdasarkan bahan-bahan yang Anda miliki di dapur. Tidak perlu lagi bingung mau masak apa hari ini!

## 🌟 Fitur Utama

- **Rekomendasi Resep Personal:** Dapatkan rekomendasi resep yang paling sesuai dengan bahan-bahan yang Anda masukkan.
- **Saran Bahan Cerdas:** Aplikasi ini memberikan saran bahan tambahan yang sering digunakan bersama dengan bahan yang Anda miliki, membantu Anda melengkapi masakan.
- **Skor Kecocokan:** Lihat persentase kecocokan bahan Anda dengan resep yang direkomendasikan.
- **Detail Resep Lengkap:** Dapatkan informasi bahan yang kurang dan tautan langsung ke sumber resep untuk panduan memasak yang lengkap.
- **Filter Berdasarkan Persona:** Resep dikelompokkan ke dalam kategori persona seperti "Masakan Cepat dan Praktis" atau "Masakan Rumit Tradisional".

## 📊 Data

Proyek ini menggunakan dua file data utama:

1.  `master_resep.csv`: Sebuah dataset yang berisi kumpulan resep masakan dari berbagai sumber, lengkap dengan bahan-bahan, waktu memasak, tingkat kesulitan, dan kategori persona.
2.  `aturan_asosiasi_dict.json`: File ini berisi aturan asosiasi yang telah di-mining dari data resep. Aturan ini digunakan untuk memberikan "Saran Bahan Cerdas". Contohnya, jika Anda memiliki "jahe" dan "serai", sistem mungkin akan menyarankan "kunyit".

## 🚀 Cara Menjalankan Aplikasi

Ikuti langkah-langkah di bawah ini untuk menjalankan aplikasi di komputer Anda.

### 1. **Prasyarat**

- Pastikan Anda memiliki **Python 3.8** atau versi yang lebih baru terpasang di sistem Anda.

### 2. **Setup Lingkungan**

Buat dan aktifkan lingkungan virtual untuk menjaga dependensi proyek tetap terisolasi.

```bash
# Buat lingkungan virtual
python -m venv venv

# Aktifkan di Windows
venv\Scripts\activate

# Aktifkan di macOS/Linux
source venv/bin/activate
```

### 3. **Instalasi Dependensi**

Install semua library yang dibutuhkan menggunakan file `requirements.txt`.

```bash
pip install -r requirements.txt
```

### 4. **Menjalankan Aplikasi**

Setelah instalasi selesai, jalankan aplikasi Streamlit dengan perintah berikut:

```bash
streamlit run app.py
```

Aplikasi akan terbuka secara otomatis di browser Anda.

## 📝 Cara Menggunakan

1.  Buka aplikasi di browser Anda.
2.  Di kotak teks yang tersedia, masukkan bahan-bahan yang Anda miliki. Pisahkan setiap bahan dengan **koma** atau **baris baru**.
    > **Contoh Input:**
    > `bawang putih, bawang merah, garam, kecap manis, nasi, merica, telur`
3.  Klik tombol **"Cari Resep!"**.
4.  Hasil rekomendasi akan muncul di bawah, diurutkan berdasarkan skor kecocokan tertinggi.
5.  Klik pada setiap resep untuk melihat detail bahan yang kurang dan saran pelengkap.

Selamat mencoba dan selamat memasak! 🍳