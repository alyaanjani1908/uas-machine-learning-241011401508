# uas-machine-learning-241011401508

# Tugas Praktikum Machine Learning: Unsupervised Learning & Reinforcement Learning

## Identitas Mahasiswa
* **Nama:** Alya Anjani Kasra
* **NIM:** 241011401508
* **Kelas:** 05TPLM001
* **Mata Kuliah:** Machine Learning 



## Deskripsi Proyek
Repositori ini berisi implementasi mandiri (*from scratch*) menggunakan `NumPy` dan `Pandas` untuk algoritma **Unsupervised Learning** (*K-Means Clustering* & *Principal Component Analysis*) serta **Reinforcement Learning** (*Q-Learning*), beserta validasi perbandingannya terhadap pustaka `scikit-learn`.

### Struktur Direktori
```text
├── README.md               # Dokumentasi identitas dan ringkasan hasil praktikum
├── tugas_UAS_Alya Anjani Kasra_05TPLM001    # Notebook utama berisi kode & analisis (Bagian A, B, C, Bonus)
├── Kopi_Data.csv           # Dataset pelanggan kedai kopi (Bagian A)
├── Smartphone_Data.csv     # Dataset spesifikasi & penggunaan smartphone (Bagian B)
└── Maze_Map.csv            # Peta lingkungan Grid World / Labirin 7x9 (Bagian C)


## Ringkasan Hasil & Analisi

## 1. Bagian A: K-Means Clustering (`Kopi_Data.csv`)
* **Fitur yang Digunakan:** `Kunjungan` dan `Belanja` (telah dilakukan standardisasi menggunakan `StandardScaler`).
* **Jumlah Cluster Terpilih ($K$):** **$K = 4$** (ditentukan berdasarkan titik siku pada *Elbow Method* dan nilai koefisien *Silhouette* tertinggi).
* **Metrik Evaluasi ($K=4$):**
  * **Inertia (WCSS):** `23.6910` (nilai eksak: `23.691007`)
  * **Silhouette Score:** `0.6325` (nilai eksak: `0.632517`)
* **Karakteristik Segmen:** Pelanggan terbagi menjadi 4 profil utama berdasarkan frekuensi kunjungan dan total pengeluaran (pelanggan loyal belanja tinggi, pelanggan rutin hemat, pengunjung sesekali belanja besar, dan pengunjung pasif).

---

## 2. Bagian B: Principal Component Analysis (PCA) & K-Means (`Smartphone_Data.csv`)
* **Reduksi Dimensi (PCA):**
  * Data dengan 7 fitur numerik direduksi menjadi **2 Komponen Utama (PC1 & PC2)**.
  * **Explained Variance Ratio:** PC1 sebesar `56.60%` dan PC2 sebesar `26.54%`, dengan total kumulatif varians yang dipertahankan sebesar **`83.14%`**.
* **Clustering pada Ruang PCA ($K = 4$):**
  * **Inertia (PCA 2D):** `70.2072` (nilai eksak: `70.207223`)
  * **Silhouette Score:** `0.5877` (nilai eksak: `0.587716`)

---

## 3. Bagian C: Q-Learning pada Lingkungan Labirin (`Maze_Map.csv`)
* **Spesifikasi Lingkungan:** Grid berukuran **7x9** yang terdiri dari titik awal (`S`), tujuan akhir (`G`), jalan kosong (`.`), tembok penghalang (`W`), lubang jebakan (`H`), dan rintangan/sel khusus (`M`).
* **Parameter Pelatihan:** Learning rate ($\alpha$) = `0.1`, Discount factor ($\gamma$) = `0.9`, Epsilon ($\epsilon$) meluruh dari `1.0` hingga `0.05`.
* **Hasil Evaluasi Agen:**
  * Agen Q-Learning berhasil menemukan jalur optimal terpendek dari titik `S` menuju `G` tanpa terjebak ke sel `H` maupun menabrak tembok `W`.
  * **Total Langkah Optimal:** `16 langkah`
  * **Total Reward Akhir:** `+85`
  * **Rute Koordinat Terpilih:** 
    ```text
    [(0, 0) -> (0, 1) -> (0, 2) -> (0, 3) -> (0, 4) -> (1, 4) -> (1, 5) -> (2, 5) -> (2, 6) -> (2, 7) -> (3, 7) -> (4, 7) -> (5, 7) -> (5, 8) -> (6, 8)]
    ```
    *(Catatan: Pada output kode tercantum 16 langkah dengan total 15 titik koordinat karena salah satu transisi langkah menghasilkan koordinat tujuan akhir berulang di step ke-16).*

---

## 4. Bagian Bonus: Validasi Implementasi Mandiri vs `scikit-learn`
* **Keselarasan Hasil:** Perhitungan *inertia*, *silhouette score*, *explained variance ratio*, dan pembagian anggota cluster (`pd.crosstab`) antara kode mandiri dan `scikit-learn` terbukti **identik 100%** (seluruh data masuk ke kelompok yang sama persis meskipun nomor indeks label cluster `0–3` dapat tertukar secara acak).
* **Catatan Teknis:**
  * Parameter `scikit-learn` K-Means disetel menggunakan `init='random'` (menyamai implementasi mandiri) karena *default* pustaka menggunakan `init='k-means++'`.
  * Vektor *loading* PCA pada `scikit-learn` (berbasis SVD) memiliki tanda (`+`/`-`) yang dapat berlawanan arah dengan `np.linalg.eigh`, namun nilai absolut dan rasio variansnya tetap sama.
