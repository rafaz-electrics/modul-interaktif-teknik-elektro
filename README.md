<div align="center">

# ⚡ Modul Interaktif Teknik Elektro

**Belajar matematika, fisika, dan rangkaian lewat notebook yang bisa kamu otak-atik sendiri.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![Google Colab](https://img.shields.io/badge/Google%20Colab-ready-F9AB00?logo=googlecolab&logoColor=white)
![Notebooks](https://img.shields.io/badge/modul-7-blue)
![Bahasa](https://img.shields.io/badge/bahasa-Indonesia-red)

</div>

---

## 📖 Tentang

Kumpulan **7 modul praktikum interaktif** (Jupyter/Google Colab) yang disusun seperti *jobsheet*: ada tujuan pembelajaran, teori ringkas, **simulasi yang bisa digeser pakai slider**, pertanyaan analisis, dan latihan dengan pemeriksa jawaban otomatis.

Dirancang mengikuti topik-topik umum ujian masuk pascasarjana teknik elektro. Tidak berafiliasi dengan institusi mana pun.

> ⚠️ **Penting:** modul ini adalah **media pendukung**, bukan pengganti buku teks, kelas, atau latihan mandiri. Modul ini **tidak menjamin** siapa pun otomatis mampu menyelesaikan soal. Kemampuan menyelesaikan soal tetap ditentukan oleh pemahaman dan latihan pribadi masing-masing. Gunakan juga sumber belajar lain (daftar rujukan ada di akhir tiap notebook).

---

## 🗂️ Daftar Modul

| No | Modul | Isi utama | Buka |
|:--:|---|---|:--:|
| 01 | **Matematika 1** | Kalkulus, persamaan diferensial biasa, aljabar linear | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/USERNAME/modul-interaktif-teknik-elektro/blob/main/notebooks/01-matematika-1-kalkulus-pde-aljabar-linear.ipynb) |
| 02 | **Matematika 3** | Fungsi kompleks, deret dan transformasi Fourier, transformasi Laplace | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/USERNAME/modul-interaktif-teknik-elektro/blob/main/notebooks/02-matematika-3-fungsi-kompleks-fourier-laplace.ipynb) |
| 03 | **Elektromagnetika 1** | Medan listrik statis, medan magnet statis, induksi elektromagnetik | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/USERNAME/modul-interaktif-teknik-elektro/blob/main/notebooks/03-elektromagnetika-1-statis-dan-induksi.ipynb) |
| 04 | **Elektromagnetika 2** | Gerak partikel bermuatan, persamaan Maxwell, gelombang EM (termasuk simulasi FDTD 1D) | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/USERNAME/modul-interaktif-teknik-elektro/blob/main/notebooks/04-elektromagnetika-2-partikel-maxwell-gelombang.ipynb) |
| 05 | **Rangkaian Listrik** | Rangkaian AC (fasor, daya, resonansi, trafo, tiga fasa) dan fenomena transien | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/USERNAME/modul-interaktif-teknik-elektro/blob/main/notebooks/05-rangkaian-listrik-ac-dan-transien.ipynb) |
| 06 | **Sifat Fisik Material** | Dasar mekanika kuantum dan dasar fisika zat padat | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/USERNAME/modul-interaktif-teknik-elektro/blob/main/notebooks/06-sifat-fisik-material-kuantum-zat-padat.ipynb) |
| 07 | **Semikonduktor dan Device** | Pembawa muatan, sambungan pn dan dioda, BJT, MOSFET, optoelektronik | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/USERNAME/modul-interaktif-teknik-elektro/blob/main/notebooks/07-semikonduktor-dan-device.ipynb) |

### 🧭 Urutan belajar yang disarankan

```mermaid
flowchart LR
    M1["01 Matematika 1"] --> M3["02 Matematika 3"]
    M1 --> E1["03 Elektromagnetika 1"]
    E1 --> E2["04 Elektromagnetika 2"]
    M3 --> RL["05 Rangkaian Listrik"]
    M1 --> F["06 Sifat Fisik Material"]
    E1 --> S["07 Semikonduktor & Device"]
    F --> S
    RL --> S
```

Penomoran mengikuti urutan itu. Modul 07 paling akhir karena memakai konsep dari modul 03, 05, dan 06.

---

## ✨ Apa yang ada di tiap modul?

- 🎯 **Tujuan pembelajaran** dan teori ringkas di tiap subbab
- 🎛️ **Praktikum interaktif**: geser slider, ganti dropdown, lihat hasilnya langsung
- 🧠 **Pertanyaan analisis** dengan sel jawaban untuk menulis pemahamanmu sendiri
- ✅ **Latihan mandiri** dengan pemeriksa jawaban otomatis (`cek()` dan `cek_angka()`)
- 🔬 **Verifikasi numerik**: banyak simulasi dibandingkan dengan solusi analitik atau solver numerik
- 🈂️ **Glosarium Indonesia – Inggris – Jepang** untuk istilah kunci
- ☑️ **Checklist kemampuan diri** di akhir tiap bagian

---

## 🚀 Cara Memakai

### Opsi 1: Google Colab (paling mudah)
1. Klik badge **Colab** pada modul yang kamu mau.
2. Pilih **File → Save a copy in Drive** supaya jawabanmu tersimpan di Drive-mu sendiri.
3. Jalankan sel dari atas ke bawah dengan **Shift + Enter**. Mulai dari sel **Persiapan**.

### Opsi 2: Jalankan di komputer sendiri
```bash
git clone https://github.com/USERNAME/modul-interaktif-teknik-elektro.git
cd modul-interaktif-teknik-elektro
pip install -r requirements.txt
jupyter lab
```

---

## ⚠️ Keterbatasan yang perlu kamu tahu

- **Model disederhanakan.** Komponen ideal, medium seragam, mobilitas konstan, dan seterusnya. Asumsi ditulis di tiap bagian. Perangkat nyata menyimpang dari model ini.
- **Parameter material** (massa efektif, celah pita, konduktivitas, dan sebagainya) adalah **angka pendekatan** dari tabel buku teks. Nilainya berbeda antar-buku, jadi cocokkan dengan bukumu sebelum memakainya untuk apa pun yang serius.
- **Pembuktian teorema tidak diturunkan lengkap.** Modul menekankan intuisi, verifikasi numerik, dan keterampilan menghitung. Untuk bukti rinci, pakai buku teks.
- **Kunci jawaban latihan dihitung otomatis.** Tetap pahami langkahnya, jangan hanya mencocokkan angka.
- Semua notebook sudah diuji menjalankan seluruh sel tanpa galat di lingkungan Python standar. Kalau kamu menemukan masalah di Colab, tolong laporkan lewat Issues.

---

## 🤝 Menemukan Kesalahan atau Ingin Menambah?

Modul ini disusun oleh pelajar dan masih bisa keliru. **Koreksi sangat dihargai**:

- 🐛 Salah rumus, soal ambigu, atau simulasi aneh → buka **[Issues](../../issues)**
- 💡 Usul materi atau perbaikan → buat **Pull Request**

Sebutkan nama modul, nomor subbab (misalnya `B3`), dan apa yang menurutmu keliru.

---

## 📄 Lisensi

Dirilis di bawah lisensi **MIT**. Lihat berkas [LICENSE](LICENSE). Kamu bebas memakai, menyalin, dan memodifikasi dengan tetap menyertakan pemberitahuan hak cipta.

## ✍️ Penyusun

**[Nama Penyusun]**

Kalau modul ini membantumu, beri ⭐ pada repositori ini supaya lebih mudah ditemukan orang lain.
