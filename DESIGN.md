---
name: Bengkel Modern Marketplace
colors:
  surface: '#f4faff'
  surface-dim: '#cfdce4'
  surface-bright: '#f4faff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#e9f6fd'
  surface-container: '#e3f0f8'
  surface-container-high: '#ddeaf2'
  surface-container-highest: '#d7e4ec'
  on-surface: '#111d23'
  on-surface-variant: '#43474c'
  inverse-surface: '#263238'
  inverse-on-surface: '#e6f3fb'
  outline: '#73777d'
  outline-variant: '#c3c7cd'
  surface-tint: '#476178'
  primary: '#001d30'
  on-primary: '#ffffff'
  primary-container: '#163247'
  on-primary-container: '#809ab3'
  inverse-primary: '#aecae4'
  secondary: '#865300'
  on-secondary: '#ffffff'
  secondary-container: '#fdae49'
  on-secondary-container: '#6e4300'
  tertiary: '#002113'
  on-tertiary: '#ffffff'
  tertiary-container: '#003824'
  on-tertiary-container: '#00ad78'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#cce5ff'
  primary-fixed-dim: '#aecae4'
  on-primary-fixed: '#001e31'
  on-primary-fixed-variant: '#2f495f'
  secondary-fixed: '#ffddb9'
  secondary-fixed-dim: '#ffb963'
  on-secondary-fixed: '#2b1700'
  on-secondary-fixed-variant: '#663e00'
  tertiary-fixed: '#6ffbbe'
  tertiary-fixed-dim: '#4edea3'
  on-tertiary-fixed: '#002113'
  on-tertiary-fixed-variant: '#005236'
  background: '#f4faff'
  on-background: '#111d23'
  surface-variant: '#d7e4ec'
typography:
  display:
    fontFamily: Inter
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 44px
    letterSpacing: -0.02em
  display-mobile:
    fontFamily: Inter
    fontSize: 30px
    fontWeight: '700'
    lineHeight: 38px
    letterSpacing: -0.01em
  heading-1:
    fontFamily: Inter
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 36px
    letterSpacing: -0.015em
  heading-1-mobile:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
    letterSpacing: -0.01em
  heading-2:
    fontFamily: Inter
    fontSize: 22px
    fontWeight: '600'
    lineHeight: 28px
    letterSpacing: -0.01em
  heading-3:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 24px
  body-regular:
    fontFamily: Inter
    fontSize: 15px
    fontWeight: '400'
    lineHeight: 22px
  body-medium:
    fontFamily: Inter
    fontSize: 15px
    fontWeight: '500'
    lineHeight: 22px
  caption-label:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: '500'
    lineHeight: 18px
  price-tag:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '700'
    lineHeight: 24px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  gutter: 1.5rem
  gutter-mobile: 1rem
  margin: 2rem
  margin-mobile: 1rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2rem
---

## Brand & Style

Sistem desain ini dibangun untuk menjembatani pemilik kendaraan bermotor di Indonesia dengan mitra bengkel lokal terverifikasi. Pendekatan visual meninggalkan estetika bengkel konvensional yang kotor atau gelap, serta menghindari kesan SaaS korporat yang dingin. Arah visual berakar pada **Modern Marketplace**: bersih, transparan, terstruktur, dan memancarkan keandalan teknis sekaligus kehangatan pelayanan khas Indonesia.

### Karakter & Nilai Inti
- **Terpercaya (Trustworthy):** Memberikan transparansi estimasi harga, ulasan riil, serta rekam jejak pengerjaan yang jelas tanpa klaim sertifikasi artifisial.
- **Praktis & Aksesibel:** Alur pemesanan langsung (*booking servis*), pemilihan layanan modular (Ganti Oli, Tune Up, Servis Rutin), dan navigasi intuitif pada layar desktop maupun peramban bergerak.
- **Profesional & Ramah:** Interaksi antarmuka yang santun, informatif, dan menggunakan terminologi otomotif Indonesia yang lazim digunakan sehari-hari.

### Prinsip Desain
- **Keterbukaan Data Teknis:** Hindari klaim testimoni palsu atau lencana keaslian tanpa verifikasi faktual. Tampilkan metrik nyata: jarak lokasi dalam kilometer, jam operasional, rentang estimasi biaya, dan penilaian bintang riil.
- **Ikonografi Presisi:** Menggunakan *clean outlined icons* dengan ketebalan garis seragam 1.5px hingga 2px, memprioritaskan metafora visual otomotif yang akurat.

## Colors

Palet warna dirancang untuk memadukan ketegasan struktural khas sektor otomotif dengan keterbukaan layanan digital konsumen. 

### Peran Warna & Penerapan

- **Primary (`#163247` - Deep Navy Blue):** Titik jangkar visual utama. Digunakan untuk bilah navigasi atas, tajuk utama, tombol tindakan primer (*CTA*), dan status aktif.
  - *Hover State:* `#1E4460`
  - *Container / Soft Tint:* `#E8EFF4` (latar tag servis primer, seleksi filter aktif)
- **Secondary / Accent (`#F2A541` - Warm Amber Orange):** Mengindikasikan aksi penting sekunder, sorotan harga, ketersediaan promo, dan penanda waktu operasional (*Buka Hari Ini*).
  - *Hover State:* `#D98826`
  - *Container / Soft Tint:* `#FEF6EB` (latar lencana promosi dan penanda estimasi biaya)
- **Netral & Permukaan:**
  - *Background:* `#F7F8FA` (mencegah kelelahan visual pada layar desktop lebar)
  - *Surface:* `#FFFFFF` (kartu bengkel, modal interaktif, kolom isian formulir)
  - *Text Primary:* `#263238` (keterbacaan tinggi untuk nama bengkel, harga, dan instruksi)
  - *Text Secondary:* `#546E7A` (alamat bengkel, deskripsi layanan, metadata ulasan)
  - *Text Tertiary:* `#78909C` (placeholder, label sekunder, status non-aktif)
- **Garis Batas (Borders):**
  - *Border:* `#E5E7EB` (pemisah kartu, garis input form)
  - *Border Light:* `#F0F2F5` (garis pembagi baris tabel servis)
- **Status Fungsional:**
  - *Success:* `#10B981` (jadwal terkonfirmasi, bengkel buka)
  - *Warning:* `#F59E0B` (slot bengkel tersisa sedikit, pengingat jatuh tempo servis)
  - *Error:* `#EF4444` (input formulir tidak valid, pembatalan jadwal)

## Typography

Sistem tipografi menggunakan satu keluarga huruf terpadu (**Inter**) guna memaksimalkan konsistensi visual teknis dan keterbacaan data numerik (seperti digit pelat nomor, angka estimasi rupiah, dan rincian jam operasional).

### Penataan Skala & Format Penulisan
- **Format Rupiah (`price-tag`):** Wajib menggunakan format standar perbankan Indonesia: `Rp 150.000` dengan spasi tunggal setelah simbol mata uang dan pemisah ribuan berupa titik.
- **Keterbacaan Label:** Label form menggunakan `caption-label` berbobot Medium (500) untuk membedakan secara tegas antara instruksi kolom dan teks isian pengguna (`body-regular`).
- **Penyesuaian Adaptif:** Untuk layar di bawah 768px, level `display` diturunkan ke `display-mobile` (30px) dan `heading-1` disesuaikan menjadi `heading-1-mobile` (24px) guna menghindari pemenggalan kata bahasa Indonesia yang panjang (seperti *Pemeliharaan*, *Pemeriksaan*).

## Layout & Spacing

Sistem menggunakan grid adaptif 12-kolom dengan batas lebar konten maksimal (*max-container-width*) sebesar **1280px** pada desktop untuk menjaga proporsi visual kartu marketplace.

### Hierarki Grid & Breakpoints
- **Desktop (≥ 1024px):** 12 kolom, gutter `1.5rem` (24px), outer margin `2rem` (32px). Tata letak direktori bengkel membagi area menjadi 3 kolom filter/pencarian di sebelah kiri dan 9 kolom kartu bengkel (tata letak kartu 3-kolom horizontal).
- **Tablet (768px - 1023px):** 8 kolom, gutter `1rem` (16px), outer margin `1.5rem` (24px). Filter beralih menjadi laci mendatar (*horizontal pills*) atau modal geser.
- **Mobile (≤ 767px):** 4 kolom, gutter `1rem` (16px), outer margin `1rem` (16px). Seluruh kartu katalog bengkel tersusun penuh 1 kolom (panjang kartu responsif vertikal).

### Ritme Jarak Komponen
- Gunakan `space-xs` (4px) untuk pemisah ikon dengan teks pendek atau jarak antar badge status.
- Gunakan `space-sm` (8px) untuk jarak vertikal antara label kolom formulir dengan elemen input, serta spasi antar chip filter.
- Gunakan `space-md` (16px) untuk padding internal kartu kecil dan jarak antar baris form input.
- Gunakan `space-lg` (24px) untuk padding internal kartu bengkel desktop dan pembatas sub-seksi profil bengkel.
- Gunakan `space-xl` (32px) untuk margin pemisah antar blok konten utama di halaman utama.

## Elevation & Depth

Pendekatan kedalaman visual memprioritaskan kejelasan struktur (*structural clarity*) tanpa efek visual berlebihan. Digunakan teknik bayangan ambien hangat bernuansa navy pekat yang teredam guna mempertahankan kehangatan latar off-white (`#F7F8FA`).

### Tingkatan Kedalaman

1. **Dasar / Level 0 (Flat):** 
   - Latar belakang halaman (`#F7F8FA`) tanpa bayangan.
2. **Kartu & Kontainer / Level 1 (Subtle Ambient):**
   - Nilai Bayangan: `0 2px 8px rgba(22, 50, 71, 0.05)`
   - Garis Batas: `1px solid #E5E7EB`
   - Diterapkan pada kartu bengkel standar, blok ringkasan reservasi, dan panel filter desktop.
3. **Kartu Terfokus / Hover State / Level 2:**
   - Nilai Bayangan: `0 6px 16px rgba(22, 50, 71, 0.08)`
   - Garis Batas: `1px solid #163247`
   - Diterapkan saat pengguna mengarahkan kursor pada kartu daftar bengkel atau modul layanan unggulan.
4. **Modal, Dropdown, & Datepicker / Level 3:**
   - Nilai Bayangan: `0 12px 28px rgba(22, 50, 71, 0.12)`
   - Garis Batas: `1px solid #E5E7EB`
   - Diterapkan pada menu navigasi profil pengguna, formulir tanggal servis (*calendar popover*), dan dialog pemilihan jam pengerjaan.

## Shapes

Bahasa bentuk didasarkan pada proporsi rounded modern (*Level 2*), menghasilkan tampilan yang ramah bagi pengguna awam namun tetap kokoh layaknya karakter industri otomotif.

### Konvensi Radius Komponen
- **Kartu & Panel:** Menggunakan radius `14px` hingga `16px` (`rounded-lg` ke `rounded-xl`) untuk menghadirkan pembingkaian konten yang lembut dan tidak tajam.
- **Elemen Kontrol Interaktif (Tombol & Form Input):** Menggunakan radius baku `10px` untuk konsistensi genggaman visual tombol aksi dan kolom pengetikan.
- **Gambar & Thumbnail (16:9):** Mengikuti sudut lengkung kartu bagian atas sebesar `14px` (atas-kiri dan atas-kanan), atau `10px` jika berdiri sendiri di dalam baris daftar servis.
- **Pill Badges & Tag Status:** Wajib berbentuk silinder penuh (`rounded-full` / 9999px) untuk kontras bentuk terhadap kartu yang bersudut lengkung.

## Components

Semua komponen wajib menggunakan label teks, instruksi, dan format sistem dalam Bahasa Indonesia.

### 1. Tombol (Buttons)
- **Tombol Utama (Primary):**
  - Gaya: Latar `#163247`, teks putih, font `body-medium`, padding horizontal 20px, vertikal 12px, radius 10px.
  - Hover: Latar beralih ke `#1E4460`.
  - Contoh teks: *Cari Bengkel*, *Booking Servis Sekarang*, *Konfirmasi Jadwal*.
- **Tombol Sekunder / Aksen (Accent):**
  - Gaya: Latar `#F2A541`, teks `#163247` (kontras optimal), radius 10px, padding 12px 20px.
  - Hover: Latar beralih ke `#D98826`.
  - Contoh teks: *Lihat Penawaran*, *Pilih Jadwal*.
- **Tombol Garis Luar (Outlined):**
  - Gaya: Latar `#FFFFFF`, garis pembatas 1px `#163247` atau `#E5E7EB`, teks `#163247`, radius 10px.
  - Hover: Latar `#E8EFF4`.
  - Contoh teks: *Atur Ulang Filter*, *Rincian Layanan*.

### 2. Kartu Bengkel (Workshop Card)
- **Thumbnail:** Aspek rasio 16:9, sudut atas melengkung mengikuti kartu, dilengkapi placeholder visual jika bengkel belum mengunggah foto workshop.
- **Header Kartu:** Nama bengkel menggunakan `heading-3` (`#263238`), disertai rating bintang dengan angka riil (contoh: ★ 4.8 `(124 ulasan)`).
- **Metadata Lokasi & Kategori:** Menggunakan `caption-label` (`#546E7A`) disertai ikon lokasi (contoh: *Kebayoran Baru, Jakarta Selatan • 2.4 km*).
- **Lencana Kategori Layanan:** Chip kecil di bawah alamat (misal: *Spesialis Honda*, *AC Mobil*, *Cat & Body*).
- **Bagian Bawah (Footer Kartu):**
  - Label estimasi: `Estimasi Biaya` (`caption-label`, `#78909C`).
  - Nominal harga: `Rp 150.000 - Rp 350.000` (`price-tag`, warna `#163247`).
  - Tombol aksi: Tombol Primary atau Accent berukuran kompak (*height 38px*) berlabel *Booking Servis*.

### 3. Lencana & Tag Status (Badges & Chips)
- **Struktur:** Radius 9999px (pill-shaped), padding horizontal 10px, padding vertikal 4px, font `caption-label`.
- **Varian:**
  - *Buka Hari Ini / Beroperasi:* Latar `#ECFDF5`, teks `#10B981`.
  - *Tutup / Libur:* Latar `#FEF2F2`, teks `#EF4444`.
  - *Booking Online:* Latar `#E8EFF4`, teks `#163247`.
  - *Servis Rutin / Ganti Oli:* Latar `#FEF6EB`, teks `#D98826`.

### 4. Kolom Isian Formulir (Input Fields)
- **Dimensi:** Tinggi patokan 44px, radius 10px, padding horizontal 14px, garis batas 1px `#E5E7EB`, latar `#FFFFFF`.
- **Tipografi:** Teks input berukuran 15px (`body-regular`), placeholder menggunakan `#78909C`.
- **Status Aktif (Focus):** Garis batas berubah menjadi `#163247` dengan ring fokus transparan `0 0 0 3px rgba(22, 50, 71, 0.12)`.
- **Status Galat (Error):** Garis batas `#EF4444` disertai teks bantuan di bawah input berukuran 13px berwarna `#EF4444`.
- **Contoh Placeholder Bahasa Indonesia:**
  - Pencarian: `"Cari servis, nama bengkel, atau keluhan kendaraan..."`
  - Wilayah: `"Pilih kota atau kecamatan (contoh: Tebet, Jakarta Selatan)"`
  - Nomor Polisi: `"Contoh: B 1234 XYZ"`

### 5. Kotak Centang & Tombol Radio (Checkboxes & Radios)
- **Ukuran:** 18px × 18px, radius 4px (kotak centang) dan 9999px (tombol radio).
- **Warna Pemilihan:** Latar aktif `#163247` dengan tanda centang putih bersih.
- **Label Pendamping:** Diletakkan di sebelah kanan dengan spasi 8px, font `body-regular` (`#263238`), mendukung baris teks bantuan sekunder jika diperlukan (*opsi tambahan gratis cuci mobil*).

### 6. Daftar Layanan & Ringkasan Biaya (Service List & Breakdown)
- Tampilan tabular atau daftar baris bergaris pemisah `#F0F2F5`.
- Kolom kiri: Nama servis (`body-medium`) dan deskripsi suku cadang/tindakan (`caption-label`).
- Kolom kanan: Estimasi lama pengerjaan (misal: *45 menit*) dan nominal biaya per item bertuliskan tebal.