# FAISS Vector Database

Setelah menjalankan notebook, folder ini berisi:
- `faq_index.faiss` — index FAISS dengan 59 vektor
- `faq_embeddings.npy` — cache vektor untuk menghindari API embedding berulang
- `embedding_metadata.json` — hash dataset dan konfigurasi model

File dihasilkan oleh notebook, bukan hasil precomputed; unggah index FAISS ke repository sesuai brief. Jangan mengubah model embedding tanpa membangun ulang seluruh index.
