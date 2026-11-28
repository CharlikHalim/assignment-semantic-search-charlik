# Hasil Pengujian Semantic Search & LLM

Pengujian mencakup 6 query: 2 langsung, 3 parafrase, dan 1 pertanyaan yang tidak tersedia dalam knowledge base (KB).

## Tabel hasil pengujian

| No. | Jenis | Pertanyaan | Expected FAQ ID | Retrieved Top-3 FAQ ID | Top-1 Similarity | Hit@3? | Relevansi Jawaban LLM (Berdasarkan Cuplikan) | Analisis |
|---:|---|---|---:|---|---:|---|---|---|
| 1 | Langsung | Apakah saya bisa membayar dengan cicilan? | 20 | 20, 17, 22 | 0.8143 | Ya | Indikasi relevan; belum diverifikasi penuh | FAQ 20 ditemukan pada peringkat pertama. Cuplikan jawaban dimulai dengan konfirmasi bahwa pembayaran cicilan tersedia. Detail ketentuan belum terlihat seluruhnya. |
| 2 | Langsung | Bagaimana cara melacak paket yang sedang dikirim? | 10 | 10, 52, 12 | 0.7979 | Ya | Indikasi relevan; belum diverifikasi penuh | FAQ 10 ditemukan pada peringkat pertama. Cuplikan jawaban menyebut nomor resi pada halaman pesanan. |
| 3 | Parafrase | Paketku sudah telat beberapa hari melewati estimasi, aku harus lapor ke mana? | 12 | 12, 14, 16 | 0.8227 | Ya | Indikasi relevan; belum diverifikasi penuh | FAQ 12 ditemukan pada peringkat pertama, walaupun query menggunakan bahasa sehari-hari. Cuplikan jawaban membahas paket yang melewati estimasi pengiriman. |
| 4 | Parafrase | Uang saya sudah dipotong, tetapi pesanan masih dianggap belum dibayar. Bagaimana solusinya? | 21 | 21, 8, 19 | 0.8176 | Ya | Belum dapat dipastikan dari cuplikan | FAQ 21 ditemukan pada peringkat pertama. Awal respons berbunyi "Hal tersebut biasanya disebabkan oleh ke..."; solusi dan kesesuaiannya dengan FAQ perlu diperiksa pada jawaban lengkap. |
| 5 | Parafrase | Aku lupa kata sandi dan tidak bisa masuk ke akun, bagaimana memulihkannya? | 32 | 32, 55, 2 | 0.7537 | Ya | Indikasi relevan; belum diverifikasi penuh | FAQ 32 ditemukan pada peringkat pertama. Cuplikan jawaban mengarahkan ke fitur "Lupa Password". |
| 6 | Tidak ada di KB | Apakah toko menyediakan jasa servis laptop di rumah pelanggan? | Tidak ada | 11, 9, 5 | 0.6537 | N/A | Indikasi fallback yang sesuai | FAISS tetap mengembalikan tiga FAQ terdekat, meski tidak ada jawaban yang ditargetkan. Cuplikan respons dimulai dengan "Maaf, informasi tersebut belum tersedia di kno...", yang menunjukkan model kemungkinan mengakui keterbatasan KB. |


## Ringkasan hasil retrieval

| Indikator | Hasil aktual | Interpretasi |
|---|---:|---|
| Jumlah query pengujian | 6 | Dua langsung, tiga parafrase, satu di luar KB. |
| Query yang memiliki expected FAQ ID | 5 | Query nomor 1–5. |
| **Hit@3 (query dengan jawaban di KB)** | **5/5 = 100%** | Seluruh FAQ yang diharapkan ditemukan dalam tiga hasil teratas. |
| **Expected FAQ di posisi pertama** | **5/5 = 100%** | Pada lima query tersebut, FAQ yang diharapkan bahkan berada pada peringkat teratas. |
| Rentang top-1 similarity (query 1–5) | 0.7537–0.8227 | Skor berdasarkan hasil embedding dan FAISS; **bukan** probabilitas jawaban benar. |
| Top-1 similarity untuk query di luar KB | 0.6537 | Lebih rendah daripada seluruh lima query yang memiliki jawaban pada sampel uji ini. |
| Hit@3 untuk query di luar KB | N/A | Tidak ada FAQ target sehingga metrik tersebut memang tidak berlaku. |

Pada enam query yang diuji, sistem berhasil menemukan FAQ target untuk semua lima query yang mempunyai jawaban dalam KB (Hit@3 100%). 

## Analisis

### 1. Query langsung

- **Pembayaran cicilan (FAQ 20)**: FAQ target berada di posisi ke-1 dengan similarity **0.8143**. Jawaban Gemini yang terlihat dimulai dengan konfirmasi bahwa pelanggan dapat membayar menggunakan cicilan, sehingga tampak sesuai topik.
- **Melacak paket (FAQ 10)**: FAQ target berada di posisi ke-1 dengan similarity **0.7979**. Cuplikan jawaban menjelaskan nomor resi pada halaman pesanan, sehingga juga tampak sesuai topik.

Kedua query langsung berhasil menemukan FAQ yang diharapkan. 

### 2. Query parafrase

- **Paket terlambat (FAQ 12)**: posisi ke-1, similarity **0.8227**. Query menggunakan frasa sehari-hari seperti *"Paketku sudah telat"*, tetapi sistem menemukan FAQ keterlambatan pengiriman.
- **Pembayaran terpotong tetapi belum tercatat (FAQ 21)**: posisi ke-1, similarity **0.8176**. Retrieval sesuai expected ID, tetapi cuplikan respons terlalu pendek untuk memastikan kualitas saran yang diberikan.
- **Lupa kata sandi (FAQ 32)**: posisi ke-1, similarity **0.7537**. Query menggunakan frasa *"tidak bisa masuk ke akun"* dan respons yang terlihat menyebut *"Lupa Password"*.

Ketiga query parafrase menghasilkan **Hit@3 = 3/3**, dan semua FAQ target berada di peringkat pertama. Ini mendukung bahwa semantic search mampu menangkap hubungan makna pada contoh parafrase yang diuji.

### 3. Query yang tidak memiliki jawaban di knowledge base

Pertanyaan mengenai **jasa servis laptop di rumah pelanggan** tidak memiliki expected FAQ ID. FAISS tetap menampilkan FAQ **11, 9, 5** tetapi dengan top-1 similarity **0.6537**. 

### 4. Batasan

1. **Cakupan knowledge base terbatas** pada 59 FAQ. Pertanyaan baru atau sangat spesifik mungkin tidak memiliki jawaban.
2. **Sampel pengujian kecil**, hanya enam query. Nilai Hit@3 100% belum cukup untuk menyimpulkan performa sistem pada data pelanggan nyata.
3. **Similarity score tidak sama dengan confidence jawaban**. Skor yang relatif tinggi belum menjamin suatu FAQ dapat menjawab query.
4. **FAISS selalu mencari jawaban terdekat**. Pertanyaan di luar KB tetap memperoleh daftar FAQ teratas.