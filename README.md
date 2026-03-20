# 🍳 Dapur Cerdas

> **Temukan resep masakan dari bahan-bahan yang kamu punya di dapur.**

Dapur Cerdas adalah sistem rekomendasi resep berbasis AI yang menyarankan resep berdasarkan bahan-bahan yang sudah tersedia di dapur — tidak perlu bingung lagi mau masak apa hari ini.

---

## 📸 Demo

**Input bahan-bahan yang kamu punya:**

![Input Screen](demo-input-dapur-cerdas.png)

**Dapatkan rekomendasi resep dengan skor kecocokan:**

![Results Screen](demo-result-dapur-cerdas.png)

---

## ✨ Fitur

- 🥦 **Input bahan fleksibel** — Masukkan bahan yang kamu punya, pisahkan dengan koma atau baris baru
- 🤖 **Rekomendasi berbasis AI** — Sistem mencocokkan bahan dengan database resep menggunakan machine learning
- 📊 **Skor kecocokan** — Setiap resep ditampilkan dengan persentase kecocokan bahan
- 📋 **Detail kebutuhan bahan** — Lihat bahan lengkap yang dibutuhkan per resep
- 🍽️ **Beragam kategori** — Mulai dari masakan cepat & praktis hingga masakan rumit tradisional

---

## 🛠️ Tech Stack

| Layer | Teknologi |
|---|---|
| Language | Python 3.10+ |
| ML / Recommendation | scikit-learn / Association Rules |
| Data | `master_resep.csv`, `aturan_asosiasi_dict.json` |
| UI | Streamlit |

---

## 🚀 Cara Menjalankan

### Prerequisites

```bash
python >= 3.10
pip
```

### Instalasi

```bash
# Clone repository
git clone https://github.com/your-username/dapur-cerdas.git
cd dapur-cerdas

# Install dependencies
pip install -r requirements.txt
```

### Jalankan Aplikasi

```bash
streamlit run app.py
```

> ⚠️ Pastikan file `master_resep.csv` dan `aturan_asosiasi_dict.json` ada di folder yang sama dengan aplikasi.

---

## 📁 Struktur Project

```
dapur-cerdas/
├── app.py                      # Entry point (Streamlit)
├── master_resep.csv            # Database resep
├── aturan_asosiasi_dict.json   # Model aturan asosiasi
├── requirements.txt
└── README.md
```

---

## 📌 Cara Kerja

1. Pengguna memasukkan daftar bahan yang tersedia
2. Sistem membandingkan bahan dengan database resep
3. Resep diranking berdasarkan **skor kecocokan (%)**
4. Rekomendasi teratas ditampilkan 
