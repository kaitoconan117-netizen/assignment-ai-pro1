# ASSIGNMENT AI PRO v1.0

Aplikasi web Node.js + Express + OpenAI API. Menyokong penjanaan draf assignment, muat naik PDF/DOCX/TXT (ekstrak teks di server), dan eksport DOCX/PDF.

## Keperluan
- Node.js 20+
- Akaun OpenAI API dengan billing/credits yang sesuai
- OpenAI API key

## Jalankan secara lokal
1. Ekstrak ZIP ini.
2. Buka terminal dalam folder projek.
3. Jalankan `npm install`.
4. Salin `.env.example` kepada `.env`.
5. Isi `OPENAI_API_KEY` dalam `.env`. Jangan kongsi atau commit fail `.env`.
6. Jalankan `npm start`.
7. Buka `http://localhost:3000`.

## Deploy online dengan Render
1. Buat repository GitHub baharu dan upload semua fail projek (kecuali `.env` dan `node_modules`).
2. Log masuk ke Render dan pilih **New + → Web Service**.
3. Sambungkan repository GitHub tersebut.
4. Tetapkan:
   - Runtime: Node
   - Build command: `npm install`
   - Start command: `npm start`
   - Health check path: `/api/health`
5. Di bahagian Environment, tambah:
   - `OPENAI_API_KEY` = API key OpenAI anda (Secret)
   - `OPENAI_MODEL` = `gpt-4.1-mini`
   - `MAX_UPLOAD_MB` = `12`
6. Deploy. Render akan memberikan URL `https://...onrender.com`.
7. Buka URL itu dan cuba jana tugasan.

`render.yaml` disertakan sebagai konfigurasi pilihan. Anda masih perlu memasukkan secret API key dalam dashboard hosting.

## Keselamatan dan had
- API key hanya berada pada backend, bukan browser.
- Endpoint dijaga rate limit asas dan had saiz fail.
- Upload diproses dalam memori dan tidak disimpan sebagai fail kekal.
- Untuk penggunaan awam/komersial, tambah login, kuota pengguna, billing controls, logging yang menjaga privasi, antivirus scanning, dan storage polisi-retention sebelum pelancaran.
- Tetapkan had perbelanjaan dan usage limits pada akaun OpenAI.
- Jangan muat naik dokumen yang mengandungi data peribadi/sulit tanpa kebenaran.
- AI boleh tersilap. Semak fakta, petikan, hadis, ayat dan butiran bibliografi sebelum digunakan.

## Nota
Versi ini menghasilkan draf berdasarkan teks dokumen yang diekstrak. Ia tidak menjalankan carian web akademik secara automatik dan tidak menjamin sumber yang dicadangkan wujud. Rujukan yang tidak dapat dipastikan ditandakan untuk pengesahan.
