# **Analisis Sentimen Review Aplikasi BPJS Kesehatan (Mobile JKN) di Google Play Store**

## **Deskripsi Proyek**
Proyek ini bertujuan untuk menganalisis sentimen ulasan pengguna terhadap aplikasi BPJS Kesehatan (Mobile JKN) yang tersedia di Google Play Store. Analisis sentimen ini bertujuan untuk menganalisis sentimen (positif, negatif, atau netral) dari ulasan pengguna terhadap sebuah aplikasi di Google Play Store, yaitu JKN Mobile. Analisis sentimen dilakukan menggunakan beberapa pendekatan Machine Learning dan Deep Learning.


## **Dataset**
Dataset yang digunakan dalam proyek ini diperoleh dengan melakukan scraping ulasan dari aplikasi "BPJS Kesehatan" (ID: `app.bpjs.mobile`) di Google Play Store menggunakan library `google-play-scraper`. Dataset ini mencakup ulasan dalam bahasa Indonesia (`lang='id'`) dari pengguna di Indonesia (`country='id'`) dan diurutkan berdasarkan relevansi (`sort=Sort.MOST_RELEVANT`). Jumlah ulasan yang diambil dibatasi hingga 100.000.

Dataset yang telah di-scrape disimpan dalam format CSV dengan nama `ulasan_JKN.csv`.

## **Tahapan Proyek**
1. **Import Library**: Mengimpor semua library yang dibutuhkan untuk analisis.
2.  **Scraping Data**: Mengambil data ulasan dari Google Play Store menggunakan `google-play-scraper`.
3.  **Penyimpanan Data**: Menyimpan data ulasan yang telah di-scrape ke dalam file CSV. 
4.  **Loading Dataset**: Memuat dataset dari file CSV.
5.  **Data Cleaning**: Melakukan pembersihan data, termasuk menangani missing values dan duplikasi.
6.  **Preprocessing**: Melakukan tahapan preprocessing teks seperti:
    *   Text Cleaning
    *   Case Folding
    *   Tokenizing
    *   Stopword Removal
    *   Slangwords Fixing (menggunakan kamus slangwords)
    *   Stemming (menggunakan Sastrawi)
7.  **Pelabelan**: Menentukan polaritas sentimen (positif, negatif, netral) pada setiap ulasan.
8.  **Visualisasi Word Cloud**: Membuat word cloud untuk setiap kategori sentimen (positif, netral, negatif) untuk melihat kata-kata yang paling sering muncul.
9.  **Data Splitting**: Memisahkan data menjadi fitur (ulasan teks yang sudah dipreprocessing) dan label (polaritas sentimen).
10.  **Pemodelan**: Melatih dan mengevaluasi beberapa model klasifikasi sentimen:
        * **Model 1**: Bidirectional LSTM dengan Tokenizer, Padding, dan Embedding. Data dibagi 80% untuk training dan 20% untuk testing.
        *   **Model 2**: Regresi Logistik dengan TF-IDF Vectorizer. Data dibagi 80% untuk training dan 20% untuk testing.
        *   **Model 3**: SVM dengan TF-IDF Vectorizer. Data dibagi 70% untuk training dan 30% untuk testing.


## **Hasil Pemodelan**

Berikut adalah tabel ringkasan akurasi dari setiap model yang dilatih:

| Model                     | Akurasi Training | Akurasi Testing |
| :------------------------ | :--------------- | :-------------- |
| Bidirectional LSTM        | 96.80%           | 94.18%          |
| Regresi Logistik (TF-IDF) | 97.23%           | 92.29%          |
| SVM (TF-IDF)              | 96.84%           | 92.41%          |

## **Contoh Kalimat dan Prediksi dengan BiLSTM**
- **Kalimat:** terimakasih jkn mobile.... aplikasinya bagus banget, sangat membantu dan praktis
  - **Prediksi Sentimen:** positive
- **Kalimat:** Belum ada masalah sejauh ini, masih dipantau
  - **Prediksi Sentimen:** neutral
- **Kalimat:** aplikasi jelek, lemot, dan ribet. susah verifikasi wajah. bisa tolong diperbaiki
  - **Prediksi Sentimen:** negative

## **Kesimpulan**

Berdasarkan hasil evaluasi, ketiga model (Bidirectional LSTM, Regresi Logistik, dan SVM) menunjukkan performa yang baik dalam klasifikasi sentimen ulasan aplikasi JKN, dengan akurasi di atas 92% pada data testing. Model Regresi Logistik memiliki akurasi training tertinggi, sementara model Bidirectional LSTM memiliki akurasi testing tertinggi. Pilihan model terbaik dapat bergantung pada kebutuhan spesifik, seperti kecepatan inferensi atau interpretasi model.
