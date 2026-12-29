# Cari Jurnal Akses Terbuka

Pencarian artikel jurnal akses terbuka, dari Indonesia dan luar negeri, memakai [API DOAJ](https://doaj.org/api/v4/docs). Tanpa server atau proses build.

## Fitur
- Hanya artikel dari jurnal akses terbuka yang terdaftar di DOAJ
- Pilihan asal jurnal: semua, Indonesia, atau luar negeri (negara penerbit)
- Filter tahun, urut relevansi atau terbaru
- Abstrak, sitasi APA (periksa lagi sebelum dipakai), simpan artikel

## Tanya jurnal
Jawaban otomatis disusun Gemini dari maksimal 8 abstrak. Setiap pengguna memasukkan API key sendiri dari [Google AI Studio](https://aistudio.google.com/apikey). Pencarian biasa tetap bisa dipakai tanpa key.

**Jangan pernah menaruh API key di kode atau repository.**

## Batasan
- Jurnal yang tidak terdaftar di DOAJ tidak muncul.
- Maksimal 1.000 hasil per pencarian.

## Menjalankan
Buka `index.html` di browser. Untuk online: Settings → Pages → *Deploy from a branch* → `main` / `(root)`.
