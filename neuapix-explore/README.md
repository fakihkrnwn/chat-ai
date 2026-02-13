# NeuAPIX Explore Workspace

Workspace ini dipakai untuk eksplorasi awal (dummy/sandbox), terpisah dari project utama.

## Tujuan
- Tarik report NeuAPIX via API.
- Simpan all value (raw) untuk validasi awal.
- Simulasikan output ke DB dengan DuckDB sebelum akses DB production diberikan.

## Struktur
- `notebooks/` : notebook eksplorasi
- `data/raw/` : data mentah hasil API
- `data/processed/` : data hasil olahan
- `sql/` : query SQL bantu validasi

## Cara mulai cepat
1. Copy `.env.example` menjadi `.env`.
2. Isi nilai token/API sesuai akses kamu.
3. Jalankan notebook eksplorasi di folder `notebooks/`.

## Catatan keamanan
- Jangan commit token asli ke git.
- Gunakan environment variable untuk token.
