GRYSCALE.WSTRA — README
========================

STRUKTUR FOLDER
----------------
gryscale-wstra/
  index.html              <- halaman utama, buka langsung di browser
  assets/images/          <- SEMUA foto desain kaos taruh di sini
    BACA-DULU.txt         <- daftar nama file yang harus dipakai

GANTI FOTO
----------
Lihat assets/images/BACA-DULU.txt. Intinya: taruh file di folder itu
dengan nama yang sudah ditentukan (batch-001.jpg, archive-01.jpg, dst),
tidak perlu sentuh kode sama sekali.

KEAMANAN YANG SUDAH DIPASANG DI index.html
-------------------------------------------
- Content-Security-Policy: membatasi halaman cuma boleh memuat script/style
  dari domain sendiri + Google Fonts. Mencegah script asing disuntikkan.
- Referrer-Policy strict-origin-when-cross-origin: nggak bocorin URL
  lengkap ke situs lain waktu orang klik link keluar.
- X-Content-Type-Options nosniff: browser nggak menebak-nebak tipe file.
- Semua link keluar (Instagram, WhatsApp) pakai rel="noopener noreferrer"
  supaya tab yang baru dibuka nggak bisa balik "pegang" halaman asal
  (celah tabnabbing).
- Tidak ada form input maupun script pihak ketiga selain Google Fonts,
  jadi permukaan serangan (XSS, dsb.) sangat kecil.

PENTING soal hosting (di luar file ini):
Meta tag di atas cuma proteksi level browser. Kalau nanti kamu upload
ke hosting (Netlify, Vercel, GitHub Pages, cPanel, dll), tambahkan juga
HTTP response header di sisi server untuk proteksi penuh:
  - Strict-Transport-Security (paksa HTTPS)
  - X-Frame-Options: DENY (anti clickjacking)
Cara pasangnya beda-beda tiap hosting — kalau kamu kasih tau platform
hosting yang dipakai, aku bisa buatkan file konfigurasinya sekalian.

HOSTING DI GITHUB PAGES
------------------------
1. Buat repository baru di GitHub (boleh public; kalau mau private,
   butuh akun GitHub Pro/Team/Enterprise).
2. Push SEMUA isi folder ini (index.html, README.txt, assets/, .nojekyll)
   ke root branch "main". .nojekyll WAJIB ikut ter-upload — dia file
   kosong yang bikin GitHub nggak memproses folder lewat Jekyll
   (kalau nggak ada, ada risiko folder/file tertentu diperlakukan aneh).
3. Buka repo di GitHub -> Settings -> Pages.
4. Di "Build and deployment" -> Source: pilih "Deploy from a branch".
   Branch: main, folder: / (root). Klik Save.
5. Tunggu 1-2 menit, GitHub kasih link:
   https://<username-kamu>.github.io/<nama-repo>/
6. Pastikan opsi "Enforce HTTPS" di halaman Settings -> Pages tercentang
   (biasanya otomatis aktif setelah domain ke-generate).

CATATAN soal GitHub Pages:
- GitHub Pages TIDAK mendukung custom HTTP response header (tidak ada
  file _headers atau vercel.json seperti di Netlify/Vercel). Jadi header
  seperti X-Frame-Options nggak bisa ditambahkan di layer ini.
- Tapi GitHub Pages otomatis paksa HTTPS + HSTS di domain *.github.io,
  jadi koneksinya tetap terenkripsi secara default.
- Semua proteksi lewat meta tag (CSP, Referrer-Policy, nosniff) di
  index.html tetap berlaku penuh karena itu bukan tanggung jawab server.
- Kalau nanti pakai custom domain (bukan *.github.io), tetap centang
  "Enforce HTTPS" biar sertifikatnya otomatis di-generate GitHub.
