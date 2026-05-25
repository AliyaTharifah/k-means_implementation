# Customer Segmentation using K-Means Clustering

Proyek ini mengimplementasikan algoritma *Unsupervised Learning* **K-Means Clustering** untuk melakukan segmentasi pelanggan berdasarkan data riwayat transaksi di toko (`store_customers.csv`). Proyek ini ditulis menggunakan Python dengan pendekatan sel berurutan (*step-by-step notebook modular*).

## Alur Implementasi

Proyek ini dibagi menjadi beberapa tahapan utama di dalam notebook:
1. **Library Loading**: Memuat pustaka data science utama (`pandas`, `numpy`, `sklearn`, `matplotlib`, `seaborn`).
2. **Data Exploration & Cleaning**: Memeriksa informasi dataset dan menangani *missing values* (`.dropna()`) untuk memastikan kualitas data input.
3. **Feature Selection**: Memilih variabel esensial untuk klusterisasi, yaitu Pendapatan Tahunan (`Annual Income (k$)`) dan Skor Pengeluaran (`Spending Score (1-100)`).
4. **Data Normalization**: Mentransformasikan fitur ke dalam skala $0-1$ menggunakan `MinMaxScaler` agar perhitungan jarak Euclidean pada K-Means menjadi seimbang dan tidak terdistorsi perbedaan satuan.
5. **Model Training**: Melatih algoritma K-Means dengan konfigurasi `n_clusters=5` dan `random_state=42`.
6. **Evaluation**: Mengukur kualitas struktur pengelompokan menggunakan metrik **Silhouette Score**.
7. **Visualization**: Memvisualisasikan sebaran data hasil pengelompokan lengkap dengan posisi titik pusat (*Centroid*) masing-masing wilayah kluster.

## Hasil Analisis & Segmentasi Pelanggan

<img width="271" height="207" alt="{E6673BE7-8402-427C-988C-EEE3A86740BB}" src="https://github.com/user-attachments/assets/6811262f-fd28-4a98-af63-72bd0c2641aa" />

#### Persebaran Data Awal (Sebelum Clustering)
Tampilan: Semua titik data pelanggan masih berwarna merah seragam.

Fungsi: Digunakan untuk tahap Exploratory Data Analysis (EDA) guna melihat sebaran asli data mentah berdasarkan Annual Income (Sumbu X) dan Spending Score (Sumbu Y) sebelum dikelompokkan oleh algoritma.

<img width="275" height="219" alt="{7F5AE68B-480E-4875-BA05-8CCD34A9416F}" src="https://github.com/user-attachments/assets/cd20146c-95c3-458d-a557-2e8cf390624c" />

#### Hasil Akhir K-Means (Setelah Clustering)
Tampilan: Titik data sudah terbagi menjadi 5 warna berbeda sesuai kelompok kluster masing-masing.

Fitur Utama (Tanda X Merah): Merupakan Centroid (titik pusat) yang menjadi representasi nilai rata-rata dari setiap segmen pelanggan.

Fungsi: Menunjukkan keberhasilan algoritma K-Means dalam memetakan dan memisahkan karakteristik perilaku belanja pelanggan secara otomatis berdasarkan kedekatan jarak geometrisnya.


# Go!Track Clustering using K-Means

Proyek ini mengimplementasikan algoritma *Unsupervised Learning* **K-Means Clustering** untuk mengelompokkan data geospasial perjalanan taksi di kota New York berdasarkan koordinat penjemputan dari dataset *GPS Trajectories (Go!Track)*.

## Alur Implementasi

Proyek ini dibagi menjadi beberapa tahapan utama di dalam notebook:
1. **Library Loading**: Memuat pustaka utama (`pandas`, `numpy`, `sklearn`, `matplotlib`).
2. **Data Exploration & Cleaning**: Memeriksa informasi dataset dan membuang kolom yang tidak relevan (`linha`).
3. **Outlier Filtering**: Menyaring data koordinat agar fokus pada area geografis New York City (NYC) dan menghapus pencilan data (*outliers*).
4. **Feature Selection**: Mengambil variabel koordinat posisi, yaitu `pickup_longitude` dan `pickup_latitude`.
5. **Data Normalization**: Mentransformasikan koordinat ke dalam skala $0-1$ menggunakan `MinMaxScaler` untuk akurasi perhitungan jarak K-Means.
6. **Model Training**: Melatih model K-Means dengan konfigurasi `n_clusters=3` dan `random_state=42`.
7. **Evaluation**: Mengukur kualitas pemisahan wilayah kluster menggunakan **Silhouette Score**.
8. **Visualization**: Menampilkan visualisasi peta hasil kluster beserta titik pusatnya (*Centroid*).

## Interpretasi Visualisasi Data

<img width="277" height="205" alt="{E0084AE9-61F1-4057-A6E1-0610A1DE1F3A}" src="https://github.com/user-attachments/assets/4498022a-d7d0-4a56-bbe0-7ecef5406924" />

#### Persebaran Data Awal (Sebelum Clustering)

Tampilan: Kumpulan titik koordinat perjalanan masih berwarna **merah seragam**.

Fungsi: Digunakan untuk melihat sebaran asli data geospasial mentah. Grafik ini secara alami membentuk siluet fisik pulau Manhattan dan peta jalanan kota New York (NYC).

<img width="273" height="215" alt="{AB6FA8A8-E690-43DE-BEE6-39478407842F}" src="https://github.com/user-attachments/assets/79c352d3-ba21-4de0-931f-9e62559f9c27" />

#### Hasil Akhir K-Means (Setelah Clustering) 

Tampilan: Titik-titik koordinat pada peta telah terbagi menjadi **3 warna berbeda** sesuai wilayah kelompok kluster masing-masing.

Fitur Utama (Tanda X Merah): Merupakan **Centroid** (titik pusat) yang mewakili pusat spasial wilayah penjemputan taksi paling padat (*Hotspots*).
Fungsi: Menunjukkan keberhasilan algoritma K-Means dalam memetakan dan membagi wilayah penjemputan taksi di NYC secara otomatis berdasarkan kedekatan jarak geometrisnya.
