# Customer RFM Segmentation & Retention Analysis

Analisis segmentasi pelanggan, retensi, performa wilayah, dan efektivitas kanal akuisisi berbasis 12.000 baris data transaksi dari 1.997 pelanggan unik. Proyek ini bertujuan memetakan pelanggan bernilai tinggi (*Champions*), mengidentifikasi risiko pelanggan tidak aktif (*At Risk / Dormant*), serta merumuskan strategi retensi dan akuisisi yang terukur.

---

## Ringkasan Metrik Utama

| Metrik | Nilai | Keterangan |
| :--- | :--- | :--- |
| **Total Customers** | `1,997` | Pelanggan unik teranalisis |
| **Active Customers** | `1,238` (`62.0%`) | Bertransaksi dalam `< 60` hari terakhir |
| **At Risk / Dormant** | `759` (`38.0%`) | Tidak bertransaksi `≥ 60` hari |
| **Total Revenue** | `Rp 2,498,228,300` | Dari total `12,000` transaksi |
| **Average Order Value (AOV)** | `Rp 208,186` | Rata-rata nilai per transaksi |
| **Champions (High Value)** | `352` (`17.6%`) | Segmen pelanggan dengan frekuensi & nilai belanja tertinggi |

---

## Dashboard Visualisasi

![Customer Analytics Dashboard](assets/maunexa_rfm_full_dashboard.jpg)

---

## Temuan Utama (Key Insights)

* **Tingkat Retensi & Risiko Dormant:** Dari 1.997 pelanggan unik, rata-rata frekuensi transaksi mencapai 6 kali per pelanggan. Namun, **38,0% (759 pelanggan)** masuk kategori *At Risk / Dormant* (`≥ 60` hari tanpa transaksi), sementara **17,6% (352 pelanggan)** berada di segmen *Champions (High Value)* yang dipimpin oleh `CUST-01601` (`Rp 4,984,800`).
* **Performa Geografis (City):** **Bandung** menjadi kota dengan basis pelanggan *High Value* terbanyak (**62 pelanggan**), sedangkan **Semarang** mencatat volume transaksi tertinggi (**1.857 transaksi**).
* **Kualitas Kanal Akuisisi & Pembelian:** **Affiliate** merupakan kanal akuisisi dengan total kontribusi revenue terbesar (**Rp 647,185,400**; rata-rata **Rp 1,230,390** per pelanggan; **3.142 transaksi**), sementara **Website** mendominasi sebagai kanal transaksi utama (**4.064 transaksi**).
* **Variabilitas Nilai Transaksi:** Nilai transaksi memiliki rentang dari `Rp 8,700` hingga `Rp 2,192,200` (rata-rata `Rp 208,186` dengan standar deviasi `Rp 164,658`), yang menunjukkan adanya segmen daya beli premium di samping transaksi reguler.

---

## Rekomendasi Tindakan (Action Plan)

1. **Kampanye Win-Back Pelanggan Dormant:** Menjalankan program reaktivasi terarah kepada **759 pelanggan** berisiko *dormant* (`≥ 60` hari), dengan prioritas utama pada pelanggan yang memiliki nilai *monetary* historis tertinggi.
2. **Program Loyalitas Segmen Champions:** Mempertahankan **352 pelanggan** *Champions (High Value)* melalui penawaran eksklusif dan personalisasi agar tidak turun ke segmen *At Risk*.
3. **Optimalisasi Wilayah Prioritas:** Memfokuskan alokasi promosi dan kemitraan strategis di **Bandung** sebagai basis pelanggan bernilai tinggi terbesar (`62 Champions`), sekaligus memperluas penetrasi di kota-kota potensial lainnya.
4. **Diversifikasi & Evaluasi Kanal Akuisisi:** Meningkatkan investasi pada kanal **Affiliate** dengan pemantauan ROI berkala serta mengevaluasi kualitas *lead* pada kanal terendah untuk mengurangi ketergantungan pada satu sumber akuisisi.

---

## Struktur Repository & Berkas Laporan

* `assets/maunexa_rfm_full_dashboard.jpg` — Tangkapan layar penuh *Customer Analytics Dashboard* (RFM, City, Acquisition Channel, dan Retention Map).
* `reports/Maunexa_Executive_Report.pptx` — Dek presentasi eksekutif lengkap yang mencakup profil data, pembersihan data, rincian tiap grafik, temuan utama, dan *action plan*.
* `data/<nama_file_data_gabungan.csv>` — Dataset pelanggan dan transaksi yang telah digabung dan distandarisasi.

---

**Disusun oleh:** Trio Maulana Malik, S.Kom.  
**Portofolio:** [portfolio-maulana-psi.vercel.app](https://portfolio-maulana-psi.vercel.app) | **LinkedIn:** [linkedin.com/in/triomaulanamalik](https://linkedin.com/in/triomaulanamalik)
```[cite: 5, 6]

