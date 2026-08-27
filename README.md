Quran Notes

Quran Notes adalah aplikasi web personal untuk mencatat arti, terjemahan, transliterasi, dan hikmah dari ayat-ayat Al-Qur'an.

Aplikasi ini dirancang sebagai buku catatan digital yang sederhana, ringan, dan dapat digunakan langsung di browser tanpa membutuhkan server, database, atau akun pengguna.

📝 Catat ayat.
🔎 Temukan kembali dengan cepat.
⭐ Tandai ayat penting.
💾 Simpan data secara lokal.

✨ Features
📚 Ayat & Catatan
➕ Tambah catatan ayat
✏️ Edit catatan
🗑️ Hapus catatan
⭐ Tandai ayat sebagai favorit
📖 Nama surah
🔢 Nomor ayat
🕌 Teks Arab
🔤 Transliterasi / teks Latin
🌐 Arti / terjemahan
📝 Catatan atau hikmah pribadi
🏷️ Kategori / tag
📅 Tanggal pencatatan

Form pencatatan menyediakan informasi utama tersebut, dengan nama surah, nomor ayat, dan arti sebagai data wajib.

🔎 Search & Organization
🔍 Pencarian berdasarkan:
Surah
Nomor ayat
Arti
Catatan
Kategori
Teks Arab
Transliterasi
🏷️ Filter berdasarkan kategori
⭐ Filter favorit
↕️ Sorting:
Terbaru
Terlama
Nama surah A-Z
📄 Pagination

Fungsi pencarian dan filter bekerja langsung terhadap data catatan yang tersimpan di aplikasi.

📊 Statistics

Dashboard menampilkan statistik:

Total catatan
Jumlah surah berbeda
Jumlah kategori
Jumlah catatan favorit

Statistik dihitung secara otomatis berdasarkan data yang tersimpan.

💾 Local Storage

Data disimpan secara otomatis menggunakan browser localStorage.

Artinya:

Tidak membutuhkan database
Tidak membutuhkan backend
Data tetap tersedia ketika halaman dibuka kembali pada perangkat/browser yang sama
Penyimpanan dilakukan secara otomatis setelah perubahan data

Implementasi menggunakan storage key khusus untuk data catatan dan tema aplikasi.

🔐 Backup & Restore

Tersedia sistem backup dan restore data berbasis JSON.

Backup

Export seluruh catatan menjadi file .json
Nama file backup dibuat otomatis berdasarkan tanggal

Restore

Tersedia dua pilihan:

🔗 Gabungkan data backup dengan data yang sudah ada
🔄 Ganti Semua data yang ada dengan data dari backup

Sistem restore juga melakukan validasi terhadap data JSON sebelum dimasukkan ke aplikasi.

🌓 Light & Dark Mode

Aplikasi menyediakan:

☀️ Light Mode
🌙 Dark Mode
💾 Preferensi tema disimpan di localStorage
🖥️ Mengikuti preferensi sistem ketika belum ada pilihan tema tersimpan




🖨️ Print / Save as PDF

Aplikasi mendukung pencetakan melalui browser.

Dengan fitur ini pengguna dapat:

Mencetak catatan
Menggunakan dialog print browser
Menyimpan hasil sebagai PDF

Tampilan khusus print secara otomatis menyembunyikan elemen seperti toolbar, pagination, tombol aksi, dan toast notification.

📱 Responsive Design

Interface dirancang agar dapat menyesuaikan ukuran layar.

Pada layar yang lebih kecil, layout statistik dan form secara otomatis disesuaikan agar tetap mudah digunakan.

⌨️ Keyboard Shortcut

Tersedia shortcut:

Ctrl + N

atau

Cmd + N

untuk membuka form Tambah Ayat dengan cepat.

Tombol Esc dapat digunakan untuk menutup modal yang sedang terbuka.

🛠️ Technology Stack
Technology	Usage
HTML5	Struktur aplikasi
CSS3	Styling dan responsive layout
JavaScript	Logic dan interaksi
LocalStorage API	Penyimpanan data lokal
FileReader API	Membaca file backup JSON
Blob API	Membuat file backup
Browser Print API	Print / Save as PDF
Google Fonts	Amiri, Amiri Quran, Inter

Aplikasi dibuat sebagai single HTML file, sehingga seluruh HTML, CSS, dan JavaScript berada dalam satu file.

📂 Project Structure
quran-notes/
│
├── quran-notes.html
└── README.md
🚀 How to Use

Tidak diperlukan instalasi atau build process.

1. Clone repository
git clone https://github.com/USERNAME/quran-notes.git
2. Masuk ke folder
cd quran-notes
3. Buka aplikasi

Buka:

quran-notes.html

menggunakan browser.

Atau jalankan server lokal sederhana:

python3 -m http.server 8000

Kemudian buka:

http://localhost:8000
💡 Data Storage

Quran Notes menggunakan localStorage, sehingga data tidak dikirim ke server aplikasi.

Data tersimpan pada browser/perangkat tempat aplikasi digunakan.

Karena itu, backup JSON secara berkala sangat disarankan jika catatan dianggap penting.

Menghapus data browser atau menggunakan browser/perangkat yang berbeda dapat membuat data lokal tidak tersedia. Gunakan fitur Backup untuk mengamankan catatan.

🔄 Backup Workflow

Disarankan menggunakan alur sederhana berikut:

Tambah Catatan
      ↓
Data disimpan di LocalStorage
      ↓
Gunakan aplikasi seperti biasa
      ↓
Backup JSON secara berkala
      ↓
Simpan file backup di tempat aman

Jika pindah perangkat:

Backup JSON
      ↓
Buka Quran Notes
      ↓
Restore
      ↓
Gabungkan / Ganti Semua
🎯 Project Goals

Proyek ini dibuat dengan beberapa tujuan:

Membuat buku catatan ayat Al-Qur'an digital yang sederhana
Memudahkan pencatatan arti dan hikmah ayat
Memudahkan pencarian kembali catatan
Menyediakan penyimpanan lokal tanpa backend
Menyediakan mekanisme backup dan restore
Menjadi contoh proyek web vanilla JavaScript
Menjadi aplikasi yang dapat digunakan secara offline setelah file tersedia di perangkat
🔒 Privacy

Quran Notes tidak menggunakan sistem akun atau backend untuk menyimpan catatan.

Data catatan disimpan menggunakan localStorage browser.

Tetap lakukan backup secara berkala karena data lokal bergantung pada browser dan perangkat yang digunakan.

📌 Current Limitations

Versi saat ini menggunakan penyimpanan lokal pada browser.

Belum terdapat:

☁️ Cloud synchronization
👤 User account
🗄️ Database server
📱 Native Android/iOS application
🔄 Automatic synchronization antar perangkat

Fitur-fitur tersebut dapat menjadi pengembangan pada versi berikutnya.

🗺️ Future Development

Beberapa ide pengembangan:

Import/export format tambahan

PWA / installable web app

Offline caching dengan Service Worker

Cloud backup

Sinkronisasi antar perangkat

Statistik pembelajaran yang lebih lengkap

Bookmark ayat

Koleksi / folder catatan

Export Markdown

Export CSV

Integrasi API Al-Qur'an

Tafsir dan referensi ayat

Multi-language interface

🤝 Contributing

Pull request, issue, dan ide pengembangan dipersilakan.

Jika menemukan bug atau memiliki ide fitur baru, silakan buat Issue terlebih dahulu agar perubahan dapat didiskusikan.

📄 License

Tambahkan lisensi sesuai kebutuhan proyek.

Contoh:

MIT License

Jika proyek menggunakan aset, font, data, atau kode dari sumber pihak ketiga, pastikan lisensinya diperiksa terlebih dahulu.

⭐ Support

Jika proyek ini bermanfaat, Anda dapat memberikan ⭐ pada repository dan membagikannya kepada orang lain yang mungkin membutuhkan aplikasi catatan ayat Al-Qur'an.

Quran Notes
A simple digital notebook for Qur'an verses, meanings, reflections, and personal notes.
