# Raso Pempek — Makanan Nusantara (Pengembangan UAS)

Website edukasi dan katalog simulasi untuk mengenal pempek khas Palembang. Pengembangan UAS mempertahankan fondasi project UTS berbasis HTML, CSS, dan JavaScript, lalu menambahkan halaman dan interaksi baru.

## Halaman
- `index.html` — beranda dan navigasi konten
- `tentang.html` — asal-usul, bahan utama, dan cara menikmati pempek
- `menu.html` — katalog, pencarian, filter kategori, dan tambah ke keranjang
- `resep.html` — bahan dan gambaran proses pembuatan pempek serta cuko
- `pesan.html` — checkout simulasi dan penyimpanan riwayat pesanan
- `admin.html` — pengelolaan produk dan daftar pesanan simulasi
- `pempek.html` — alamat lama yang diarahkan ke beranda

## Fitur interaktif
- Navigasi responsif untuk desktop dan ponsel
- Pencarian menu dan filter kategori
- Keranjang belanja dengan tambah/kurangi jumlah dan hapus produk
- Data keranjang tersimpan menggunakan `localStorage`
- Form checkout dengan ringkasan pesanan
- Panel admin demo untuk menambah dan menghapus produk serta melihat pesanan
- Data produk dan pesanan demo tersimpan di browser

## Cara menjalankan
Buka `index.html` di browser atau jalankan dengan ekstensi Live Server di Visual Studio Code.

## Catatan penting
Project ini merupakan frontend statis untuk pembelajaran. Checkout, admin, dan penyimpanan data masih berjalan di browser pengguna melalui localStorage. Belum ada server, database bersama, login admin, payment gateway, atau pengiriman pesanan ke toko sungguhan. Harga produk adalah data contoh dan dapat diubah dari panel admin pada browser yang sama.
