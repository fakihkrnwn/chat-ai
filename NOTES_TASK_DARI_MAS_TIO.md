# Notes: Task dari Mas Tio - NeuAPIX Data & Tokens

## Ringkasan Dokumen yang Diterima

### 1. NeuAPIX Messaging Platform API Documentation (v1.0)
- **Owner**: PT. Telkom Indonesia International (Telin)
- **Base URL**: `https://api.neuapix.com`
- **Auth**: Bearer Token (JWT)
- **Platform yang didukung**: WhatsApp (WA), SMS, EMAIL, LINE

#### Fitur API yang tersedia:
| Kategori | Endpoint | Deskripsi |
|----------|----------|-----------|
| Media | `POST /message/media` | Upload media file |
| Media | `GET /message/media/{mediaId}` | Get media by ID |
| Media WA | `POST /message/wamedia/{accountId}` | Upload media WA |
| Message | `POST /message` | Kirim pesan (text, image, video, audio, document, button, list, template, location, product) |
| Template | `POST /message/template` | Buat template (OTP, text, header, button, carousel) |
| Template | `GET /message/template?platform=WA&...` | Search template |
| Template | `DELETE /message/template/{id}` | Hapus template |
| WA Upload | `POST /message/waupload` | Resumable upload session |

#### Webhook Callbacks (status update pesan):
- Message Status: **SENT**, **DELIVERED**, **READ**, **DELETED**, **FAILED**, **UNDELIVERABLE**
- Channel events: text, reaction, media, location, contacts, button reply, list answer, ads click

### 2. Postman Collection (A_MP Copy 3)
- Berisi semua endpoint yang sama dengan dokumentasi
- Menggunakan variables: `{{url_msg}}` dan `{{accessToken}}`

---

## Analisis 3 Task dari Mas Tio

### Task 1: "Narik report di NeuAPIX pakai API"
**Kemungkinan yang dimaksud:**
- Menarik/extract data report dari NeuAPIX (misalnya: laporan pengiriman pesan, status delivery, dll.)
- **CATATAN**: Di dokumentasi API yang diterima, **TIDAK ada endpoint khusus untuk report/laporan**. Yang ada hanya:
  - Search Template (`GET /message/template?...`)
  - Webhook callbacks yang memberikan status update pesan
- **Kemungkinan**: Ada endpoint report yang belum terdokumentasi, atau report diambil dari dashboard NeuAPIX (`https://dashboard.neuapix.com`)

**Pertanyaan untuk mas Tio:**
1. Endpoint API mana yang dipakai untuk narik report? Apakah ada endpoint report yang belum ada di dokumentasi ini?
2. Report apa yang perlu ditarik? (misalnya: jumlah pesan terkirim, delivery rate, dll.)
3. Apakah report diambil dari API langsung atau dari dashboard web?
4. Periode data report-nya seperti apa? (harian, mingguan, bulanan?)
5. Output report mau disimpan dimana / dalam format apa? (CSV, Excel, database?)

### Task 2: "Button click time"
**Kemungkinan yang dimaksud:**
- Mengukur/tracking waktu respons ketika user meng-klik button di WhatsApp interactive message
- Di API NeuAPIX, ada fitur:
  - **Send Button** (`type: "button"`) - kirim pesan dengan tombol reply
  - **Webhook callback** `CHANNEL - RECEIVED ANSWER TO REPLY BUTTON` - callback ketika user klik tombol
  - **Webhook callback** `CHANNEL - RECEIVED CALLBACK FROM A QUICK REPLY BUTTON`
- Jadi mungkin task-nya: menghitung selisih waktu antara pesan button dikirim vs waktu user klik button tersebut

**Pertanyaan untuk mas Tio:**
1. "Button click time" itu maksudnya apa? Apakah mengukur waktu respons user terhadap button message?
2. Apakah ini terkait dengan webhook callback dari NeuAPIX?
3. Data button click time ini mau diproses bagaimana? (disimpan ke DB, divisualisasikan, dll.)
4. Apakah ini terkait dengan fitur button di WhatsApp interactive message NeuAPIX?

### Task 3: "Token Jupyter Notebook"
**Kemungkinan yang dimaksud:**
- Membuat Jupyter Notebook untuk analisis data token (JWT access token) NeuAPIX
- ATAU: Menyiapkan token authentication untuk akses NeuAPIX dari dalam Jupyter Notebook
- ATAU: Analisis token usage/billing dari NeuAPIX
- Di Postman Collection, auth menggunakan JWT Bearer Token yang berisi: `clientId`, `keyId`, `sessionId`, `userId`

**Pertanyaan untuk mas Tio:**
1. "Token" yang dimaksud itu token apa? JWT access token NeuAPIX atau token lain (seperti token billing/usage)?
2. Jupyter Notebook ini untuk apa? Analisis data, demo API, atau scripting otomatis?
3. Apakah sudah ada Jupyter environment yang dipakai? (JupyterHub, Google Colab, lokal?)
4. Apakah perlu generate/refresh token secara otomatis dari notebook?

---

## Kondisi Repo Saat Ini

### Backend (FastAPI + LangChain)
- `backend/app.py` - Chat AI menggunakan Ollama (llama3.2)
- Endpoint: `POST /query/`

### Frontend (React + Vite)
- 2 tab: "Filter of Standard" dan "Chat AI"
- Menggunakan: react, axios, html2canvas, jspdf, fontawesome, react-markdown

### Belum Ada:
- Koneksi ke NeuAPIX API
- Jupyter Notebook
- Script untuk narik report
- Tracking button click time

---

## Saran Pertanyaan Umum untuk Mas Tio

1. **Kredensial**: Apakah sudah ada akun/API key NeuAPIX yang bisa dipakai? (clientId, accessToken)
2. **Environment**: Pakai environment mana? (dev/staging/production) - Di Postman ada URL `api-staging.neuapix.com` dan `api.neuapix.com`
3. **Scope**: Apakah ketiga task ini saling berhubungan atau terpisah?
4. **Deadline**: Timeline untuk masing-masing task?
5. **Output yang diharapkan**: Bentuk deliverable-nya apa? (script, notebook, dashboard, report file?)
6. **Referensi**: Apakah ada contoh report atau output yang diharapkan?
