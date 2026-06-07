📰 Deteksi Hoaks Berita Politik Indonesia Menggunakan Naive Bayes dan Support Vector Machine
📌 Deskripsi Proyek
Proyek ini bertujuan untuk mendeteksi berita hoaks dan fakta pada berita politik Indonesia menggunakan teknik Text Mining dan Machine Learning. Model yang dibandingkan adalah beberapa varian Naive Bayes dan Support Vector Machine (SVM) untuk mengetahui algoritma yang memberikan performa terbaik dalam klasifikasi berita hoaks politik Indonesia.

🎯 Tujuan
Menerapkan metode Naive Bayes dan Support Vector Machine untuk klasifikasi berita politik Indonesia.
Membandingkan performa kedua algoritma dalam mendeteksi berita fakta dan hoaks.
Menentukan model terbaik berdasarkan metrik evaluasi klasifikasi.
📂 Dataset
Dataset yang digunakan berasal dari Indonesian Fact and Hoax Political News yang tersedia di Kaggle.

Sumber data:
CNN Indonesia (Fakta)
Kompas (Fakta)
Tempo (Fakta)
TurnBackHoax (Hoaks)

Jumlah data awal:
Sumber	Jumlah Data
CNN Indonesia	10.000
Kompas	4.750
Tempo	6.592
TurnBackHoax	10.384
Total	31.726

⚙️ Metodologi
1. Data Preparation
Manual Labelling
Penggabungan Dataset
Exploratory Data Analysis (EDA)
2. Text Preprocessing
Lowercase
Cleaning Text
Tokenization
Normalization
Stopword Removal
Stemming (Sastrawi)
3. Feature Engineering
TF-IDF (5.000 fitur)
SMOTE (Handling Imbalanced Data)
Chi-Square Feature Selection (2.000 fitur terbaik)
4. Machine Learning Models
Support Vector Machine
Linear Kernel
RBF Kernel
Polynomial Kernel
Sigmoid Kernel
Naive Bayes
Multinomial Naive Bayes
Gaussian Naive Bayes
Bernoulli Naive Bayes
Complement Naive Bayes

📊 Evaluasi Model
Metrik evaluasi yang digunakan:
Accuracy
Precision
Recall
F1-Score
Confusion Matrix

🏆 Hasil Terbaik
Model terbaik yang diperoleh adalah:
SVM Kernel RBF + Pipeline SMOTE → Chi-Square

Performa:
Accuracy: 99,82%
Hanya menghasilkan 9 kesalahan prediksi dari 6.259 data uji.
Mampu menangkap hubungan non-linear pada data TF-IDF dengan sangat baik.

Sebagai alternatif yang lebih ringan secara komputasi:
Bernoulli Naive Bayes
Accuracy: 98,90%
Waktu komputasi: 2,06 detik

🛠️ Tools & Libraries
Python
Pandas
NumPy
Scikit-Learn
Imbalanced-Learn (SMOTE)
Sastrawi
Matplotlib
Seaborn
WordCloud
📁 Struktur Project
├── dataset/
│   ├── dataset_cnn_10k.xlsx
│   ├── dataset_kompas_4k.xlsx
│   ├── dataset_tempo_6k.xlsx
│   └── dataset_turnbackhoax_10k.xlsx
│
├── notebooks/
│   ├── Final_Project_Source_Code_1.ipynb
│   └── Final_Project_Source_Code_2.ipynb
│
├── data/
│   ├── df_preprocessed.csv
│   └── new_kamusalay.csv
│
├── laporan/
│   └── Laporan_Akhir_Project.pdf
│
└── README.md
👥 Tim Pengembang
Jeika Antama Syalom Tarigan (24031554011)
Ayda Nur' Salzabillah       (24031554017)
Gresya Maranatha Sihaloho   (24031554027)
Muhammad Zikri Widiandra    (24031554088)

Program Studi Sains Data
Fakultas Matematika dan Ilmu Pengetahuan Alam
Universitas Negeri Surabaya (UNESA)