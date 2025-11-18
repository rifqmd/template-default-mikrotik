# Template Default MikroTik - RB952Ui (hAP ac lite)

## Deskripsi

Template ini adalah set file HTML/CSS/JS/XML default yang diambil dari perangkat MikroTik berikut:

- model: `RB952Ui`
- version: `6.49.10 (long-term)`
- factory-software: `6.44.5`
- board-name: `hAP ac lite`
- platform: `MikroTik`

File ini umumnya digunakan sebagai web template untuk layanan HotSpot / captive-portal pada RouterOS. Anda bisa menyesuaikan tampilan, teks, dan logo sesuai kebutuhan jaringan Anda.

## Isi Paket

Berikut file dan struktur direktori yang ada di template ini:

- `alogin.html`
- `error.html`
- `login.html`
- `logout.html`
- `rlogin.html`
- `status.html`
- `redirect.html`
- `radvert.html`
- `md5.js`
- `readme.md` (file ini)
- `css/`
  - `style.css`
- `img/` (asset gambar/logo)
- `xml/` (versi XML dari halaman: `alogin.html`, `error.html`, `flogout.html`, `login.html`, `logout.html`, `rlogin.html`, dan `WISPAccessGatewayParam.xsd`)

## Tujuan & Kegunaan

- Menyediakan tampilan login HotSpot/captive-portal siap pakai.
- Menjadi basis kustomisasi cepat untuk branding (logo, warna, teks, instruksi).
- Kompatibel dengan RouterOS seri hAP ac lite dan mayoritas RouterOS 6.x (dengan catatan: perbedaan minor antara versi firmware dapat memengaruhi perilaku JS atau parameter yang tersedia).

## Kompatibilitas

- Template ini diambil dari RouterOS versi `6.49.10 (long-term)` dengan factory-software `6.44.5`.
- Direkomendasikan diuji terlebih dahulu pada perangkat yang sama atau versi RouterOS 6.x yang kompatibel.

## Instalasi / Deploy

Cara paling mudah mengunggah file ke router MikroTik:

- Menggunakan Winbox: buka menu `Files` dan drag-and-drop seluruh folder/file dari template ke ruang file router.
- Menggunakan FTP/SCP: upload file ke akar filesystem router (biasanya `/`) atau ke direktori yang sesuai.

Contoh perintah `scp` (ganti `<user>` dan `<router-ip>` sesuai lingkungan Anda):

```bash
scp -r ./ path/to/template/* <user>@<router-ip>:/
```

Setelah file diupload:

- Jika Anda menggunakan HotSpot profile dengan direktori HTML khusus, pastikan file berada di lokasi yang dibaca HotSpot (biasanya root filesystem router atau folder HTML yang ditunjuk oleh profile).
- Restart layanan HotSpot jika diperlukan, atau reload konfigurasi HotSpot via Winbox / WebFig.

## Kustomisasi Cepat

- Ganti logo dan gambar di `img/` sesuai branding.
- Edit `css/style.css` untuk mengubah warna, font, dan layout.
- Ubah teks pada `login.html`, `rlogin.html`, `error.html`, dan `status.html` untuk menyesuaikan pesan kepada pengguna.
- Jika menggunakan otentikasi khusus, sesuaikan `md5.js` atau mekanisme JS lainnya dengan hati-hati.

## Catatan Penting

- Backup file default router sebelum mengganti jika Anda ingin kembali ke konfigurasi pabrik.
- Hati-hati dengan perizinan dan path; pastikan referensi ke `css/` dan `img/` tetap valid setelah dipindahkan.
- Perbedaan minor di RouterOS dapat membuat beberapa parameter HotSpot (seperti variabel template atau path) berbeda. Jika halaman tidak tampil, periksa logs dan console browser untuk error JS atau path yang tidak ditemukan.

## Troubleshooting singkat

- Halaman tampil tanpa style: periksa apakah `css/style.css` diupload dan path relatif benar.
- Gambar tidak muncul: cek nama file sensitif terhadap huruf besar/kecil dan pastikan file ada di `img/`.
- Form login tidak merespons: buka Developer Console browser untuk melihat error JS atau request yang gagal.

## Kontak & Lisensi

Gunakan file ini sesuai kebutuhan internal. Jika Anda memerlukan penyesuaian lebih lanjut, tambahkan detail kontak/versi di sini.

## Riwayat / Changelog

- 2025-11-18: README dibuat/diupdate berdasarkan template dari perangkat `RB952Ui` (RouterOS `6.49.10`).

## Langkah Selanjutnya

- Uji template pada perangkat tujuan, periksa kesesuaian versi RouterOS.
- Jika ingin, saya bisa membantu membuat versi yang di-minify/dioptimalkan, atau menyesuaikan tampilan (warna/logo/teks). Tuliskan preferensi Anda.
