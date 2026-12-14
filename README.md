# SIJAKA Dashboard — Mode Snapshot

Dashboard jadwal Kecamatan Soreang yang di-hosting di GitHub Pages:
**https://code-p1.github.io/sijaka-api-dashboard/**

Halaman ini **hanya mode snapshot**: `index.html` membaca berkas `data.json`
di folder yang sama. Tidak ada alamat API yang perlu diisi, tidak ada kunci
API, dan tidak ada mode demo.

## Cakupan data (jendela bergeser)

- **Kegiatan**: bulan berjalan + bulan berikutnya
  (snapshot 14 Desember 2026: Desember 2026 – Januari 2027).
- **Surat masuk**: surat terkonfirmasi terbaru, maksimal 100.
- **Rekap**: bulan berjalan; teks harian dan agenda mingguan mengikuti
  tanggal snapshot.
- Snapshot diperbarui terjadwal setiap **hari kerja pukul 06.30 dan
  16.00 WIB**, dan hanya diunggah bila isinya berubah atau harinya
  berganti. Cakupan yang berlaku tercatat di field `coverage` pada
  `data.json` dan ditampilkan di kartu snapshot pada halaman.

## Isi snapshot

| Bagian | Isi `data.json` |
|---|---|
| Kegiatan Hari Ini | `today` |
| Agenda Mingguan | `weekly` |
| Semua Kegiatan | `events` |
| Surat Masuk | `invitations` |
| Rekap Bulanan + Teks Rekap Harian | `recap`, `dailyText` |
| Data Master & Pencarian Arsip | `master`, `search` (pencarian berjalan lokal) |
| Penjelajah Data JSON | seluruh bagian di atas, apa adanya |

Format `data.json`:

```json
{
  "generatedAt": "2026-12-14T18:37:00+07:00",
  "coverage": { "eventsFrom": "2026-12-01", "eventsTo": "2027-01-31" },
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

## Memperbarui data

Snapshot adalah potret data SIJAKA pada waktu ekspor (ditampilkan di halaman).
Untuk memperbarui, ganti `data.json` dengan ekspor yang lebih baru lalu unggah
ulang ke repository ini. Periksa isi `data.json` sebelum mengunggah ke
repository publik — jangan sertakan data sensitif (tautan/kode sandi rapat,
nomor telepon, NIP, nama berkas surat).

## Hosting

GitHub Pages: **Settings → Pages → Deploy from a branch → `main` → `/ (root)`**.
