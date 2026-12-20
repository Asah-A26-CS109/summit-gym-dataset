# Summit Gym — Dataset

Repositori ini merupakan pusat penyimpanan dataset proyek **Summit Gym** yang dikembangkan oleh tim **Asah A26-CS109** pada Learning Path Data Science. Dataset disediakan untuk mendukung analisis bisnis, pengembangan dashboard, serta serah terima data kepada anggota tim lainnya.

Data yang digunakan bersifat **sintetis**, disusun berdasarkan struktur dan parameter operasional Summit Gym. Dataset tidak merepresentasikan secara langsung kondisi bisnis atau perilaku pelanggan sebenarnya.

## Tujuan Penggunaan

- Menyediakan dataset terstruktur untuk analisis membership, kunjungan, pendapatan, penjualan produk, churn, dan renewal.
- Mendokumentasikan versi data, hasil pengolahan, serta definisi kolom dan relasi antartabel.
- Mendukung penyusunan indikator bisnis dan dashboard analitik.
- Memfasilitasi penggunaan kembali dataset oleh tim Full-Stack dan AI Engineer sesuai kebutuhan.

## Struktur Repositori

| Folder | Keterangan |
| --- | --- |
| [dataset_V1/data_raw](dataset_V1/data_raw/) | Dataset mentah versi awal (V1). |
| [dataset_V2/dataset_rawV2](dataset_V2/dataset_rawV2/) | Dataset mentah versi revisi (V2). |
| [dataset_V2/dataset_clean](dataset_V2/dataset_clean/) | Sembilan dataset hasil data cleaning V2 dalam format CSV. |
| [dataset_prepared](dataset_prepared/) | Delapan dataset hasil data preparation untuk EDA dalam format Parquet. |
| [dataset_prepared_csv](dataset_prepared_csv/) | Versi CSV dari delapan prepared dataset untuk kemudahan penggunaan dan handoff. |
| [labeling_splitting](labeling_splitting/) | Dataset hasil labeling dan train-test splitting, script, serta dokumentasi handoff kepada AI Engineer. |

## Dataset Utama

Dataset Clean V2 merupakan versi yang digunakan sebagai acuan pengolahan data lanjutan. Cakupan tanggal data yang terdokumentasi adalah 1 Januari 2025 hingga 22 November 2026.

| Dataset | Jumlah Baris | Deskripsi |
| --- | ---: | --- |
| pengunjung | 1.500 | Informasi pengunjung gym. |
| membership | 1.000 | Data keanggotaan. |
| paket | 4 | Informasi paket layanan gym. |
| riwayat_membership | 3.109 | Riwayat periode keanggotaan. |
| kunjungan | 37.413 | Catatan aktivitas kunjungan. |
| kategori_transaksi | 8 | Referensi kategori transaksi. |
| transaksi | 8.416 | Catatan pemasukan dan pengeluaran. |
| detail_transaksi | 9.426 | Rincian item transaksi. |
| produk | 31 | Informasi produk. |

## Dokumentasi dan Panduan Penggunaan

| Dokumen | Fungsi |
| --- | --- |
| [README Dataset Clean V2](dataset_V2/README.md) | Menjelaskan struktur, cakupan, cara membaca, menggabungkan, dan menggunakan dataset. |
| [Data Dictionary Dataset V2](dataset_V2/02_Data%20Dictionary_Dataset%20V2.docx) | Mendokumentasikan kolom, tipe data, primary key, foreign key, dan relasi antartabel. |
| [README Prepared Dataset (Parquet)](dataset_prepared/README.md) | Menjelaskan dataset hasil preparation untuk EDA dan panduan penggunaannya. |
| [README Prepared Dataset (CSV)](dataset_prepared_csv/README.md) | Menjelaskan fungsi setiap file CSV dan panduan penggunaannya oleh anggota tim. |
| [README Labeling dan Splitting](labeling_splitting/README.md) | Menjelaskan aturan labeling, metode splitting, hasil validasi, dan panduan handoff. |
| [Data Dictionary Labeling dan Splitting](labeling_splitting/04_Data%20Dictionary_Labeling_Train-Test%20Splitting.docx) | Mendokumentasikan struktur dan definisi kolom dataset hasil labeling dan splitting. |

## Alur Pengolahan Data

Data Raw V1 → Data Raw V2 → Data Cleaning V2 → Data Preparation → Exploratory Data Analysis (EDA) → Dashboard dan Rekomendasi Bisnis.

Dataset Clean V2 juga digunakan untuk proses labeling churn/renewal dan train-test splitting sebagai jalur handoff terpisah kepada AI Engineer.

Pekerjaan Data Science mencakup business understanding, pengolahan data, analisis, visualisasi, validasi, dan persiapan data untuk kebutuhan tim. Pelatihan serta evaluasi model machine learning tidak termasuk dalam cakupan pekerjaan Data Science pada repositori ini.

## Lokasi Bukti Pengerjaan Data Science

Notebook proses dan source code dashboard tersedia pada repositori terpisah, yaitu [summit-gym-ds](https://github.com/Asah-A26-CS109/summit-gym-ds).

| Tahapan | Bukti / Lokasi |
| --- | --- |
| Business Understanding dan pertanyaan bisnis | [01_Business_Understanding.ipynb](https://github.com/Asah-A26-CS109/summit-gym-ds/blob/main/notebooks/01_Business_Understanding.ipynb) |
| Parameter dan sumber data sintetis | [Data Parameters V2](https://github.com/Asah-A26-CS109/summit-gym-ds/blob/main/notebooks/00_Data_Parameters_Summit_Gym_V2.txt) |
| Data Wrangling V1 | [02_Data_Wrangling_Summit_Gym_(V1).ipynb](https://github.com/Asah-A26-CS109/summit-gym-ds/blob/main/notebooks/02_Data_Wrangling_Summit_Gym_%28V1%29.ipynb) |
| Data Wrangling V2 | [03_Data_Wrangling_Summit_Gym_(V2).ipynb](https://github.com/Asah-A26-CS109/summit-gym-ds/blob/main/notebooks/03_Data_Wrangling_Summit_Gym_%28V2%29.ipynb) |
| Data Preparation | [04_Preparation_(EDA)_SG.ipynb](https://github.com/Asah-A26-CS109/summit-gym-ds/blob/main/notebooks/04_Preparation_%28EDA%29_SG.ipynb) |
| EDA, temuan, dan rekomendasi bisnis | [05_EDA_SG.ipynb](https://github.com/Asah-A26-CS109/summit-gym-ds/blob/main/notebooks/05_EDA_SG.ipynb) |
| Data Validation | [06_Validasi_Data Science.ipynb](https://github.com/Asah-A26-CS109/summit-gym-ds/blob/main/notebooks/06_Validasi_Data%20Science.ipynb) |
| Labeling dan train-test splitting | [Dokumentasi dan hasil labeling/splitting](labeling_splitting/) |
| Handoff dataset | [Prepared dataset CSV](dataset_prepared_csv/) dan [file handoff AI Engineer](labeling_splitting/) |
| Pengembangan dashboard | [Source code dashboard Streamlit](https://github.com/Asah-A26-CS109/summit-gym-ds/tree/main/summit_gym_dashboard) |

## Cara Mengakses Dataset

1. Pilih folder dataset sesuai kebutuhan dan baca README serta Data Dictionary yang relevan.
2. Buka file yang diperlukan di GitHub dan unduh menggunakan opsi **Download raw file** jika tersedia. Untuk mengunduh seluruh repositori, klik **Code → Download ZIP**.
3. Untuk hasil labeling dan splitting, unduh dan ekstrak `data.zip`. Script pendukung tersedia pada `script.zip`.
4. Dataset CSV dapat digunakan melalui Google Colab, Jupyter Notebook, atau aplikasi pengolahan data lainnya. Dataset Parquet dapat dibaca menggunakan pandas dengan dukungan pyarrow.

Gunakan versi Clean V2 untuk analisis yang membutuhkan tabel sumber dan prepared dataset untuk analisis yang membutuhkan data hasil integrasi serta transformasi. Periksa granularitas, tipe data, definisi KPI, dan aturan missing value sebelum menggunakan atau menggabungkan dataset.

## Dashboard Summit Gym

**[Akses Dashboard Summit Gym](https://summitgymdashboard.streamlit.app/)**

Dashboard analitik dapat dibuka langsung melalui browser tanpa menjalankan kode secara lokal. Halaman yang tersedia meliputi Overview, Membership, Kunjungan, Pendapatan, Churn & Renewal, serta Perubahan Aktivitas.

## Repositori Terkait

- [Summit Gym Dataset](https://github.com/Asah-A26-CS109/summit-gym-dataset) — penyimpanan dataset dan dokumentasi penggunaan.
- [Summit Gym Data Science](https://github.com/Asah-A26-CS109/summit-gym-ds) — notebook pengolahan, analisis, validasi, dan pengembangan dashboard.
