# Analisis Penjualan, Segmentasi Pelanggan (RFM), dan Retensi Cohort: Online Retail II

Proyek portofolio analisis data ritel online berbasis dataset **Online Retail II** (UCI Machine Learning Repository). Proyek ini menjawab tiga pertanyaan bisnis:

1. Bagaimana tren penjualan, musimnya, dan produk apa yang paling menyumbang pendapatan?
2. Siapa pelanggan terbaik dan siapa yang berisiko hilang? (segmentasi RFM)
3. Seberapa banyak pelanggan yang kembali membeli setelah pembelian pertamanya? (retensi cohort)

Seluruh pengolahan dilakukan dengan Python (pandas, seaborn). Dashboard Power BI menyusul.

## Ringkasan temuan

- Pendapatan bersih hampir tidak tumbuh: **+1,54%** untuk Januari-November 2011 dibanding 2010. Desember 2010 turun 2,4% dibanding Desember 2009.
- **November adalah puncak** di kedua tahun (1,40 juta pada 2010 dan 1,43 juta pada 2011), didahului kenaikan sejak September.
- Awal 2011 lebih lemah dari 2010 karena jumlah pesanan berkurang dan ada pembatalan besar di Januari. Penjualan pulih sejak Mei.
- **Champions** (25% pelanggan) memegang **70,7%** uang. Champions dan Loyal bersama (46% pelanggan) memegang 85,3%.
- Kelompok **Berisiko** (14% pelanggan) dulu sering membeli, tetapi rata-rata sudah 368 hari tidak membeli. Nilai per pelanggannya sekitar empat kali kelompok Hilang.
- Sekitar **16-27%** pelanggan kembali di bulan setelah pembelian pertama. Retensi melonjak tiap November di hampir semua kohort.

## Data

| Hal | Keterangan |
|---|---|
| Sumber | Online Retail II, UCI Machine Learning Repository |
| Isi | Transaksi toko online (Inggris), 1 Desember 2009 sampai 9 Desember 2011 |
| Format | File Excel dengan dua sheet: 2009-2010 dan 2010-2011 |
| Kolom | Invoice, StockCode, Description, Quantity, InvoiceDate, Price, Customer ID, Country |
| Ukuran setelah digabung | 1.067.371 baris, kemudian 1.044.848 baris setelah duplikat dibuang |

## Pembersihan data

Setiap aturan dicatat bersama alasannya. Kolom `Nilai` dihitung sebagai `Quantity x Price`.

| Langkah | Jumlah baris | Perlakuan | Alasan |
|---|---|---|---|
| Duplikat antar sheet | 22.523 | Dibuang dari sheet pertama | Kedua sheet tumpang tindih pada 1-9 Desember 2010, dan seluruh baris di jendela itu identik. Dipangkas berdasarkan tanggal, bukan dengan `drop_duplicates()`, agar baris kembar yang sah dalam satu invoice tidak ikut hilang |
| Kode non-produk | 4.415 | Dipisah ke tabel sendiri | Ongkos kirim (`DOT`, `POST`, `C2`), biaya (`AMAZONFEE`, `BANK CHARGES`, `CRUK`), penyesuaian pembukuan (`B`, `ADJUST`, `ADJUST2`), sampel, data uji, voucher, kode `DCGS`, `PADS`, `SP1002`. Bukan penjualan produk |
| Price = 0 | 5.946 (di luar kode non-produk) | Dipisah ke tabel stok | Tidak ada uang yang masuk. Berisi catatan stok internal seperti rusak, hilang, ditemukan, atau pengecekan |
| Invoice berawalan C | 19.165 | **Dipertahankan** | Pembatalan. Membuangnya sendirian akan menggelembungkan pendapatan karena pesanan aslinya tetap tercatat |
| Kode `M` (manual) | 1.398 | **Dipertahankan** | Berfungsi mengoreksi baris lain. Contoh: satu invoice yang salah input senilai 38.970 dibatalkan lewat `M` lalu dibuat ulang dengan jumlah yang benar |
| Customer ID kosong | 235.287 (22,5%) | Dipertahankan di analisis penjualan, **dikeluarkan** dari RFM dan cohort | RFM dan cohort dihitung per pelanggan |

Data akhir untuk analisis penjualan berisi 1.034.487 baris. Hasil akhirnya adalah **pendapatan bersih** (setelah pembatalan).

## Analisis 1: Penjualan

**Pendapatan bulanan** memuncak di November, dan Desember 2011 tidak dipakai dalam perbandingan karena datanya hanya sembilan hari.

| Perbandingan | 2010 | 2011 | Selisih |
|---|---|---|---|
| Total Januari-November | 8.387.951 | 8.517.063 | +1,54% |
| Januari-April | 2.518.575 | 2.231.692 | -11,4% |
| Mei-November | 5.869.376 | 6.285.371 | +7,1% |

**Mengapa awal 2011 lemah:**

- Februari sampai April 2011: jumlah invoice turun 8%, 14%, dan 15% dibanding 2010, sedangkan ukuran pesanan relatif stabil.
- Januari 2011 berbeda: penjualan kotor justru naik 6,8%, tetapi pendapatan bersih turun 4,7% karena pembatalan yang jauh lebih besar dari Januari 2010.

**Produk dengan pendapatan terbesar** (dikelompokkan per `StockCode`, bukan per `Description`, karena satu kode bisa punya beberapa penulisan nama):

| Kode | Produk | Pendapatan |
|---|---|---|
| 22423 | Regency Cakestand 3 Tier | 314.513 |
| 85123A | White Hanging Heart T-Light Holder | 248.679 |
| 85099B | Jumbo Bag Red Retrospot | 178.719 |
| 47566 | Party Bunting | 147.157 |
| 84879 | Assorted Colour Bird Ornament | 128.907 |

## Analisis 2: Segmentasi pelanggan (RFM)

**Metode.** Tanggal acuan 10 Desember 2011 (sehari setelah transaksi terakhir). Hanya pelanggan dengan Customer ID (5.868 pelanggan).

- **Recency**: hari sejak pembelian terakhir (hanya invoice non-C)
- **Frequency**: jumlah invoice unik (hanya invoice non-C)
- **Monetary**: total `Nilai` bersih setelah pembatalan, sehingga bisa bernilai negatif

Tiap komponen diberi skor 1-5 dengan pembagian kuantil. Skor Recency dibalik: hari yang sedikit berarti skor tinggi.

| Segmen | Syarat | Pelanggan | Uang | Rata-rata per pelanggan |
|---|---|---|---|---|
| Champions | R >= 4 dan F >= 4 | 1.477 (25,2%) | 70,7% | 7.794 |
| Loyal | R >= 3 dan F >= 3 | 1.217 (20,7%) | 14,6% | 1.948 |
| Berisiko | R <= 2 dan F >= 3 | 827 (14,1%) | 8,4% | 1.661 |
| Hilang | R <= 2 dan F <= 2 | 1.520 (25,9%) | 3,6% | 385 |
| Baru / Menjanjikan | R >= 4 dan F <= 2 | 447 (7,6%) | 1,5% | 534 |
| Perlu perhatian | sisanya | 380 (6,5%) | 1,2% | 510 |

**Temuan:**

- Pendapatan sangat terkonsentrasi: satu Champions bernilai sekitar 20 kali pelanggan Hilang.
- **Berisiko** adalah kelompok yang paling layak dipanggil kembali. Mereka dulu membeli sering (rata-rata 4,9 pembelian) dengan nilai sekitar empat kali kelompok Hilang.
- Kelompok Hilang besar (seperempat pelanggan) tetapi nilainya kecil, karena rata-rata hanya 1,3 pembelian.

## Analisis 3: Retensi cohort

Kohort ditentukan dari bulan pembelian pertama tiap pelanggan. Retensi adalah persentase pelanggan kohort yang membeli lagi di bulan ke-n sesudahnya.

**Temuan:**

- Sekitar **16-27%** pelanggan kembali di bulan ke-1, lalu retensi bertahan di kisaran 10-30% pada bulan-bulan berikutnya dan tidak turun ke nol.
- Retensi **melonjak pada November** di banyak kohort sekaligus (pola diagonal di heatmap). Pelanggan lama kembali di bulan itu tanpa memandang kapan mereka bergabung, sejalan dengan puncak pendapatan November.
- Kohort **Desember 2009** paling tinggi (26-50%) karena berisi pelanggan yang sudah aktif sebelum data dimulai, jadi tidak setara dengan kohort lain.
- Kohort **Desember 2010** paling rendah (retensi bulan ke-1 hanya 9%). Dugaannya banyak pembeli musiman atau pembeli hadiah akhir tahun. Ini dugaan dan belum diuji.

## Keterbatasan

- **Customer ID kosong (22,5% baris)** tidak masuk RFM dan cohort. Hasil kedua analisis itu hanya mewakili pelanggan yang tercatat.
- **Frequency** dihitung dari invoice non-C. Invoice yang dibatalkan lalu dibuat ulang (contoh: pelanggan 15098 pada 10 Juni 2011) bisa terhitung lebih dari satu pembelian.
- **Baris Price = 0 yang punya nama produk** bisa berarti barang gratis atau harga yang belum terisi. Datanya tidak bisa membedakan keduanya.
- **Desember 2011** hanya berisi sembilan hari. Bulan itu tidak dipakai dalam perbandingan, dan sel terakhir tiap baris pada heatmap cohort jatuh di bulan itu sehingga tidak dibaca sebagai retensi.
- **Pembagian kuantil** membuat 40% pelanggan selalu berada di skor Recency 1-2. Jumlah pelanggan di kelompok Hilang dan Berisiko tidak dibaca sebagai temuan, yang bermakna adalah komposisi dan nilai uangnya.
- Pengujian pasangan antara pembatalan dan pesanan pengganti pada kode `M` masih kasar (hanya mencocokkan jumlah uang, tanpa memeriksa waktu).

## Alat

Python, pandas, seaborn, matplotlib, Jupyter. Power BI (dashboard) direncanakan.

## Struktur proyek

```
online-retail-ii/
  README.md
  notebook/            analisis dan pembersihan data
  data/                data mentah (tidak diunggah) dan hasil akhir
  dashboard/           berkas Power BI (menyusul)
```
