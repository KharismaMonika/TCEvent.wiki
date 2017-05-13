# Dokumen Spesifikasi Aplikasi TCEvent

## Deskripsi Aplikasi
TCEvent adalah aplikasi berbasis web yang berfungsi sebagai pengganti pengurusan perijinan kegiatan di informatika. Aplikasi ini mampu : 
- Melihat Publikasi Acara
- Mengajukan kegiatan
- Mengunggah proposal
- Melihat daftar acara yang diajukan
- menanggapi acara yang diajukan
- Melihat proposal 
- Melihat daftar acara yang telah disetujui

## Use Case Diagram
![USE CASE DIAGRAM v1](https://github.com/KharismaMonika/TCEvent/blob/ed6875add4a41168645c125cdbbf25f0ce2ad5a1/Prototype%20Versi%202/use%20case%20v1.JPG)

## Use Case Spesifikasi
# Fungsi 1: Mengajukan Acara
## Skenario : Mengajukan Acara
* Kode Use Case : UC 1
* Nama Use CAse : Mengajukan Acara
* Aktor : Mahasiswa/TU
* Menggambarkan bagaimana Mahasiswa/TU mengajukan perijinan untuk mengadakan suatu acara.
* Relasi : -
* Kondisi Awal :Belum ada acara yang diajukan
* Kondisi Akhir : Data yang diisikan pada form pengajuan surat termasuk proposal akan diteruskan ke sekjur dan kajur
* Alur Kejadian Normal:
1. Mahasiswa/TU masuk halaman pengajuan acara
2. Sistem menampilkan form pengajuan acara
3. Mahasiswa/TU mengisi form
4. Sistem menambahkan data sesuai dengan input yang dimasukkan ke database
   A1. Data yang dimasukkan tidak valid
5. Selesai
* Alur kejadian Alternatif:
A.1 Data yang dimasukkan tidak valid
A.1.1 Sistem menampilkan pesan peringatan bahwa data yang dimasukkan tidak valid
A.1.2 Mahasiswa/TU menerima pesan peringatan yang ditampilkan sistem dengan menekan tombol "OK"
A.1.3 Sistem kembali ke alur nomor 2

# Fungsi 2: Melihat Status Pengajuan
## Skenario : Melihat Status Pengajuan
* Kode Use Case : UC 2
* Nama Use Case : Melihat status pengajuan
* Aktor : Mahasiswa/TU
* Menggambarkan bagaimana Mahasiswa/TU meliaht status pengajuan acara (ditolak/disetujui/revisi).
* Relasi : -
* Kondisi Awal :Belum disetujui
* Kondisi Akhir : ada informasi ditolak/disetujui/revisi
* Alur Kejadian Normal:
1. Mahasiswa/TU masuk halaman lihat status pengajuan acara
2. Sistem menampilkan tabel status pengajuan acara
3. Selesai

# Fungsi 3: Melihat Publikasi acara
## Skenario : Melihat publikasi acara
* Kode Use Case : UC 3
* Nama Use Case : Melihat Publikasi acara
* Aktor : Mahasiswa/TU, Sekjur, Kajur
* Menggambarkan bagaimana Mahasiswa/TU meliaht status pengajuan acara (ditolak/disetujui/revisi).
* Relasi : -
* Kondisi Awal :Belum masuk sistem
* Kondisi Akhir : ada informasi mengenai acara - acara terpublikasi
* Alur Kejadian Normal:
1. Mahasiswa/TU masuk halaman home
2. Sistem menampilkan publikasi acara yang telah disetujui
3. Selesai

# Fungsi 4: Menanggapi Publikasi acara
## Skenario : Menanggapi Publikasi acara
* Kode Use Case : UC 4
* Nama Use Case : Menanggapi Publikasi acara
* Aktor: Sekjur, Kajur
* Menggambarkan bagaimana sekjur dan kajur menyetujui acara yang diajukan
* Relasi : -
* Kondisi Awal :acara yang diajukan belum disetujui
* Kondisi Akhir : acara disetujui/ditolak/revisi
* Alur Kejadian Normal:
1. Sekjur/Kajur masuk halaman persetujuan sekjur/kajur
2. Sistem menampilkan tabel berisi informasi lengkap mengenai acara yang diajukan beserta proposal
3. Sekjur/kajur memilih menu (ditolak/direvisi/disetujui)
4. Sistem menyimpan menu yang dipilih ke database
5. Selesai
# Fungsi 5: Melihat acara disetujui
## Skenario : Melihat acara disetujui
* Kode Use Case : UC 5
* Nama Use Case : Melihat acara disetujui
* Aktor: Sekjur, Kajur
* Menggambarkan bagaimana sekjur dan kajur melihat list acara yang telah disetujui
* Relasi : -
* Kondisi Awal :belum ada list
* Kondisi Akhir : ada tampilan list acara disetujui
* Alur Kejadian Normal:
1. Sekjur/Kajur masuk halaman list acara disetujui 
2. Sistem menampilkan tabel berisi daftar acara yang telah disetujui
5. Selesai

# Fungsi 6: Melihat log revisi acara
## Skenario : Melihat log revisi acara
* Kode Use Case : UC 6
* Nama Use Case : Melihat log revisi acara
* Aktor: Sekjur, Kajur
* Menggambarkan bagaimana sekjur/kajur melihat daftar pengajuan acara yang direvisi
* Relasi : -
* Kondisi Awal :belum ada list
* Kondisi Akhir : ada tampilan list acara direvisi
* Alur Kejadian Normal:
1. Sekjur/Kajur masuk halaman list acara revisi acar
2. Sistem menampilkan tabel berisi daftar acara yang direvisi 
5. Selesai
 
