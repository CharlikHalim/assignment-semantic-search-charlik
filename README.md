# Individual Assignment 3 — Semantic Search & LLM Application

AI Engineering Bootcamp: prototype customer service berbasis FAQ e-commerce yang membangun pipeline **ingest → embed → store → retrieve → generate**.

## Problem statement

Sistem membantu pelanggan menemukan jawaban untuk pertanyaan pemesanan, pembayaran, pengiriman, retur, akun, promo, produk, dan customer service walaupun parafrase pertanyaan berbeda. Sistem menjawab **hanya** berdasarkan informasi FAQ, bukan data status pesanan atau pengetahuan umum.

## Dataset

File asli `data/ecommerce_faq_knowledge_base.csv` berisi **59 FAQ**, **8 kategori**, dan 4 kolom (`faq_id`, `category`, `question`, `answer`). Data sumber tidak diubah.

## Arsitektur

1. **Ingest:** muat CSV dengan Pandas, periksa kategori.
2. **Embed:** gabungkan `question` + `answer`; vektor `gemini-embedding-001` (768 dimensi, `RETRIEVAL_DOCUMENT`).
3. **Store:** normalisasi vektor lalu simpan FAISS `IndexFlatIP` (cosine similarity) ke `vectorstore/faq_index.faiss`.
4. **Retrieve:** query diubah ke embedding `RETRIEVAL_QUERY`, ambil top-3 FAQ relevan.
5. **Generate:** prompt Persona, Task, Context, Format menggunakan `gemini-3.5-flash-lite`, hanya berdasarkan FAQ yang ditemukan.
6. **Evaluate:** minimal 5 query (langsung, parafrase, di luar KB). Analisis relevansi manual.

## Cara menjalankan (Windows 11 / VS Code)

Pastikan Python 3.11 atau 3.12 64-bit terinstal. Buka folder project pada VS Code lalu jalankan di PowerShell:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
Copy-Item .env.example .env
notepad .env
```

Isi `GEMINI_API_KEY` dengan API key pribadi dari https://aistudio.google.com/apikey. **Jangan unggah `.env` ke GitHub.** Buka `notebook/starter_notebook_semantic_search.ipynb`, pilih kernel Python `.venv`, lalu jalankan setiap cell berurutan.

Jika `py -3.11` tidak tersedia, sesuaikan dengan versi Python 64-bit Anda (`py -0p` untuk melihat daftar) atau gunakan `python -m venv .venv`.

Setelah berhasil, notebook membuat:

- `vectorstore/faq_index.faiss` — index FAISS (wajib disertakan pada submission)
- `vectorstore/faq_embeddings.npy` — cache embedding
- `vectorstore/embedding_metadata.json` — konfigurasi dan hash dataset
- `documentation/retrieval_test_results.csv` — skor dan jawaban aktual dari API

## Pengujian dan analisis

Tabel hasil aktual belum diisi karena butuh API key pengguna. Setelah notebook selesai dijalankan, isi **`documentation/retrieval_test_results.md`**, termasuk query langsung, parafrase, dan pertanyaan di luar KB. Bedakan *retrieval relevan* dari *jawaban LLM benar*.

## Keterbatasan

- FAQ hanya 59 entri; produk/aturan baru mungkin tidak tercakup.
- Tidak terhubung ke sistem pesanan sebenarnya.
- Hasil top-3 dapat tetap kurang relevan bila pertanyaan di luar knowledge base.
- Similarity bukan confidence jawaban; kebutuhan threshold harus diuji dengan data validasi.
- Model/API berpotensi berubah, memiliki quota dan biaya.

## Keamanan

`.env` sengaja masuk `.gitignore`, dan **harus tetap disimpan**. Periksa `git status` dan `git check-ignore .env` sebelum commit. Jangan mengunggah API key atau data pelanggan pribadi.

## Submission

Buat repository `assignment-semantic-search-nama-peserta`. Upload notebook, dataset, FAISS index, script notebook pembuat index, requirements, README, dan hasil pengujian serta analisis. Pastikan mentor dapat mengaksesnya.

## Referensi

- Gemini Embeddings: https://ai.google.dev/gemini-api/docs/embeddings
- Gemini Models: https://ai.google.dev/gemini-api/docs/models
- Gemini API Key: https://aistudio.google.com/apikey
