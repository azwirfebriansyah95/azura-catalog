<p align="center">
  <img src="assets/azura-logo.png" alt="Logo Azura Panel" width="96" />
</p>

# Panduan Resmi Azura Panel (v2.1.0)

**All-in-One Portable Local Development Stack untuk Windows**

**[Download v2.1.0](https://github.com/azwirfebriansyah95/azura-catalog/releases)** &bull; **[Repositori GitHub](https://github.com/azwirfebriansyah95/azura-catalog)** &bull; **[Traktir Kopi / Supporter](https://trakteer.id/azuradevelopers/tip)** &bull; **[WhatsApp Konfirmasi](https://wa.me/6282381477352)**

---

Azura Panel adalah lingkungan pengembangan lokal (*local development stack*) portabel untuk Windows yang ringan, cepat, dan mudah digunakan tanpa konfigurasi rumit. Kelola berbagai versi **Web Server**, **PHP**, **Node.js**, **Go**, **Database Engine**, **Tools**, serta **Web App / CMS** langsung dari satu antarmuka bersih dengan dukungan **Auto Virtual Host (`.test`)** dan **Terminal terisolasi**.

---

## Daftar Isi

1. [Kebutuhan Sistem](#kebutuhan-sistem)
2. [Fitur Utama](#fitur-utama)
3. [Instalasi dan Pembaruan](#instalasi-dan-pembaruan)
4. [Memulai Cepat](#memulai-cepat)
5. [Struktur Folder Instalasi](#struktur-folder-instalasi)
6. [Panduan Antarmuka dan Port Default](#panduan-antarmuka-dan-port-default)
7. [Ekosistem Paket Katalog Online](#ekosistem-paket-katalog-online)
8. [Auto Virtual Host dan Dashboard Lokal](#auto-virtual-host-dan-dashboard-lokal)
9. [Mode Gratis dan Azura Supporter](#mode-gratis-dan-azura-supporter)
10. [Keamanan Paket dan Pencadangan Data](#keamanan-paket-dan-pencadangan-data)
11. [Pemecahan Masalah Umum](#pemecahan-masalah-umum)
12. [Lisensi dan Disclaimer](#lisensi-dan-disclaimer)

---

## Kebutuhan Sistem

| Komponen | Spesifikasi Minimum |
| :--- | :--- |
| **Sistem Operasi** | Windows 10 atau Windows 11 (64-bit) |
| **Hak Akses** | Administrator Windows (diperlukan untuk manajemen file `hosts` lokal dan port `80` / `3306`) |
| **Ruang Disk** | ~100 MB untuk Azura Panel inti *(ruang tambahan menyesuaikan paket runtime dan database yang dipasang)* |
| **Koneksi Internet** | Diperlukan saat mengunduh paket dari **Katalog Online** dan memeriksa pembaruan versi |

> **Catatan:** Azura Panel dikemas secara mandiri (*self-contained*), sehingga Anda tidak perlu memasang .NET Runtime secara terpisah.

---

## Fitur Utama

* **Multi-Versi Runtime dan Server:** Pasang dan ganti versi **Nginx**, **Apache HTTP Server**, **PHP (NTS x64)**, **Node.js**, **Go**, **MySQL / MariaDB**, **PostgreSQL**, **MongoDB**, dan **PocketBase** langsung dari *dropdown*.
* **Auto Virtual Host (`.test`):** Setiap subfolder proyek di dalam folder `www\` otomatis dipetakan menjadi domain lokal seperti `http://toko.test` tanpa mengedit file `hosts` Windows secara manual.
* **Terminal Terisolasi:** Tombol `>_ Terminal` otomatis menyuntikkan `PATH` versi aktif **PHP**, **Node.js**, **Go**, **MySQL**, **PostgreSQL**, **MongoDB**, **Composer**, dan **Git** tanpa mengotori *Environment Variables* global Windows.
* **Instalasi 1-Klik Web App dan CMS:** Pasang **Laravel** (via Composer), **WordPress**, **Joomla!**, **Drupal**, **PrestaShop**, **Grav**, **Ghost**, maupun **Craft CMS** langsung ke folder `www\`.
* **Port dan Network Inspector:** Pantau konflik port langsung dari tab **Ports & Network** dan sesuaikan port tiap layanan dengan mudah.
* **Dashboard `http://localhost` Modern:** Pantau status layanan aktif, daftar proyek lokal terdeteksi, ringkasan versi serta 9 ekstensi inti PHP, pintasan **phpMyAdmin**, dan **Info PHP** dengan dukungan **Mode Gelap / Terang**.
* **Pembaruan Aplikasi Aman:** Notifikasi pembaruan dan *changelog* otomatis saat versi baru dirilis—data proyek (`www\`), database (`data\`), konfigurasi, dan lisensi Supporter tetap aman.

---

## Instalasi dan Pembaruan

### Instalasi Baru

1. Unduh installer resmi **`Azura-Panel-Setup-v2.1.0.exe`** melalui [halaman Releases GitHub](https://github.com/azwirfebriansyah95/azura-catalog/releases).
2. Jalankan installer dan ikuti petunjuk di layar. Secara default, Azura Panel terpasang di **`C:\AzuraPanel`**.
3. Saat Azura Panel pertama kali dibuka:
   * Setujui konfirmasi **User Account Control (UAC)** Windows agar aplikasi memiliki izin Administrator.
   * Baca dan setujui **Persetujuan Penggunaan (EULA)** pada jendela awal, lalu lanjutkan ke panel utama.

### Pembaruan ke Versi Terbaru

Saat versi baru tersedia, Azura Panel menampilkan notifikasi pembaruan beserta daftar perubahan (*changelog*). Klik **Update Sekarang** untuk memperbarui `Azura.exe` secara otomatis tanpa menghapus folder `www\`, database di `data\`, paket terpasang, konfigurasi, maupun lisensi Supporter Anda.

### Menutup Aplikasi dengan Aman

Menekan tombol **`X`** pada jendela utama akan meminimalkan Azura Panel ke **System Tray** (pojok kanan bawah *taskbar*) agar layanan lokal tetap berjalan. Untuk menutup aplikasi sekaligus menghentikan seluruh layanan secara bersih, klik kanan ikon **Azura** di **System Tray → Keluar Sepenuhnya**.

---

## Memulai Cepat

1. **Buka Katalog Online:** Klik tombol **Katalog Online** di jendela Azura Panel.
2. **Pasang Paket Inti:** Unduh minimal satu **Web Server** (*Nginx* atau *Apache*), **PHP (NTS x64)**, dan **MySQL / MariaDB** *(opsional: pasang **phpMyAdmin** serta **Composer** / **MinGit**)*.
3. **Pilih Versi Aktif:** Di tab **Services & Databases** dan **Runtimes**, centang layanan yang ingin dijalankan lalu pilih versinya pada *dropdown*.
4. **Jalankan Layanan:** Klik **▶ Start Selected Services**. Pastikan indikator layanan berubah hijau (**`● Running`**).
5. **Uji di Browser:** Buka **`http://localhost`** untuk melihat dashboard **Azura Panel**, atau **`http://localhost/phpmyadmin/`** untuk mengelola database *(login default: username **`root`**, password kosong)*.

Untuk mengecek runtime aktif lewat tombol **`>_ Terminal`**, jalankan perintah berikut:

```cmd
php -v
composer -V
git --version
node -v
go version
```

*(Setiap perintah akan berjalan sesuai paket yang sudah terpasang melalui Azura Panel.)*

---

## Struktur Folder Instalasi

Secara default seluruh file Azura Panel berada di **`C:\AzuraPanel\`** agar mudah dikelola dan dicadangkan:

```text
C:\AzuraPanel\
├── Azura.exe                 # Aplikasi utama Azura Panel
├── config.json               # Konfigurasi port, layanan aktif, dan pengaturan
├── bin\                      # Lokasi paket yang dipasang lewat Azura Panel
│   ├── webserver\            # Nginx / Apache HTTP Server
│   ├── php\                  # Versi PHP (NTS x64)
│   ├── mysql\                # MariaDB / MySQL
│   ├── postgres\             # PostgreSQL
│   ├── mongodb\              # MongoDB Community
│   ├── pocketbase\           # PocketBase
│   ├── nodejs\               # Node.js
│   ├── golang\               # Go (Golang)
│   └── tools\                # DBeaver, VS Code Portable, Composer, MinGit
├── data\                     # Data database lokal (WAJIB rutin di-backup)
│   ├── mysql\
│   ├── postgres\
│   ├── mongodb\
│   └── pocketbase\
├── etc\
│   ├── apps\phpmyadmin\      # Instalasi phpMyAdmin
│   ├── nginx\sites-enabled\  # Konfigurasi Virtual Host Nginx otomatis
│   └── apache\sites-enabled\ # Konfigurasi Virtual Host Apache otomatis
├── logs\                     # File log layanan
└── www\                      # Folder proyek web Anda (WAJIB rutin di-backup)
```

---

## Panduan Antarmuka dan Port Default

### Tab Utama

* **Services & Databases:** Mengaktifkan/mematikan dan memilih versi **Web Server**, **MySQL / MariaDB**, **PostgreSQL**, **MongoDB**, dan **PocketBase**.
* **Runtimes (PHP / Node / Go):** Memilih versi aktif **PHP (CGI & CLI)**, **Node.js & npm**, serta **Go (Golang)**.
* **Ports & Network:** Memeriksa status port, mendeteksi bentrokan dengan layanan lain, dan menyimpan perubahan konfigurasi port.

### Port Default Layanan

| Layanan | Port Default |
| :--- | :--- |
| Web Server (HTTP) | `80` |
| PHP FastCGI (`php-cgi`) | `9000` |
| MySQL / MariaDB | `3306` |
| PostgreSQL | `5432` |
| MongoDB | `27017` |
| PocketBase | `8090` |

### Quick Tools Bar

| Tombol | Fungsi |
| :--- | :--- |
| **`>_ Terminal`** | Membuka command prompt di folder `www\` dengan `PATH` seluruh runtime & CLI aktif Azura. |
| **`Root (www)`** | Membuka direktori proyek web (`www\`) di File Explorer. |
| **`phpMyAdmin`** | Membuka antarmuka web manajemen MySQL/MariaDB di browser (`http://localhost/phpmyadmin/`). |
| **`DBeaver`** | Membuka DBeaver Community portabel *(jika dipasang lewat Katalog Online)*. |
| **`VS Code`** | Membuka folder proyek `www\` di VS Code portabel *(jika dipasang lewat Katalog Online)*. |
| **`GitHub`** | Membuka aplikasi GitHub Desktop yang terinstal di Windows secara aman tanpa mewarisi hak Administrator. |

---

## Ekosistem Paket Katalog Online

Paket di dalam Azura Panel terbagi ke dalam dua kategori akses: **Gratis (`free`)** untuk kebutuhan pengembangan inti & LTS, serta **Supporter (`supporter`)** untuk rilis terbaru dan paket lanjutan.

| Kategori | Paket yang Didukung |
| :--- | :--- |
| **Web Server** | Nginx (stabil), Apache HTTP Server (Win64) |
| **Bahasa / Runtime** | PHP (NTS x64 — LTS & terbaru), Node.js LTS, Go (Golang) |
| **Database** | MariaDB / MySQL, PostgreSQL, MongoDB Community, PocketBase |
| **Tools & Manajemen** | phpMyAdmin, DBeaver Community, VS Code Portable, Composer, MinGit |
| **Web App / CMS** | Laravel (`13.x`, `12.*`, `11.*`), WordPress, Joomla!, Drupal, PrestaShop, Grav, Ghost, Craft CMS |

> **Catatan Laravel:** Pastikan versi PHP aktif di Azura minimal **PHP 8.3** untuk **Laravel 13** (atau **PHP 8.2+** untuk Laravel 12/11), dan paket **Composer** telah terpasang lewat **Katalog Online**.

> **Catatan Ghost & Craft CMS:** Setelah diekstrak ke folder `www\`, buka **`>_ Terminal`** di folder proyek tersebut lalu jalankan `npm install` (untuk Ghost) atau `composer install` (untuk Craft CMS).

---

## Auto Virtual Host dan Dashboard Lokal

Setiap subfolder baru di dalam **`www\`** otomatis dikenali sebagai proyek lokal:

* Buat folder **`www\toko`** → otomatis dapat diakses di **`http://toko.test`** (atau `http://toko.test:<port>` jika port HTTP diubah dari `80`).
* Proyek berbasis **Laravel** (yang memiliki folder `public\`) otomatis dipetakan ke subfolder `public\` tersebut tanpa pengaturan tambahan.
* Folder sistem/aset seperti `cgi-bin`, `assets`, `css`, `js`, `img`, dan `images` dikecualikan agar tidak menjadi domain virtual palsu.
* Dashboard **`http://localhost`** otomatis mendeteksi jenis proyek (**Laravel**, **WordPress**, **PHP**, **PHP (`web/`)**, **HTML**) dan menampilkan status 9 ekstensi inti PHP (`mysqli`, `pdo_mysql`, `mbstring`, `curl`, `openssl`, `intl`, `zip`, `gd`, `fileinfo`).
* Halaman **`Info PHP`** (`?view=phpinfo`) dibatasi khusus untuk akses lokal (`127.0.0.1` / `::1`) demi keamanan.

---

## Mode Gratis dan Azura Supporter

| Fitur | Mode Gratis | Azura Supporter (Lifetime) |
| :--- | :---: | :---: |
| Antarmuka Azura Panel & Auto Virtual Host `.test` | Tersedia | Tersedia |
| Quick Tools Bar (Terminal terisolasi, phpMyAdmin, dll.) | Tersedia | Tersedia |
| Unduh paket standar/LTS berlabel `free` | Tersedia | Tersedia |
| Unduh 1-klik paket berlabel `supporter` (PHP terbaru, PostgreSQL, MongoDB, phpMyAdmin terbaru, PrestaShop, Ghost, Craft CMS) | Terkunci | **Terbuka** |
| Fitur **`+ Upload Package (.zip)`** untuk paket kustom/mandiri | Terkunci | **Terbuka** |
| Masa berlaku lisensi | Gratis selamanya | **Sekali aktivasi, aktif permanen** |

### Cara Mendapatkan dan Mengaktifkan Lisensi Supporter

1. Kunjungi halaman dukungan resmi **Trakteer**: **[https://trakteer.id/azuradevelopers/tip](https://trakteer.id/azuradevelopers/tip)**
2. Lakukan dukungan dan cantumkan **Nama** Anda pada kolom *Pesan Dukungan*.
3. Konfirmasi melalui **WhatsApp** di **`082381477352`** ([https://wa.me/6282381477352](https://wa.me/6282381477352)) dengan melampirkan bukti traktir beserta Nama yang ingin didaftarkan pada lisensi.
4. Setelah menerima *License Key* resmi, buka aplikasi Azura Panel → klik tombol **☕ Traktir Kopi** di kanan atas → tempelkan *License Key* → klik **Aktivasi Lisensi**.

*Lisensi dilindungi tanda tangan digital resmi dan dicadangkan otomatis di `%LocalAppData%\Azura\supporter.key`, sehingga tetap aktif saat Azura Panel diperbarui ke versi terbaru.*

---

## Keamanan Paket dan Pencadangan Data

* **Integritas Paket (`.azura.lock`):** Seluruh paket yang dipasang lewat **Katalog Online** atau **`+ Upload Package (.zip)`** diberi segel integritas lokal agar biner aman dan terverifikasi. **Hindari menyalin folder paket secara manual ke dalam `bin\`** karena Azura Panel akan menolak menjalankannya.
* **Pencadangan Berkala:** Simpan salinan cadangan secara rutin untuk dua folder terpenting Anda:
  * **`www\`** — seluruh kode sumber proyek web Anda.
  * **`data\`** — seluruh basis data lokal (MySQL/MariaDB, PostgreSQL, MongoDB, PocketBase).
* **Pembaruan Aplikasi Induk Dinonaktifkan:** Pengecekan pembaruan bawaan pada alat seperti phpMyAdmin dan DBeaver dinonaktifkan agar lingkungan kerja tetap stabil dan terkendali lewat katalog Azura Panel.

---

## Pemecahan Masalah Umum

### 1. Port `80` atau `3306` bentrok atau gagal dijalankan
Buka tab **Ports & Network** lalu klik **↻ Scan Ulang Port**. Pastikan aplikasi web server atau database lain (seperti XAMPP, Laragon, WAMP, atau IIS) sedang tidak menggunakan port yang sama, atau ubah port di tab tersebut lalu klik **Simpan Konfigurasi Port**.

### 2. Muncul peringatan `[Security] [TERKUNCI]` di kotak log
Folder paket di dalam `bin\` tidak memiliki segel `.azura.lock` yang valid (umumnya akibat menyalin folder secara manual dari luar Azura). Hapus paket tersebut melalui tab **Paket Terpasang** (atau di folder `bin\`), lalu pasang ulang lewat **Katalog Online** atau **`+ Upload Package (.zip)`**.

### 3. phpMyAdmin menampilkan error `(HY000/2002)`
Artinya layanan database belum aktif. Pastikan opsi **MySQL / MariaDB** dicentang di tab **Services & Databases**, versi sudah dipilih, lalu klik **▶ Start Selected Services** hingga berstatus **`● Running`**.

### 4. Halaman `http://localhost` tidak langsung berubah
Pastikan tidak ada *instance* Azura Panel lain yang masih berjalan di **System Tray** dari folder instalasi berbeda, lalu muat ulang browser dengan **`Ctrl + F5`**.

### 5. Muncul pop-up UAC Windows setiap kali Azura Panel dibuka
Ini perilaku normal agar Azura Panel dapat mengelola entri domain `.test` di file `hosts` Windows dan menjalankan layanan pada port lokal standar.

---

## Lisensi dan Disclaimer

* Antarmuka dan peluncur **Azura Panel** merupakan hak cipta **Azura Developers**.
* Seluruh paket pihak ketiga (*open source*) yang dikelola melalui Azura Panel—termasuk Nginx, Apache, PHP, Node.js, Go, MariaDB, MySQL, PostgreSQL, MongoDB, PocketBase, phpMyAdmin, DBeaver, Composer, dan MinGit—tetap tunduk pada lisensi resmi masing-masing pengembang aslinya.
* Perangkat lunak ini ditujukan untuk **pengembangan lokal (*local development*) dan edukasi**, bukan sebagai server produksi publik. Aplikasi disediakan sebagaimana adanya (*as-is*); pastikan selalu melakukan pencadangan berkala terhadap folder **`www\`** dan **`data\`**.

---

### Dukungan dan Tautan Resmi

* **Website Dokumentasi:** [https://azwirfebriansyah95.github.io/azura-catalog/](https://azwirfebriansyah95.github.io/azura-catalog/)
* **Rilis GitHub:** [https://github.com/azwirfebriansyah95/azura-catalog/releases](https://github.com/azwirfebriansyah95/azura-catalog/releases)
* **Trakteer (Supporter):** [https://trakteer.id/azuradevelopers/tip](https://trakteer.id/azuradevelopers/tip)
* **Konfirmasi Supporter (WhatsApp):** [082381477352](https://wa.me/6282381477352)

<p align="center">
  <sub>&copy; Azura Developers &mdash; Azura Panel v2.1.0</sub>
</p>