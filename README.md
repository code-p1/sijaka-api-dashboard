# SIJAKA API Dashboard

Satu file `index.html` statis yang menampilkan **semua hasil API baca-saja SIJAKA** (`/api/v1`, 11 endpoint GET) dengan tampilan modern dan responsif. Siap di-hosting di GitHub Pages — tanpa build, tanpa dependensi.

## Yang ditampilkan

| Bagian | Endpoint |
|---|---|
| Status API | `GET /api/v1/health` |
| Kegiatan Hari Ini (linimasa) | `GET /api/v1/events/today` |
| Semua Kegiatan (+ klik untuk detail) | `GET /api/v1/events`, `GET /api/v1/events/{id}` |
| Surat Masuk (+ klik untuk detail) | `GET /api/v1/invitations`, `GET /api/v1/invitations/{id}` |
| Rekap Bulanan + Teks Rekap Harian | `GET /api/v1/recap`, `GET /api/v1/recap/daily-text` |
| Agenda Mingguan | `GET /api/v1/agenda/weekly` |
| Data Master | `GET /api/v1/master` |
| Pencarian Arsip | `GET /api/v1/search` |
| Penjelajah Endpoint (JSON lengkap + status HTTP) | ke-11 endpoint di atas |

## Cara hosting di GitHub Pages

1. Buat repository baru di GitHub, misalnya `sijaka-api-dashboard`.
2. Unggah file `index.html` ini (dan `README.md`) ke branch `main`.
3. Buka **Settings → Pages**, pilih *Deploy from a branch*, branch `main`, folder `/ (root)`, lalu Save.
4. Tunggu ±1 menit, halaman live di `https://<username>.github.io/sijaka-api-dashboard/`.

## Cara memakai

1. Buka halaman dashboard.
2. Isi **Alamat API** = alamat server SIJAKA (contoh `https://sijaka.contoh.go.id` — tanpa `/api/v1` di belakangnya; kalau terlanjur ditulis, halaman ini memotongnya otomatis).
3. Isi **Kunci API** dari tab **Master** di aplikasi SIJAKA.
4. Tekan **Muat Semua Data API**. Tanggal acuan & bulan rekap bisa diganti sebelum memuat.
5. Belum ada server? Tekan **Lihat Mode Demo** (atau tambahkan `?demo=1` di URL) untuk melihat contoh tampilannya. Alamat API juga bisa diisi lewat URL: `?api=https://sijaka.contoh.go.id`.

## Keamanan

- **Jangan pernah** menulis kunci API di dalam `index.html` atau mengunggahnya ke GitHub.
- Kunci hanya diketik di halaman dan dikirim sebagai header `X-API-Key` ke server SIJAKA Anda.
- Opsi "Ingat di browser ini" menyimpan alamat + kunci di `localStorage` perangkat itu saja. Jangan aktifkan di komputer bersama.
- Halaman ini hanya melakukan `GET` — tidak bisa menginput, mengubah, atau menghapus data.

## Syarat di sisi server SIJAKA

- API harus bisa diakses publik lewat HTTPS.
- CORS harus mengizinkan origin GitHub Pages Anda (mis. `https://<username>.github.io`) dan header `X-API-Key`.

> Catatan: prototipe SIJAKA di Muse saat ini belum membuka alamat HTTP publik, jadi dashboard ini baru bisa mengambil data asli setelah SIJAKA di-hosting di server sendiri. Sampai saat itu, Mode Demo menampilkan contoh tampilannya.

## Mode Snapshot — tanpa alamat API (dari prototipe Muse)

Halaman GitHub **tidak bisa memanggil prototipe Muse secara langsung** (prototipe tidak membuka alamat HTTP publik). Jalan keluarnya adalah snapshot:

1. Ekspor data SIJAKA menjadi berkas `data.json` dengan format:

   ```json
   {
     "generatedAt": "2026-12-14T10:50:00+07:00",
     "endpoints": {
       "health":      { "data": { "status": "ok" } },
       "today":       { "data": [ ] },
       "events":      { "data": [ ] },
       "invitations": { "data": [ ] },
       "recap":       { "data": { } },
       "dailyText":   { "data": { "text": "..." } },
       "weekly":      { "data": { "text": "..." } },
       "master":      { "data": { } },
       "search":      { "data": [ ] }
     }
   }
   ```

2. Letakkan `data.json` di folder yang sama dengan `index.html` di repository GitHub.
3. Halaman akan memuatnya **otomatis** — tanpa mengisi alamat API dan tanpa kunci — dan menampilkan keterangan waktu ekspornya.

Catatan: snapshot adalah potret data pada waktu ekspor, bukan data live. Untuk memperbarui, ganti `data.json` dengan ekspor yang lebih baru. Periksa isi `data.json` sebelum mengunggah ke repository publik — jangan sertakan data sensitif (mis. tautan/kode sandi rapat, nomor telepon, NIP).
