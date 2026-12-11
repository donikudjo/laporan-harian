# Laporan Harian

Form laporan harian untuk koordinator dan admin studio. Admin mengisi form, lalu laporan dikirim sebagai PDF lewat WhatsApp.

## Isi form

- Identitas: nama koordinator/admin, tanggal, platform yang dipegang (bisa lebih dari satu)
- Timeline tugas hari ini (checklist)
- Angka per platform: Chat & Lead, Status Order, Order Berjalan, Earning
  - VGen: VGen, PayPal, Discord ($) dan BCA (Rp)
  - Etsy, Fiverr, Upwork, Lain-lain: Balance available (dihitung) dan Nilai active order (tidak dihitung)
- Total Earned otomatis dalam USD dan Rupiah (kurs bisa diubah, default 17.000)
- Freelance (jenis, qty, nominal) dengan total otomatis
- Kendala teknis dan non-teknis
- Catatan kegiatan harian

Isian tersimpan otomatis di perangkat masing-masing sampai dikosongkan.

## Tombol hasil

- **Kirim PDF ke WhatsApp**: membuat PDF lalu membuka menu Bagikan iPad/HP. Pilih WhatsApp, lalu grup atau orang tujuan.
- **Unduh PDF**: menyimpan PDF ke perangkat.

## Mengubah daftar nama atau platform

Buka `index.html`, cari dua baris ini di bagian `<script>`:

```js
const NAMES = ['Dimas','Kresna', ...];
const PLATFORMS = ['VGen','Etsy','Fiverr','Upwork','Lain-lain'];
```

Tambah atau hapus nama di dalam tanda kutip, simpan, lalu commit.

## Online-kan gratis dengan GitHub Pages

1. Buat repo baru di GitHub, misalnya `laporan-harian`.
2. Upload `index.html` dan `README.md` (Add file › Upload files › Commit).
3. Buka Settings › Pages. Di "Branch" pilih `main` dan folder `/ (root)`, lalu Save.
4. Tunggu 1–2 menit. Link-nya muncul di halaman itu, bentuknya `https://<username>.github.io/laporan-harian/`.
5. Kirim link itu ke para admin. Mereka bisa menambahkannya ke layar utama lewat Safari › Bagikan › Tambahkan ke Layar Utama.

Halaman butuh internet saat dibuka, karena pembuat PDF (html2pdf.js) dan font dimuat dari CDN.
