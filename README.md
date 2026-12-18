# Tugas UAS Machine Learning

Repositori ini berisi pengerjaan Tugas Ujian Akhir Semester (UAS) mata kuliah **Machine Learning** menggunakan implementasi algoritma dari awal (*from scratch*) dengan **NumPy**, **Pandas**, dan **Matplotlib** (serta perbandingan menggunakan **scikit-learn** pada bagian Bonus).

## Identitas Mahasiswa
- **Nama**  : Aisyah Zaskia Tobuku
- **NIM**   : 241011401629
- **Kelas** : 05TPLM004
- **`RANDOM_STATE`** : `29` *(2 digit terakhir NIM)*

---

## Struktur Repositori
```text
uas-machine-learning-241011401629/
├── README.md
├── tugas_UAS.ipynb
├── Kopi_Data.csv
├── Smartphone_Data.csv
└── Maze_Map.csv
```

---

## Ringkasan Hasil Pengerjaan

### Bagian A – K-Means Clustering (`Kopi_Data.csv`)
- **Sensitivitas Inisialisasi (`K=4`):** Dari 10 percobaan (`random_state` 29–38), dua percobaan terjebak di *local minimum* (`inertia` = `45.3295` dan `45.1980`), sedangkan 8 lainnya mencapai *global minimum* (`inertia` = `23.6910`). Fungsi `kmeans_best` memilih model dengan *inertia* terkecil.
- **Jumlah Cluster Terpilih:** **$K = 4$** (didukung *Elbow Method* dan *Silhouette Score* tertinggi sebesar **`0.6325`**).
- **Profil 4 Segmen Pelanggan:**
  - **Cluster 0 — Pelanggan Kasual / Jarang** (30 pelanggan): rata-rata kunjungan `4.47` kali/bulan, belanja `47.37` ribu Rp.
  - **Cluster 1 — Pelanggan Setia Seimbang** (31 pelanggan): rata-rata kunjungan `13.87` kali/bulan, belanja `75.81` ribu Rp.
  - **Cluster 2 — Pelanggan Harian Hemat** (35 pelanggan): rata-rata kunjungan `21.80` kali/bulan, belanja `27.91` ribu Rp.
  - **Cluster 3 — Pelanggan Big Spender** (24 pelanggan): rata-rata kunjungan `10.33` kali/bulan, belanja `121.79` ribu Rp.
- **Prediksi Pelanggan Baru:** P1 → Cluster 2, P2 → Cluster 0, P3 → Cluster 3, P4 → Cluster 1, P5 → Cluster 3 *(posisi paling meragukan karena jarak ke Cluster 3 = `0.8330` dan ke Cluster 1 = `1.0019`, selisih hanya `0.1689`)*.

### Bagian B – PCA + K-Means (`Smartphone_Data.csv`)
- **Explained Variance:**
  - `PC1` = **`44.52%`**, `PC2` = **`34.43%`** → Total informasi tersimpan dengan **2 komponen = `78.95%`**.
  - Dibutuhkan **3 komponen (`85.81%`)** untuk mencapai batas minimal 80%.
- **Interpretasi Komponen:**
  - `PC1`: Kelas harga & performa/kamera (`Harga`, `RAM`, `Storage`, `Kamera`).
  - `PC2`: Ukuran fisik & kapasitas daya (`Berat`, `Baterai`, `Layar`).
- **Jumlah Cluster Terpilih:** **$K = 4$** pada ruang PCA (`inertia` = `57.9853`, `silhouette score` = **`0.7091`**).
- **Perbandingan PCA (2 fitur) vs 7 Fitur Scaled:** Sebanyak **117 dari 120 smartphone (`97.50%`)** dikelompokkan sama, hanya **3 smartphone (`2.50%`)** yang berbeda.
- **Profil Segmen:** Cluster 0 (*Flagship / Kamera Pro*, 27 unit), Cluster 1 (*Gaming / Baterai Jumbo*, 30 unit), Cluster 2 (*Mid-Range*, 33 unit), dan Cluster 3 (*Entry-Level*, 30 unit).
- **Prediksi Smartphone Baru:** H1 → Entry-Level, H2 → Flagship / Kamera Pro, H3 → Gaming / Baterai Jumbo, H4 → Mid-Range.

### Bagian C – Q-Learning (`Maze_Map.csv`)
- **Performa Random Agent (1000 episode):** `49` goal (`4.9%`, rata-rata reward `-50.16`), `928` hole (`92.8%`), `23` time out (`2.3%`).
- **Training Q-Learning (500 episode, `mud_reward = -10`):**
  - Rata-rata reward 50 episode pertama: **`-42.62`** → 50 episode terakhir: **`9.86`** (50/50 mencapai `goal` di blok 451–500).
- **Jalur Optimal yang Dipelajari (`agent.play`):**
  `[(0, 0), (1, 0), (2, 0), (2, 1), (2, 2), (3, 2), (4, 2), (4, 1), (4, 0), (5, 0), (6, 0)]`
  - **10 langkah**, **tidak melewati lumpur**, **total reward = `+11`** (sesuai perhitungan manual).
- **Eksperimen Reward Lumpur:**
  - `-1` & `-2` → memilih lewat lumpur (`8` langkah, reward `+13` dan `+12`).
  - `-5` & `-10` → memutar menghindari lumpur (`10` langkah, reward `+11`).
  - `-3` (titik impas kedua jalur = `+11`) → hasil bergantung pada `random_state` (`29` lewat lumpur; `30–33` memutar).
- **Eksperimen Hyperparameter:** `alpha = 0.01` gagal mencapai `G` dalam 500 episode (`time out`), sedangkan `epsilon_decay = 0.999` tetap menemukan jalur optimal meski reward rata-rata selama training rendah (`-24.62`) karena masih sering bereksplorasi.

### Bagian D & Bonus (`scikit-learn`)
- Seluruh 5 pertanyaan pemahaman konsep (Bagian D) telah dijawab dengan ringkas dan jelas.
- Pada bagian Bonus, hasil `StandardScaler`, `KMeans`, `PCA`, dan `silhouette_score` dari **scikit-learn** menghasilkan nilai *inertia* (`23.6910` & `57.9853`), *silhouette score* (`0.6325` & `0.7091`), *explained variance ratio* (`0.7895`), *loadings*, serta pengelompokan data yang **100% konsisten** dengan implementasi NumPy.
