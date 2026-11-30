# Design system Lapo Doli

Satu aturan untuk sisi pembeli dan admin. Semua nilai ada di `style.css` sebagai token di blok "design system" paling bawah. Kalau menambah tampilan baru, pakai token ini, jangan menulis angka sendiri.

## Prinsip

1. **Sederhana dulu.** Satu halaman, satu tugas. Hapus teks dan hiasan yang tidak membantu.
2. **Hangat, bukan hitam.** Light mode saja. Latar putih, krem hangat untuk header pembeli dan sidebar admin, aksen merah bata.
3. **Ringkas.** Tidak ada ruang kosong besar. Satu baris untuk satu hal.
4. **Konsisten.** Hal yang sama selalu terlihat sama di pembeli dan admin.

## Warna

| Peran | Token | Nilai |
|---|---|---|
| Aksen (tombol, tautan, ikon aksi) | `--accent` | `#a64a3d` |
| Aksen kuat (bar bawah, pil aktif) | `--hero` | `#8e4c43` |
| Teks utama | `--text-primary` | `#3b2c27` |
| Teks sekunder | `--text-secondary` | `#6c5d53` |
| Latar halaman | `--bg` | `#ffffff` |
| Latar lembut (kartu info, baris tanggal) | `--soft` | `#f4f2ee` |
| Krem header pembeli dan sidebar admin | `--side-bg` | `#f7efe5` |
| Garis | `--line` | `#e6e2da` |

Aturan: jangan memakai hitam murni. Teks paling gelap adalah `--text-primary`. Status: hijau untuk lunas, amber untuk menunggu, merah bata untuk bahaya.

## Huruf

Satu keluarga: **Figtree**. Hanya tiga bobot: 400 (isi), 600 (label, dan judul di sisi pembeli), 700 (judul di admin dan angka penting seperti harga dan total). Judul pembeli sengaja sedikit lebih ringan (token `--fw-head-shop`) supaya tampilan terasa lembut. Nomor pesanan dan nomor rekening memakai `--mono`.

| Peran | Token | Ukuran / tinggi baris | Bobot | Dipakai untuk |
|---|---|---|---|---|
| Judul halaman | `--t-page` | 17 / 24 | 700 | Judul di header ringkas ("Isi data", "Bayar"), judul halaman admin |
| Judul besar | `--t-title` | 20 / 28 | 700 | Judul halaman Bantuan, layar kosong atau galat |
| Judul bagian (H2) | `--t-h2` | 16 / 24 | 700 | Judul kartu (Pesanan, Cara terima), "Menu untuk ...", judul panel admin |
| Judul item (H3) | `--t-h3` | 15 / 22 | 700 | Nama menu, judul sub-bagian |
| Label | `--t-label` | 14 / 20 | 600 | Label isian, label kelompok, tanggal kirim |
| Isi | `--t-body` | 16 / 24 (HP 17 / 26) | 400 | Teks biasa |
| Isi kecil | `--t-small` | 14 / 20 | 400 | Keterangan, deskripsi |
| Catatan kaki | `--t-cap` | 12 / 16 | 400 | Petunjuk, kesalahan isian, lencana |

Aturan judul:
- Hanya satu `h1` per tampilan, dan di sisi pembeli disembunyikan secara visual (`sr-only`). Judul yang terlihat memakai H2.
- Jangan melompati tingkat (H2 lalu H4).
- Huruf kapital semua tidak dipakai. Gunakan kalimat biasa.
- Jangan mewarnai satu kata di dalam judul. Warna aksen hanya untuk tautan dan tindakan.
- Judul tidak diberi ikon di sebelah kanannya. Ikon di sebelah kiri hanya di kartu bagian (ubin ikon 44px).
- Maksimal satu baris judul. Kalau terlalu panjang, persingkat teksnya.

## Jarak

Kelipatan 4px. Hanya pakai token ini.

| Token | px | Dipakai untuk |
|---|---|---|
| `--sp-1` | 4 | Celah teks dengan keterangan di bawahnya |
| `--sp-2` | 8 | Celah ikon dengan teks, antar baris daftar rapat |
| `--sp-3` | 12 | Celah antar kartu (pembeli dan admin), padding kartu padat, jarak judul ke isi |
| `--sp-4` | 16 | Padding kartu, tepi halaman |
| `--sp-5` | 20 | Celah antar bagian di dalam kartu besar |
| `--sp-6` | 24 | Celah antar bagian halaman |
| `--sp-8` | 32 | Jarak sebelum bagian baru yang berdiri sendiri |
| `--sp-10` | 40 | Ruang bawah halaman |

Aturan:
- **Tepi halaman:** 16px, 14px di lebar di bawah 400px. Semua kartu, pil, dan judul sejajar di tepi yang sama.
- **Kartu:** padding 16px (padat 12px 14px), radius 16px, garis `--line`, bayangan rendah. Judul kartu berjarak 12px dari isinya.
- **Celah antar kartu:** 12px, sama di pembeli dan admin.
- **Judul bagian ke isi:** 8 sampai 12px. **Isi ke judul berikutnya:** 24px.
- **Baris daftar:** padding atas bawah 12px, dipisah garis tipis, bukan kartu baru.
- **Area ketuk minimum 44px** untuk semua tombol. Ukuran tampilan boleh lebih kecil (tombol jumlah 32px) asal area ketuknya diperluas.

Radius: `--r-sm` 8 (isian kecil), `--r-md` 12 (baris info), `--r-lg` 16 (kartu), 999 (pil dan tombol utama).

## Ikon

Gaya: garis (outline), sudut bulat, tebal 1.8, warna mengikuti teks (`currentColor`). Semua ikon ada di sprite di `index.html` dan dipakai dengan `ic("nama")`. Ikon baru harus digambar di kotak 24x24 dengan gaya yang sama.

| Ukuran | Token | Dipakai untuk |
|---|---|---|
| 16 | `--ic-sm` | Di dalam teks 14px atau lebih kecil: lencana, pil tanggal, tautan teks, info kecil |
| 20 | `--ic-md` | Bawaan. Di dalam tombol, daftar, bar, tombol melayang |
| 24 | `--ic-lg` | Tombol ikon di header (kembali, bantuan), ikon di ubin kartu |

Aturan:
- Hanya tiga ukuran. Tidak ada 14, 17, 18, atau 22.
- Ikon sebagai tombol berukuran area ketuk 44px dan wajib punya `aria-label`. Ikon dekoratif memakai `aria-hidden="true"`.
- Warna: `--icon-default` (sekunder) untuk ikon informasi, `--accent` untuk ikon tindakan, putih di atas tombol berisi.
- Jangan pakai emoji sebagai ikon antarmuka. Emoji hanya sebagai cadangan foto menu.
- Ikon tidak berdiri sendiri tanpa teks kecuali sudah umum: kembali, bantuan, bagikan, tutup, salin.

## Komponen inti

- **Tombol utama:** isi `--accent`, teks putih, pil (999px), tinggi 44px. Satu per layar.
- **Tombol garis:** garis `--accent`, teks `--accent`, tinggi 40 sampai 44px. Untuk tindakan kedua ("Tambah menu", "Ubah").
- **Tombol teks:** tanpa garis, bergaris bawah. Untuk tindakan ringan ("Batalkan pesanan").
- **Pil tanggal:** satu baris, tinggi 40px. Aktif: isi `--hero` dan centang.
- **Lencana status:** pil kecil, titik berwarna, teks 12 sampai 14px.
- **Baris tanggal kirim:** latar `--soft`, radius 12px, ikon kalender 20px.
- **Lembar pilihan (sheet):** naik dari bawah, sudut atas 16px, judul H2, tombol utama di dasar.
- **Header pembeli:** beranda memakai header penuh (logo, nama, bantuan). Halaman Data dan Bayar memakai baris tipis 52px (kembali, judul halaman, bantuan). Header pembeli dan header admin (HP dan halaman login) sama tingginya: 51px ditambah pita ulos 4px, total 55px. Pita ulos hanya di header, tipis (4px) dan berwarna lembut (token `--ulos-soft`).
- **Admin:** sidebar krem di layar lebar, tab di layar sempit. Panel memakai aturan kartu yang sama. Daftar data dibuat sebagai baris, bukan kartu bersarang.

## Beda pembeli dan admin

| | Pembeli | Admin |
|---|---|---|
| Kepadatan | Longgar, satu tugas per layar | Padat, banyak data dalam satu layar |
| Celah antar kartu | 12px | 12px (sama) |
| Lebar isi | Maksimal 560px, di tengah | Penuh, dengan sidebar |
| Judul bagian | H2 16/700 | H2 16/700 (sama) |
| Ikon | 20px, header 24px | 20px, tombol tindakan baris 16px |
| Bahasa | Sapaan ramah, kalimat pendek | Singkat, langsung ke data |

## Menulis teks antarmuka

- Bahasa Indonesia sehari-hari. Kalimat biasa, tidak kaku.
- Tombol memakai kata kerja yang jelas: "Pesan dan lanjut bayar", "Unggah bukti bayar".
- Satu tindakan, satu nama di seluruh alur. Tombol "Ubah" menghasilkan pesan yang menyebut "diubah".
- Galat menjelaskan apa yang terjadi dan apa yang harus dilakukan. Tidak meminta maaf berlebihan.
- Hindari tanda pisah panjang dan istilah teknis.

## Menambah atau mengubah tampilan

1. Cari dulu komponen yang sama di daftar di atas dan pakai ulang.
2. Pakai token huruf, jarak, dan ikon. Jangan menulis `font-size`, `padding`, atau ukuran ikon dengan angka sendiri.
3. Tes di lebar 360, 390, dan desktop. Pastikan tepi kiri dan kanan sejajar dan tidak ada geser horizontal.
4. Naikkan nomor `?v=` pada `style.css` dan `app.js` di `index.html` setiap kali ada perubahan yang perlu sampai ke pengguna.

## Ukuran di HP

Di layar sampai 640px token huruf naik satu langkah supaya nyaman dibaca: judul halaman 18, judul besar 22, H2 dan H3 17, label dan isi kecil 15, catatan kaki 13, isi 17. Isian formulir 17px agar iPhone tidak memperbesar halaman saat diketuk. Aturan ada di blok "HP" paling bawah `style.css`.

## Transisi dan gerak

Gerak hanya untuk menunjukkan apa yang berubah, bukan hiasan.

| Elemen | Gerak | Durasi |
|---|---|---|
| Pindah halaman (Menu, Data, Bayar, Bantuan) | Muncul dengan geser 6px ke atas | 240ms |
| Lembar pilihan menu | Naik dari bawah, layar gelap memudar masuk | 220ms dan 200ms |
| Bar bawah (lanjut, pesan) | Naik 12px sambil memudar masuk | 220ms |
| Pil tanggal, kartu pilihan, tombol | Warna dan bayangan berubah halus, tombol mengecil 2% saat ditekan | 120 sampai 180ms |
| Daftar menu saat pertama dimuat | Item muncul berurutan | 400ms |

Aturan:
- Semua gerak berada di dalam `prefers-reduced-motion: no-preference`, jadi otomatis mati bagi pengguna yang meminta gerak dikurangi.
- Pakai `animation-fill-mode: backwards`, bukan `both` atau `forwards`, pada elemen yang membungkus lapisan melayang (halaman, kartu menu). `both` membuat elemen tetap menjadi lapisan tumpukan sendiri setelah animasi selesai, sehingga lembar pilihan dan layar gelap bisa tertukar urutannya.
- Jangan menganimasikan tata letak (lebar, tinggi, margin). Pakai `opacity` dan `transform` saja.
- Satu gerakan per aksi. Jangan menumpuk beberapa efek pada satu elemen.

## Keadaan khusus

- **PO belum dibuka atau tutup:** logo, judul, satu kalimat arahan, dan tombol Chat admin, di tengah layar. Kartu toko tetap menampilkan jam antar dan ambil.
- **Galat memuat:** judul "Menu belum bisa dimuat", satu kalimat penyebab dan arahan, dan tombol Coba lagi.
- **Kuota habis:** kartu menu pudar dengan lencana Habis. Tombol Tambah tidak tampil.

## Aturan khusus admin

- **Judul:** panel dan kelompok memakai H2 (16/700): judul panel, kelompok tanggal di daftar pesanan, judul form "Pesanan baru", dan "Menu" di form pesanan manual. Judul sub-bagian di dalam panel memakai label (14/600).
- **Form dengan tombol kembali:** tombol kembali di kiri, judul langsung di sebelahnya (rata kiri), bukan di ujung kanan.
- **Tindakan yang berbahaya diberi nama lengkap:** "Hapus menu" untuk menghapus menu, "Hapus" untuk foto di dalam kotak foto. Dua tombol di satu kartu tidak boleh memakai kata yang sama untuk hal yang berbeda.
- **Panel yang kosong disembunyikan** kalau tidak ada gunanya, misalnya panel "Tambahan" di Penjualan hanya muncul kalau ada tambahan yang terjual.
- **Perpindahan tab** memakai gerak yang sama dengan perpindahan halaman pembeli (geser 6px, 220ms), dan detail pesanan yang dibuka memudar masuk (180ms). Semua mati bila gerak dikurangi.
- **Panel analytics** memakai kartu angka (soft), saran bernada (amber untuk perlu perhatian, hijau untuk baik, hero untuk info), dan batang horizontal. Warna amber hanya untuk hal yang perlu tindakan.

## Komponen tambahan

- **Label menu:** pil kecil berlatar `--soft` di bawah deskripsi, maksimal tiga, tiap label maksimal 18 huruf. Diatur admin di kolom Label (dengan pilihan cepat Babi, Ayam, Ikan, Pedas, Tidak pedas).
- **Linimasa pesanan (halaman Bayar):** lima tahap, Dicatat, Bayar, Diproses, Diantar (atau Siap diambil), Selesai. Selesai berisi centang, tahap berjalan memakai lingkaran berisi titik, tahap berikutnya lingkaran kosong, dan pembayaran yang belum cocok memakai tanda merah. Linimasa disembunyikan kalau pesanan dibatalkan.
- **Pesan lagi (beranda):** satu baris saja. Kalau baru ada satu pesanan sebelumnya, barisnya "Pesan seperti sebelumnya" dan langsung mengisi keranjang. Kalau ada dua atau lebih, barisnya "Pesan lagi dari pesanan sebelumnya" yang membuka daftar sampai lima pesanan terakhir, masing-masing dengan tombol Pesan lagi.
- **Alamat tersimpan (checkout):** sampai empat alamat antar terakhir sebagai pil yang bisa digeser, dengan tombol hapus kecil. Muncul kalau ada dua alamat atau lebih.
- **Istilah:** di sisi pembeli selalu "Nomor WhatsApp", bukan "No. HP" atau "Nomor HP".

## Anti zoom di HP

iPhone memperbesar halaman sendiri saat kolom isian diketuk kalau teksnya di bawah 16px. Aturannya: semua `input`, `select`, dan `textarea` di layar HP minimal 16px (17px di sisi pembeli). Ini dijaga oleh blok "Anti zoom di HP" paling bawah `style.css` (dengan `!important`, supaya gaya padat di admin tidak mengalahkannya). Tombol dan tautan memakai `touch-action: manipulation` supaya ketukan dua kali tidak memperbesar halaman. Jangan memakai `maximum-scale=1` di viewport, karena itu mematikan cubit untuk memperbesar bagi pengguna yang membutuhkannya.

## Prinsip ringkas

- **Satu tindakan, satu tombol.** Jangan ada dua tombol yang melakukan hal sama di satu layar. Contoh: di halaman Bayar, tombol kembali sudah membawa ke beranda, jadi tidak ada tombol "Pesan lagi" terpisah.
- **Satu informasi, satu tempat.** Status pesanan di halaman Bayar ditunjukkan linimasa, jadi baris nomor pesanan tidak mengulang lencana status.
- **Kartu menu:** nama, deskripsi, dan label di atas, lalu harga dan tombol Tambah dalam satu baris di bawah. Tidak ada teks penjelas seperti "Bisa disesuaikan", karena lembar pilihan sudah menjelaskan sendiri.
