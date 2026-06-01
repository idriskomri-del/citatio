# Citatio — Versi Publik (siap deploy)

Folder ini sudah berisi semua yang dibutuhkan. Struktur:

    citatio-publik/
    ├── index.html        ← halaman aplikasi
    ├── README-DEPLOY.md  ← file ini
    └── api/
        └── cite.js       ← serverless function (menyembunyikan API key)

JANGAN ubah struktur folder. File cite.js HARUS berada di dalam folder "api".

================================================
LANGKAH DEPLOY KE VERCEL (gratis)
================================================

1. SIAPKAN API KEY GEMINI
   - Buka: https://aistudio.google.com/app/apikey
   - Login Google (gratis, tanpa kartu kredit)
   - Klik "Create API key", salin dan simpan sementara.

2. UNGGAH FOLDER INI KE GITHUB
   - Buka https://github.com, buat akun (gratis) jika belum punya.
   - Klik "New repository", beri nama (mis. "citatio"), klik Create.
   - Di halaman repo baru, klik "uploading an existing file".
   - Seret SELURUH ISI folder ini (index.html, README, dan folder api)
     ke area unggah. Pastikan folder "api" ikut terunggah.
   - Klik "Commit changes".

3. HUBUNGKAN KE VERCEL
   - Buka https://vercel.com, klik "Sign up", pilih "Continue with GitHub".
   - Klik "Add New" → "Project".
   - Pilih repo "citatio" yang tadi → klik "Import".

4. MASUKKAN API KEY (langkah paling penting)
   - Sebelum klik Deploy, buka bagian "Environment Variables".
   - Tambahkan:
       Name  : GEMINI_API_KEY
       Value : (tempel API key Gemini kamu)
   - Klik "Add".

5. DEPLOY
   - Klik tombol "Deploy". Tunggu ~1 menit.
   - Aplikasi online di alamat seperti: https://citatio.vercel.app
   - Bagikan alamat itu ke siapa pun. Mereka tidak perlu API key —
     key kamu tersembunyi aman di server Vercel.

================================================
CATATAN
================================================
- Kuota gratis Gemini ~250–1.500 permintaan/hari. Kalau habis, pengguna
  dapat pesan "coba lagi besok". Cukup untuk pemakaian satu kelas.
- Di tier gratis, Google boleh memakai teks yang dikirim untuk melatih
  model. Untuk sitasi publik ini tidak masalah; jangan untuk data rahasia.
- AI tidak 100% sempurna — hasil tetap perlu dicek dengan pedoman resmi.
- Mengubah aplikasi nanti: cukup edit file di GitHub, Vercel otomatis
  memperbarui situs.
