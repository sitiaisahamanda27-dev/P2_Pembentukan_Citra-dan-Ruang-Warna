# Praktikum 2: Pembentukan Citra Digital, Ruang Warna, dan Perencanaan Akuisisi

| Keterangan | Isi |
|---|---|
| Mata kuliah | Computer Vision |
| Studi kasus | SIMUTEH (deteksi bercak daun) |
| Nama | Siti Aisah Riski Amanda |
| NIM | 2330521007 |
| SEED | 1007 (4 digit terakhir NIM) |

## Deskripsi

Praktikum ini mempelajari terbentuknya citra digital: proyeksi kamera, sampling, aliasing, kuantisasi, aras keabuan, kanal warna, dan ruang warna HSV. Hasilnya dipakai untuk membandingkan kondisi pemotretan foto daun.

## Berkas

- `P02_Citra_RuangWarna_2330521007.ipynb`: notebook utama
- `Kode_P02_2330521007.zip`: arsip folder kerja, dibuat oleh sel terakhir
- Laporan praktikum
- `README.md`: dokumen ini

## Kebutuhan

- Python 3 di Google Colab atau Jupyter (dijalankan di Colab dengan OpenCV 5.1.0)
- `opencv-python`, `numpy`, `matplotlib`, `scikit-image`, `pandas`, `pillow`

```bash
pip install opencv-python numpy matplotlib scikit-image pandas pillow
```

## Cara Menjalankan

1. Buka notebook di Google Colab atau Jupyter.
2. Periksa variabel `NAMA` pada sel identitas.
3. Pilih **Runtime > Restart session and run all** (di Jupyter: **Restart Kernel and Run All Cells**).
4. Ambil berkas ZIP yang dibuat oleh sel terakhir.

## Daftar Tugas

| Tugas | Topik | Temuan utama |
|---|---|---|
| A1 | Proyeksi pinhole | Jarak 30 ke 33 cm: panjang objek turun 9,1%, luas 17,4%. Ciri 1 mm masih 10 piksel hingga jarak 30 cm. |
| A2 | Sampling dan resolusi | Pada faktor 1/16 sendok sudah sulit dikenali. |
| A3 | Aliasing | Mengambil setiap 4 piksel memunculkan pola palsu; `INTER_AREA` menguranginya. |
| A4 | Kuantisasi | Kontur palsu mulai tampak pada 4 bit dan sangat jelas pada 2 bit. |
| A5 | Aras keabuan | Merah dan hijau tua sama-sama menjadi abu-abu 76. |
| A6 | Pemisahan kanal | Cangkir dan meja paling kontras pada kanal B. |
| A7 | HSV pada cahaya tidak merata | Recall ambang RGB 0,5 dan HSV 1,0. Warna merah memerlukan dua rentang hue. |
| B1 | Kondisi akuisisi dan metadata | Variasi kecerahan antarfoto: terkendali 2,1, alami 5,4. Tidak ada foto yang menyimpan GPS. |

## Data

- Data contoh berasal dari `skimage.data.coffee()` dan adegan sintetis buatan kode.
- Secara bawaan, foto proyek adalah **foto sintetis** dari SEED (3 terkendali dan 3 alami), bukan foto daun asli.

### Memakai foto sendiri

1. Hapus foto sintetis di `kerja_p02/data/raw` bila sudah pernah dibuat.
2. Beri nama foto dengan awalan `terkendali_` atau `alami_`, misalnya `alami_001.jpg`. Sediakan minimal 2 foto per kondisi, karena B1 membandingkan keduanya.
3. Ubah `UNGGAH_FOTO_SENDIRI = True` (Colab), atau salin foto ke `kerja_p02/data/raw`.
4. Periksa ulang kalimat analisis B1, karena sebagian kesimpulannya ditulis tetap di kode.
5. Pastikan ada izin pemilik lahan dan tidak ada wajah. Gunakan salinan di `data/bersih` untuk dibagikan.

## Struktur Keluaran

```
kerja_p02/
├── data/
│   ├── raw/                  # foto masukan
│   ├── acuan/                # mask bercak (hanya untuk foto sintetis)
│   └── bersih/               # foto yang disimpan ulang tanpa EXIF
└── perbandingan_kondisi.csv
```

## Keterbatasan

Foto proyek masih sintetis. Protokol akuisisi dan perhitungan resolusi belum diuji di lapangan.
