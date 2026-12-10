# Proyek Pertama: Menyelesaikan Permasalahan Human Resources (Jaya Jaya Maju)

## Business Understanding

**Jaya Jaya Maju** adalah perusahaan multinasional yang telah berdiri sejak tahun 2000 dan memiliki lebih dari 1.000 karyawan yang tersebar di seluruh negeri. Meskipun telah berkembang menjadi perusahaan besar, Jaya Jaya Maju menghadapi tantangan dalam pengelolaan karyawan yang berdampak pada **tingginya *attrition rate* hingga lebih dari 10%**.

### Permasalahan Bisnis
1. Tingginya *attrition rate* (karyawan yang keluar dibandingkan total karyawan keseluruhan) yang mencapai **16,92%** pada data historis berlabel.
2. Belum adanya identifikasi berbasis data mengenai faktor-faktor utama yang mendorong karyawan untuk keluar (*resign*).
3. Departemen HR belum memiliki *business dashboard* untuk memonitor indikator *attrition* secara berkala maupun sistem prediksi dini (*early warning*) untuk mendeteksi karyawan berisiko tinggi.

### Cakupan Proyek
- **Exploratory Data Analysis (EDA):** Menganalisis dataset `employee_data.csv` (1.470 karyawan, 35 fitur) untuk menemukan pola dan faktor pendorong *attrition*.
- **Machine Learning Modeling:** Membangun dan mengevaluasi model klasifikasi untuk memprediksi risiko *attrition* karyawan, serta menyimpannya dalam bentuk *pipeline* (`model/attrition_model.joblib`) beserta skrip prediksi (`prediction.py`).
- **Business Dashboard:** Membuat *dashboard* interaktif untuk membantu departemen HR memonitor *attrition rate* dan faktor-faktor utamanya.

### Persiapan

**Sumber data:** `employee_data.csv` (1.470 baris, 35 kolom).
- Data berlabel (`Attrition` diketahui): **1.058 karyawan** (879 *Stay* / 0, 179 *Attrition* / 1 → *attrition rate* = **16,92%**).
- Data tidak berlabel (`Attrition` kosong/NaN): **412 karyawan** (dapat diprediksi risikonya menggunakan `prediction.py`).

**Setup environment:**
```bash
pip install -r requirements.txt
```

---

## Business Dashboard

*Business dashboard* dirancang dengan prinsip desain visual yang jelas dan fokus pada faktor-faktor utama penyebab *attrition*:
1. **KPI Overview:** Total Karyawan, Jumlah *Attrition*, *Attrition Rate* (16,92%), Rata-rata Gaji Bulanan, dan Persentase Lembur (*OverTime*).
2. **Attrition berdasarkan OverTime:** Menunjukkan lonjakan *attrition rate* pada karyawan yang bekerja lembur (*Yes*) dibandingkan yang tidak (*No*).
3. **Attrition berdasarkan Department & Job Role:** Mengidentifikasi peran dengan *attrition* tertinggi (*Sales Representative*, *Laboratory Technician*, *Human Resources*).
4. **Attrition berdasarkan Monthly Income & Job Level:** Memperlihatkan konsentrasi *attrition* pada kelompok gaji rendah (`<3k`) dan *JobLevel* 1.
5. **Attrition berdasarkan Kepuasan Kerja & Work-Life Balance:** Memonitor *JobSatisfaction*, *EnvironmentSatisfaction*, dan *WorkLifeBalance*.

- **Link Dashboard (Looker Studio / Tableau Public):** `[https://public.tableau.com/app/profile/angela.caroline.budiman/viz/dicoding-submission/Dashboard1?publish=yes]`
- **Screenshot Dashboard:**
- 
`angiee_dicoding-dashboard.png` 
<img width="1920" height="1080" alt="Screenshot (1511)" src="https://github.com/user-attachments/assets/b1db914b-d1fd-4b4b-a8bd-f7b0289243b9" />

`angiee Caroline Budiman_dicoding-dashboard(2).png`
<img width="1920" height="1080" alt="Screenshot (1512)" src="https://github.com/user-attachments/assets/3dda6719-51be-42a5-857d-6f6f70649932" />

---

## Menjalankan Sistem Machine Learning

Model *machine learning* (`LogisticRegression` dengan *hyperparameter tuning* dan *preprocessing pipeline*) telah disimpan di `model/attrition_model.joblib`.

Untuk menjalankan prediksi pada data karyawan (default: memprediksi 412 karyawan tanpa label pada `employee_data.csv`):
```bash
python prediction.py --input employee_data.csv --output prediction_results.csv
```

Hasil prediksi akan menampilkan ringkasan jumlah karyawan yang diprediksi *Attrition* vs *Stay*, daftar **Top 10 karyawan dengan probabilitas risiko tertinggi**, serta menyimpan hasil lengkap beserta `Risk_Level` (*Low*, *Medium*, *High*) ke `prediction_results.csv`.

---

## Conclusion

Berdasarkan hasil *Exploratory Data Analysis* (EDA) dan analisis *feature importance* dari model *machine learning*, faktor-faktor utama yang memengaruhi tingginya *attrition rate* di Jaya Jaya Maju adalah:
1. **Beban Lembur (*OverTime*):** Karyawan yang sering lembur memiliki risiko *attrition* jauh lebih tinggi dibandingkan karyawan yang tidak lembur.
2. **Jabatan & Departemen (*JobRole* & *Department*):** Posisi *Sales Representative*, *Laboratory Technician*, dan *Human Resources* memiliki tingkat *attrition* tertinggi.
3. **Kompensasi & Jenjang Karier (*MonthlyIncome* & *JobLevel*):** Karyawan pada *JobLevel* 1 dengan pendapatan bulanan rendah (`<3k`) paling rentan keluar.
4. **Usia & Masa Kerja (*Age* & *YearsAtCompany*):** Karyawan berusia lebih muda dan memiliki masa kerja singkat cenderung lebih mudah berpindah perusahaan.
5. **Kepuasan Kerja & Lingkungan (*JobSatisfaction*, *EnvironmentSatisfaction*, *WorkLifeBalance*):** Tingkat kepuasan kerja, lingkungan, dan keseimbangan kehidupan kerja yang lebih rendah terlihat berkaitan dengan kecenderungan attrition yang lebih tinggi dalam data.

---

## Rekomendasi Action Items

Untuk menekan *attrition rate* di bawah target (<10%), berikut langkah konkret yang direkomendasikan bagi departemen HR Jaya Jaya Maju:

1. **Evaluasi & Pengendalian Jam Lembur (*OverTime*):**
   - Melakukan audit beban kerja pada divisi dengan jam lembur tinggi (terutama *Sales* dan *Research & Development*).
   - Menerapkan batas maksimal lembur bulanan atau sistem kompensasi/cuti pengganti (*time-off in lieu*) yang lebih adil.
2. **Peninjauan Paket Kompensasi Entry-Level (*JobLevel 1*):**
   - Melakukan *benchmarking* gaji untuk posisi *Sales Representative* dan *Laboratory Technician* agar kompetitif di pasar.
   - Memberikan insentif berbasis kinerja atau *retention bonus* pada tahun pertama dan kedua masa kerja.
3. **Program Onboarding & Jalur Karier Jelas untuk Karyawan Baru/Muda:**
   - Memperkuat program *mentoring* dan *career pathing* bagi karyawan dengan masa kerja `< 3 tahun` agar mereka melihat prospek jangka panjang di perusahaan.
4. **Survei Kepuasan Berkala & Intervensi Dini:**
   - Menjalankan survei *JobSatisfaction* dan *EnvironmentSatisfaction* setiap kuartal.
   - Menggunakan skrip `prediction.py` secara berkala untuk mengidentifikasi karyawan dengan `Risk_Level = High` dan melakukan sesi *1-on-1 retention interview* sebelum mereka memutuskan keluar.

