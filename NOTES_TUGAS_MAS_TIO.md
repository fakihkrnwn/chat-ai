# Catatan Tugas dari Mas Tio - NeuAPIX

## Ringkasan 3 Tugas

### 1. Narik Report di NeuAPIX Pakai API

**Apa itu NeuAPIX?**
- NeuAPIX adalah Messaging Platform milik Telin (PT Telkom Indonesia International)
- Mendukung pengiriman pesan via: **WhatsApp (WA)**, **SMS**, **Email**, **LINE**
- Base URL API: `https://api.neuapix.com`
- Dashboard: `https://dashboard.neuapix.com`

**Autentikasi:**
- Menggunakan **Bearer Token** (JWT)
- Header: `Authorization: Bearer {accessToken}`
- Token JWT berisi: `clientId`, `keyId`, `sessionId`, `userId`, `exp` (expiry)

**Endpoint yang tersedia di dokumentasi:**
| Kategori | Endpoint | Method | Deskripsi |
|----------|----------|--------|-----------|
| Media | `/message/media` | POST | Upload media |
| Media | `/message/media/{mediaId}` | GET | Get media by ID |
| Message | `/message` | POST | Kirim pesan (text, image, video, audio, document, button, list, template, location, product) |
| Template | `/message/template` | POST | Buat template |
| Template | `/message/template` | GET | **Search/List template** (dengan filter) |
| Template | `/message/template/{id}` | DELETE | Hapus template |

**Endpoint yang MUNGKIN untuk "narik report" (perlu dikonfirmasi ke mas Tio):**
- Di dokumentasi yang ada, **TIDAK ADA endpoint khusus "report"** yang eksplisit
- Kemungkinan besar report diambil dari **dashboard NeuAPIX** (`dashboard.neuapix.com`) yang mungkin punya API terpisah yang tidak ada di dokumentasi ini
- Atau bisa juga melalui **webhook callbacks** (section 6 di dokumentasi) yang mencatat:
  - Message Status: Sent, Delivered, Read, Failed, Undeliverable
  - Setiap status punya `timestamp`
- Template Search endpoint bisa digunakan untuk report template

**Yang perlu ditanyakan ke mas Tio:**
- Apakah ada endpoint report terpisah di dashboard NeuAPIX?
- Report apa yang perlu ditarik? (message delivery report? usage report? billing report?)
- Apakah data report diambil dari database langsung atau melalui API?
- Periode data yang dibutuhkan?

---

### 2. Button Click Time

**Konteks dari dokumentasi NeuAPIX:**

Di NeuAPIX, ada beberapa tipe pesan yang melibatkan **button**:
1. **Send Button** (section 4.14) - Kirim pesan dengan tombol reply
2. **Send Reply Button** (section 4.15) - Reply dengan tombol
3. **Send Template** - Template bisa punya button (Quick Reply, URL, Phone Number, OTP)

**Webhook terkait button click:**
- **Section 6.11** - Received Callback from Quick Reply Button
- **Section 6.13** - Received Answer to Reply Button
- **Section 6.14** - Received Message Triggered by Click to WhatsApp Ads

Setiap webhook callback ini mengandung `"timestamp": TIMESTAMP`.

**Kemungkinan maksud "Button Click Time":**
1. **Mengukur waktu antara pesan dikirim dan tombol diklik** oleh penerima
   - Kirim button message -> catat timestamp kirim
   - Terima webhook callback -> catat timestamp klik
   - Hitung selisih = "Button Click Time"
2. **Report kapan user mengklik tombol** di pesan WhatsApp
3. **Response time analysis** - berapa lama user merespons setelah menerima pesan

**Yang perlu ditanyakan ke mas Tio:**
- Apakah "button click time" = waktu antara kirim pesan dan klik tombol?
- Dari data apa? Webhook log? Database? API?
- Apakah ini untuk analisis/dashboard atau untuk report tertentu?

---

### 3. Token Jupyter Notebook

**Konteks:**

Token di NeuAPIX adalah JWT (JSON Web Token) yang digunakan untuk autentikasi API.

Contoh decoded JWT payload:
```json
{
  "clientId": "01HHE31WMPSVNR4FDWJKEFGZJ3",
  "exp": 1729613760,
  "iat": 1703252972,
  "keyId": "01HJ8WKMYBTBRM2CM6WKAGTGMX",
  "nbf": 1703252972,
  "sessionId": "api",
  "userId": "01HHE31WSMCBYS9GST0NWZBB4R"
}
```

**Kemungkinan maksud "Token Jupyter Notebook":**
1. **Membuat Jupyter Notebook untuk mengelola token** - generate, refresh, decode JWT token
2. **Notebook untuk menganalisis data yang ditarik dari API menggunakan token**
3. **Notebook yang berisi workflow lengkap**: authenticate -> pull data -> analyze

**Yang perlu ditanyakan ke mas Tio:**
- Apakah Jupyter Notebook digunakan untuk narik data via API?
- Atau untuk analisis data yang sudah ada?
- Token-nya sudah ada atau perlu generate sendiri?
- Environment-nya pakai apa? (JupyterHub perusahaan? local? Google Colab?)

---

## Postman Collection

File Postman Collection sudah tersedia di:
`uploads/https___dashboard.neuapix.comPostman_Collection.json`

**Variables yang digunakan:**
- `{{url_msg}}` -> kemungkinan `https://api.neuapix.com`
- `{{accessToken}}` -> JWT token untuk autentikasi

**Cara import ke Postman:**
1. Buka Postman
2. Import -> Upload File -> pilih file JSON
3. Set environment variables: `url_msg` dan `accessToken`

---

## Existing Codebase

Project ini sudah ada:
- **Frontend**: React + Vite (chat AI + filter standard)
- **Backend**: FastAPI + LangChain/Ollama (LLM chatbot)
- **Python env**: Python 3.11 virtual environment

---

## Daftar Pertanyaan untuk Mas Tio

### Prioritas Tinggi:
1. **Report apa yang perlu ditarik dari NeuAPIX?** (delivery report, usage report, billing?)
2. **Apakah ada endpoint API khusus untuk report** yang tidak ada di dokumentasi ini?
3. **Token API-nya sudah tersedia atau perlu register dulu?**
4. **"Button click time" itu maksudnya apa tepatnya?** Waktu respons user klik button?
5. **Jupyter Notebook itu untuk apa?** Narik data? Analisis? Atau keduanya?

### Prioritas Sedang:
6. Dashboard NeuAPIX login-nya pakai akun apa?
7. Data yang perlu ditarik untuk periode berapa lama?
8. Output report formatnya apa? (CSV, Excel, PDF, dashboard?)
9. Apakah ada sample data atau contoh report yang sudah ada?
10. Apakah ini satu kali jalan atau harus bisa dijadwalkan (scheduled/automated)?

### Prioritas Rendah:
11. Apakah perlu integrasi dengan project frontend/backend yang sudah ada?
12. Apakah ada rate limit di API NeuAPIX?
13. Environment Jupyter-nya dimana? (local, server perusahaan, cloud?)
