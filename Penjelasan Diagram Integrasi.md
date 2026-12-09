# Analisis diagram integrasi aplikasi pinjaman online PT XYZ

Technical Assessment – Integration Analyst | Soal 1  
[Diagram pada halaman 1 dokumen assessment](diagram-assessment.png)

## 1. Gambaran umum

PT XYZ ingin menambah fitur pinjaman online ke aplikasi selulernya. Dalam rancangan saya, layanan di sisi server, atau backend, menyimpan pengajuan dan menyediakan data status. Tim kredit PT XYZ menentukan keputusan. Jika pengajuan lanjut ke pencairan, bank mengonfirmasi hasil transfer.

Diagram soal memperlihatkan komponen tanpa panah penghubung. Alur dan pembagian tugas di bawah mengikuti asumsi yang saya pilih dari gambar tersebut.

## 2. Peran setiap komponen

### Spring dan OpenShift

Saya membaca tiga pasangan logo itu sebagai tiga salinan aktif (*instance*) dari satu layanan Spring. Ketiganya menjalankan kode yang sama. OpenShift menjalankan layanan dalam kontainer dan membagi permintaan ke salinan yang siap melayani. Jika satu salinan berhenti, salinan lain bisa tetap melayani selama kapasitasnya cukup.

Ketiga salinan memakai penyimpanan yang sama. Misalnya, salinan pertama menerima pengajuan, lalu salinan kedua melayani permintaan cek status. Nasabah tetap melihat pengajuan yang sama. [Dokumentasi Spring Boot](https://spring.io/projects/spring-boot/) · [Dokumentasi Red Hat OpenShift](https://www.redhat.com/en/technologies/cloud-computing/openshift)

### Service Worker

Saya menempatkan Service Worker di server untuk memproses pencairan di belakang layar. Setelah nasabah menyetujui perjanjian dan syarat pencairan terpenuhi, backend memasukkan pekerjaan ke antrean. Worker mengambil pekerjaan itu, meminta transfer ke bank, lalu meneruskan hasilnya ke backend. Sambil menunggu hasil bank, aplikasi menampilkan “Pencairan sedang diproses”.

### SOA dan integrasi ke bank

Dalam pendekatan SOA (*Service-Oriented Architecture*), tiap layanan punya tugas dan aturan pertukaran data yang jelas. Backend PT XYZ mengurus pengajuan. Layanan bank menyediakan fungsi transfer dan cek status transaksi. Kontrak API menjelaskan data yang perlu dikirim, respons yang akan diterima, dan cara membaca kesalahan. Adaptor di sisi PT XYZ menyesuaikan data dengan format bank. [Penjelasan SOA dari IBM](https://www.ibm.com/think/topics/soa)

Saya memilih REST API lewat HTTPS dengan format JSON untuk koneksi ke bank mitra. Worker memakai adaptor untuk meminta transfer dan mengecek statusnya. Integrasi pembayaran ini mengacu pada Standar Nasional Open API Pembayaran (SNAP). [Standar SNAP dari Bank Indonesia](https://www.bi.go.id/id/layanan/standar/snap/default.aspx)

### Core Banking System

Saya mengasumsikan API bank meneruskan permintaan transfer ke Core Banking, sistem inti yang mencatat transaksi bank. PT XYZ mengaitkan ID pengajuan dengan nomor referensi transaksi. Aplikasi baru menampilkan status “Dicairkan” setelah API bank mengonfirmasi transfer berhasil. Selama hasilnya belum pasti, statusnya tetap “Pencairan sedang diproses”. [Penjelasan Core Banking dari IBM](https://www.ibm.com/think/topics/core-banking)

### OpenAPI 3.1

Saya memakai OpenAPI 3.1 untuk mendokumentasikan semua API HTTP dalam rancangan ini. Cakupannya meliputi API aplikasi seluler, API internal PT XYZ, dan API untuk integrasi ke bank. Tim aplikasi, backend, dan pengujian memakai dokumen yang sama untuk membaca alamat API, format data, serta kode status.

Koneksi ke bank mengikuti kontrak resmi mitra, termasuk cara autentikasinya. Struktur pesan untuk antrean dicatat dalam kontrak pesan tersendiri. [Spesifikasi OpenAPI 3.1](https://spec.openapis.org/oas/v3.1)

### Kibana

Tim operasional memakai Kibana untuk membaca catatan sistem atau log. Misalnya, saat pencairan tertahan, tim mencari ID penelusuran yang sama di log backend dan worker. Catatan itu membantu tim melihat kapan worker menghubungi bank dan apakah bank sudah merespons. [Panduan Kibana Discover](https://www.elastic.co/docs/explore-analyze/discover)

### Jenkins

Jenkins membantu tim merilis pembaruan aplikasi secara otomatis. Saat kode berubah, Jenkins menjalankan tahap *build* dan pengujian. Jika pengujian lulus, Jenkins bisa membuat paket kontainer (*image*) dan memasang versi baru ke OpenShift. [Panduan rilis dengan Jenkins Pipeline](https://www.jenkins.io/doc/pipeline/tour/deployment/index.html)

## 3. Alur dari pengajuan sampai pencairan

Alurnya dimulai saat nasabah mengirim pengajuan dan mendapat nomor untuk mengecek status. Jika tim kredit menyetujui pengajuan, aplikasi menampilkan penawaran dan perjanjian kredit. Setelah nasabah menyetujuinya dan syarat pencairan terpenuhi, PT XYZ meminta bank mencairkan dana.

```mermaid
sequenceDiagram
    actor N as Nasabah
    participant B as Aplikasi mobile dan backend PT XYZ
    participant K as Tim kredit PT XYZ
    participant W as Worker server dan adaptor
    participant A as API bank
    participant C as Core Banking

    N->>B: Kirim pengajuan
    B->>B: Validasi dan simpan pengajuan
    B-->>N: Tampilkan nomor dan status pengajuan
    B->>K: Teruskan pengajuan untuk dinilai
    K-->>B: Catat keputusan kredit
    alt Disetujui
        B-->>N: Tampilkan penawaran
        N->>B: Terima penawaran dan setujui perjanjian
        B->>W: Jadwalkan pencairan
        W->>A: Minta transfer dengan referensi transaksi
        A->>C: Proses dan catat transfer
        C-->>A: Hasil transaksi
        A-->>W: Kembalikan status bank
        W->>B: Teruskan hasil pencairan
        N->>B: Cek status pengajuan
        B-->>N: Tampilkan status terakhir
    else Ditolak
        B-->>N: Tampilkan status ditolak
    end
```

### Saat bank belum mengonfirmasi pencairan

Jika koneksi putus setelah worker meminta transfer, bank bisa saja sudah mencatat transaksi. Worker mengecek status lewat API dengan nomor referensi yang sama. Jika API belum bisa memastikan hasilnya, PT XYZ mencocokkan transaksi dengan catatan bank sebelum mencoba lagi. Setiap pengiriman ulang mengikuti aturan bank agar satu pencairan tidak menghasilkan dua transfer.

### Hubungan antarkomponen di diagram

Tabel ini menunjukkan siapa yang mengirim permintaan, menerima hasil, atau membantu tim menjalankan layanan. Aplikasi seluler, antrean, adaptor, dan API bank melengkapi alur yang saya usulkan.

| Hubungan | Cara kerjanya |
| --- | --- |
| Aplikasi seluler → Spring di OpenShift | Aplikasi mengirim pengajuan dan mengecek status. Salah satu salinan Spring melayani permintaan itu. |
| Backend Spring → antrean → Service Worker | Backend memasukkan pekerjaan pencairan ke antrean. Worker mengambilnya, lalu mengirim hasil pemrosesan kembali ke backend. |
| Service Worker → adaptor → API bank → Core Banking | Adaptor meneruskan permintaan sesuai kontrak API bank. Core Banking memproses transfer dan hasilnya kembali ke worker lewat API bank. |
| OpenAPI 3.1 mendokumentasikan API HTTP | Tim menggunakan kontrak ini untuk menyepakati data wajib, status, dan respons kesalahan pada API aplikasi, API internal, dan integrasi bank. |
| Backend dan worker → pengumpulan log → Kibana | Kedua komponen mencatat ID penelusuran yang sama. Tim operasional mencari ID itu di Kibana untuk memeriksa jalannya proses. |
| Jenkins → OpenShift | Saat rilis, Jenkins membangun dan menguji layanan. OpenShift menjalankan versi yang siap dipasang. |

## 4. Asumsi yang saya pakai

| Bagian | Pilihan saya |
| --- | --- |
| Tiga pasangan OpenShift dan Spring | Tiga salinan aktif dari satu layanan dengan penyimpanan bersama. |
| Service Worker | Berjalan di server untuk memproses pencairan dan mengecek hasil transfer di belakang layar. |
| Koneksi ke bank | REST API lewat HTTPS dengan format JSON. API pembayaran mengacu pada SNAP. |
| Cakupan OpenAPI 3.1 | Semua API HTTP dalam rancangan. Integrasi eksternal mengikuti kontrak resmi bank mitra. |
| Penyimpanan, keputusan, dan pencairan | Backend PT XYZ menyimpan pengajuan dan memperbarui statusnya. Tim kredit PT XYZ menentukan keputusan. Bank mengonfirmasi hasil transfer lewat API. |
