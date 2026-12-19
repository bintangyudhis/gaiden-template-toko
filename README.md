# Gaiden Template Toko

Galeri lima template toko berupa HTML statis dan Tailwind CSS. Kategori
ketiga proyek Gaiden Template, setelah company profile dan coffee shop.
Semua toko, produk, harga, foto, dan alamat di dalamnya contoh fiktif dan
wajib diganti sebelum dipakai publik.

## Isi repo

- `index.html` galeri indeks lima template.
- `template-01/index.html` Rumah Anyam, toko barang rumah handmade. Nav,
  hero, kategori, produk unggulan dengan harga, cara belanja, keranjang dan
  checkout contoh yang jalan di memori halaman, tentang pengrajin, FAQ,
  footer. Mengikuti struktur referensi terpilih.
- `template-02/index.html` Toko Laris Sembako, kelontong dan sembako.
  Daftar harga satuan, keunggulan, cara pesan dan paket mingguan, FAQ,
  kontak.
- `template-03/index.html` Sandang Lokal, fashion lokal. Koleksi dengan
  pilihan ukuran, keunggulan, panduan ukuran dan tukar, FAQ, kontak.
- `template-04/index.html` Sinar Elektronik, elektronik dan servis.
  Katalog dengan spesifikasi ringkas dan garansi, cicilan contoh, FAQ,
  kontak.
- `template-05/index.html` Daun dan Pot, tanaman dan hobi. Katalog tanaman
  dan perlengkapan, kartu perawatan, pengiriman tanaman, FAQ, kontak.

## Cara kerja bisnis toko

Template ini etalase, bukan mesin kasir. Alur bisnis toko yang ditopang
halaman ini: pengunjung melihat katalog dan harga, bertanya stok atau
memesan lewat formulir dan kontak, toko mengonfirmasi stok dan total
termasuk ongkos kirim, pembeli membayar, toko mengemas dan mengirim atau
pembeli mengambil di toko, lalu garansi, tukar, atau retur mengikuti
ketentuan yang Anda tulis di bagian FAQ. Template-01 menambah simulasi
keranjang supaya pengunjung bisa menjumlah produk sebelum menghubungi toko.
Tidak ada stok, pesanan, atau pembayaran yang benar-benar diproses halaman
ini. Untuk transaksi sungguhan Anda butuh layanan checkout atau payment
gateway dan pencatatan stok sendiri.

## Cara kerja website

Setiap template satu berkas HTML mandiri. Tailwind dimuat dari CDN
`https://cdn.tailwindcss.com`, warna dan font diatur di blok
`tailwind.config` pada tiap berkas. JavaScript kecil di akhir berkas hanya
menjalankan animasi muncul yang menghormati prefers-reduced-motion,
keranjang contoh template-01 di memori halaman, dan penahan formulir contoh
supaya tidak mengirim apa pun. Tanpa JavaScript isi tetap terbaca. Foto
contoh dari picsum.photos dengan teks alt, wajib diganti foto produk Anda.

## Instalasi dan menjalankan

Tidak ada proses build. Unduh atau clone repo ini, lalu buka `index.html`
di peramban, atau sajikan foldernya dengan server statis apa pun, misalnya
`python3 -m http.server 8000` lalu buka `http://localhost:8000`. Untuk
memakai satu template saja, salin folder `template-0X` ke hosting statis
Anda dan jadikan `index.html` di dalamnya halaman utama.

## Kustomisasi

1. Ganti nama toko, tagline, dan judul halaman pada tag title dan header.
2. Ganti produk, harga, dan catatan stok pada kartu katalog. Harga yang
   tampil adalah teks, khusus template-01 harga keranjang dibaca dari
   atribut `data-harga` dalam rupiah tanpa titik, jadi samakan keduanya.
3. Ganti foto picsum dengan foto produk Anda dan perbarui teks alt.
4. Ganti alamat, jam buka, telepon, dan jawaban FAQ dengan ketentuan toko
   Anda yang sebenarnya, terutama garansi, tukar, dan retur.
5. Ubah warna pada `tailwind.config` tiap berkas: ink, paper, accent,
   muted. Periksa kontras teks terhadap latarnya sesudah mengganti warna.
6. Hapus banner template contoh di bagian atas halaman setelah semua data
   fiktif terganti.

## Menghubungkan formulir dan checkout ke layanan lain

Formulir bertanda `data-contoh` sengaja tidak mengirim apa pun. Pilihan
menghubungkannya, dari yang paling sederhana:

- Formulir pesan dan pesanan: Formspree, Netlify Forms, atau Google Forms.
  Ganti atribut form menjadi action dan method layanan itu, lalu hapus
  penahan JavaScript untuk formulir tersebut.
- Pesanan lewat WhatsApp: ganti tombol kirim menjadi tautan
  `https://wa.me/62NOMOR?text=` dengan isi pesanan yang dirakit dari
  keranjang. Nomor harus nomor bisnis Anda sendiri.
- Checkout dan pembayaran sungguhan: payment gateway Indonesia seperti
  Midtrans atau Xendit membutuhkan server atau fungsi serverless untuk
  membuat transaksi dan menerima notifikasi pembayaran. Halaman statis ini
  tidak bisa dan tidak boleh menyimpan kunci rahasia gateway. Keranjang
  contoh template-01 adalah titik awal tampilan, bukan pengganti checkout
  gateway.
- Katalog dan stok: bila produk sering berubah, pindahkan daftar produk ke
  berkas JSON atau CMS headless lalu render dengan JavaScript, atau pakai
  platform toko siap pakai dan jadikan halaman ini etalase yang menaut ke
  sana.

## Dependensi dan versi

- Tailwind CSS lewat CDN play `https://cdn.tailwindcss.com` (versi 3.x yang
  disajikan CDN tersebut). Untuk produksi serius, pertimbangkan Tailwind
  CLI versi tetap supaya tidak bergantung pada CDN dan kelas yang tidak
  terpakai bisa dibuang.
- Foto contoh picsum.photos, hanya placeholder.
- Tidak ada dependensi lain, tidak ada package.json, tidak ada build.

## Kredit referensi

Struktur template-01 mengikuti referensi open source
empeeryal/freeframe-templates folder market
(https://github.com/empeeryal/freeframe-templates), lisensi MIT,
diverifikasi live 18 dan 19 Desember 2026. Kode, teks, nama, produk, dan
foto di repo ini ditulis sendiri, bukan salinan referensi. Template 02
sampai 05 varian gaya yang dibangun dengan pola yang sama.

## Lisensi

MIT, lihat berkas LICENSE.
