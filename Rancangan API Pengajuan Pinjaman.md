# Rancangan API pengajuan pinjaman PT XYZ

Technical Assessment – Integration Analyst | Soal 2  
[Kontrak API pengajuan dalam OpenAPI 3.1](pengajuan-pinjaman.openapi.yaml) · [Analisis diagram integrasi PT XYZ](Penjelasan%20Diagram%20Integrasi.md)

## 1. Pengajuan dan pelacakan status

Saya memilih fitur pengajuan pinjaman dan cek status. Begitu backend menyimpan pengajuan, aplikasi mendapat nomor untuk melacaknya. Tim kredit bisa menilai pengajuan setelah itu. Jika koneksi terputus saat pengiriman, aplikasi bisa meneruskan pengajuan yang sama tanpa membuat pengajuan ganda.

Saya menulis kontrak dalam format YAML OpenAPI 3.1. Tim aplikasi, backend, dan pengujian bisa membukanya di Swagger Editor untuk membaca definisi yang sama. [Spesifikasi OpenAPI 3.1](https://spec.openapis.org/oas/v3.1.2.html)

Rancangan ini mencakup satu produk contoh, dari pengajuan sampai keputusan kredit. Penerimaan penawaran, persetujuan perjanjian, dan pencairan masuk tahap berikutnya. Nominal, pilihan tenor, alamat API, dan batas waktu pengiriman ulang adalah asumsi saya untuk asesmen ini.

## 2. Kontrak API untuk aplikasi seluler

| Alamat API (*endpoint*) | Respons berhasil | Kapan dipakai |
| --- | --- | --- |
| `POST /v1/loan-applications` | `201 Created` dan header `Location` | Mengirim pengajuan dan mendapat nomor untuk mengecek status. |
| `GET /v1/loan-applications/{applicationId}` | `200 OK` | Membaca data pengajuan dan status terakhir, termasuk saat tim kredit menolaknya. |

Saya memilih `201 Created` karena backend sudah menyimpan pengajuan saat memberi respons. Header `Location` memberi alamat untuk membaca pengajuan itu. Nasabah sudah bisa melacaknya sambil menunggu keputusan kredit. [Arti status HTTP 201 di RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html#name-201-created)

### Contoh permintaan dan respons pengajuan

```http
POST /v1/loan-applications HTTP/1.1
Host: api.ptxyz.example
Authorization: Bearer <access_token>
Idempotency-Key: c0248e6e-935a-41e7-8846-8c9047944c09
Content-Type: application/json

{
  "productCode": "PERSONAL_LOAN",
  "requestedAmount": 10000000,
  "tenorMonths": 12
}
```

```http
HTTP/1.1 201 Created
Location: /v1/loan-applications/8b07126c-2b07-4bee-8dc9-b8348fb53b17
Content-Type: application/json
Cache-Control: no-store

{
  "applicationId": "8b07126c-2b07-4bee-8dc9-b8348fb53b17",
  "status": "SUBMITTED",
  "submittedAt": "2026-12-08T03:30:00Z"
}
```

| Kolom data | Aturan dalam contoh ini |
| --- | --- |
| `productCode` | Wajib. Nilainya `PERSONAL_LOAN`. |
| `requestedAmount` | Wajib. Bilangan bulat dalam rupiah, dari Rp1 juta sampai Rp25 juta. |
| `tenorMonths` | Wajib. Pilih jangka waktu 6, 12, 18, atau 24 bulan. |

Backend membaca identitas nasabah dari token akses. Aplikasi hanya perlu mengirim kode produk, nominal, dan jangka waktu. Respons `GET` memuat ketiga data itu serta mata uang (`currency`) dan status (`status`). Respons ini juga memuat waktu pengajuan (`submittedAt`) dan waktu perubahan status terakhir (`statusUpdatedAt`) dalam UTC. Nominal dalam respons adalah nominal pengajuan. Rincian penawaran menyusul jika tersedia.

## 3. Status pengajuan dan keputusan kredit

| Status API | Teks untuk nasabah | Kapan berubah |
| --- | --- | --- |
| `SUBMITTED` | Pengajuan diterima | Backend sudah menyimpan pengajuan. |
| `UNDER_REVIEW` | Pengajuan sedang diperiksa | Tim kredit mulai memeriksa pengajuan. |
| `APPROVED` | Pengajuan disetujui | Tim kredit menyetujui pengajuan. |
| `REJECTED` | Pengajuan ditolak | Tim kredit menolak pengajuan. |

Urutannya `SUBMITTED` → `UNDER_REVIEW` → `APPROVED` atau `REJECTED`. Backend PT XYZ menyimpan status. Tim kredit PT XYZ menentukan keputusan. Jika proses penilaian tertunda, backend mempertahankan status terakhir sampai pemeriksaan bisa dilanjutkan.

Aplikasi meminta status saat nasabah membuka atau memuat ulang halaman. Jika aplikasi memeriksa status secara berkala, pemeriksaan berhenti saat keputusan tersedia. Saat API meminta jeda lewat `Retry-After`, aplikasi menunggu sesuai waktu yang tercantum.

## 4. Pengiriman ulang tanpa pengajuan ganda

Bayangkan backend sudah menyimpan pengajuan, lalu koneksi putus sebelum respons sampai ke aplikasi. Saat nasabah memilih **Coba lagi**, aplikasi mengirim ulang data dan `Idempotency-Key` yang sama. Kunci ini membantu backend mengenali pengiriman ulang. Backend mengembalikan nomor pengajuan yang sudah ada, meskipun salinan Spring lain yang menerima permintaan kedua.

Contoh pesan untuk nasabah saat hasil pengiriman belum diketahui.

> Kami belum bisa memastikan apakah pengajuan kamu sudah tersimpan. Pilih **Coba lagi** untuk melanjutkan pengajuan yang sama.

```mermaid
sequenceDiagram
    participant M as Aplikasi mobile
    participant A as Spring instance A
    participant D as Penyimpanan bersama
    participant B as Spring instance B
    participant W as Worker server

    M->>A: POST dengan key K
    A->>D: Simpan pengajuan, catatan key, dan event dalam satu transaksi
    A--xM: Respons hilang karena koneksi putus
    M->>B: POST ulang, key K dan data sama
    B->>D: Cari hasil untuk nasabah dan key K
    D-->>B: Nomor pengajuan dan respons awal
    B-->>M: 201 dan Location yang sama
    W->>D: Ambil atau terima event pengajuan tersimpan
    W->>W: Teruskan tugas pemeriksaan satu kali secara logis
    M->>B: GET pengajuan
    B-->>M: Status terbaru
```

### Cara backend mengenali pengiriman ulang

Aplikasi membuat satu kunci acak, misalnya UUID, untuk setiap pengajuan. Aplikasi menyimpan kunci dan data kiriman selama hasilnya belum diketahui. Aplikasi bisa menonaktifkan tombol kirim sementara. Backend tetap harus siap jika dua permintaan masuk bersamaan.

Ketiga salinan Spring memakai basis data yang sama. Aturan unik di basis data memastikan satu pasangan ID nasabah dan kunci hanya bisa tercatat sekali untuk operasi ini. Backend membandingkan nilai data yang sudah lolos pemeriksaan. Perbedaan urutan properti JSON tidak mengubah hasil perbandingan.

| Kondisi | Respons backend dan tindakan aplikasi |
| --- | --- |
| Kunci dan data sama, pengajuan sudah tersimpan | Backend mengembalikan `201`, isi respons awal, dan `Location` yang sama selama 24 jam sejak pengajuan tersimpan. Aplikasi memakai `GET` untuk melihat status terbaru. |
| Pengiriman pertama masih berjalan saat batas tunggu server habis | Backend mengembalikan `409 REQUEST_IN_PROGRESS`. Aplikasi menunggu sebentar, lalu mengirim ulang dengan kunci dan data yang sama. |
| Kunci sudah tercatat, tetapi data berbeda | Backend mengembalikan `409 IDEMPOTENCY_KEY_REUSED`. Aplikasi memakai kunci baru jika nasabah memang ingin membuat pengajuan baru. |
| Data tidak lolos pemeriksaan sebelum pengajuan tersimpan | Backend belum mencatat kunci sebagai terpakai. Aplikasi bisa mengirim kembali data setelah nasabah memperbaikinya. |
| Lewat 24 jam dan hasil pengiriman masih belum jelas | Aplikasi tidak otomatis membuat pengajuan baru. Hasil pengiriman sebelumnya perlu dipastikan lebih dulu. |

### Cara worker menerima tugas pemeriksaan

Backend menyimpan pengajuan, catatan kunci, dan catatan untuk mengirim tugas pemeriksaan dalam satu transaksi basis data. Pola ini disebut *transactional outbox*. Jika pengiriman tugas gagal, catatannya masih tersimpan dan bisa dikirim lagi.

Setiap pesan tugas membawa ID yang unik. Worker mencatat ID itu saat membuat tugas pemeriksaan. Jika pesan yang sama datang dua kali, worker hanya membuat satu tugas.

## 5. Kesalahan dan keamanan data

| Respons | Contoh | Tindakan aplikasi |
| --- | --- | --- |
| `400` | Backend tidak bisa membaca JSON, header wajib hilang atau salah format, atau format ID salah | Perbaiki cara aplikasi menyusun permintaan. |
| `415` | Aplikasi memakai format selain `application/json` | Kirim isi permintaan sebagai JSON. |
| `401` | Token akses tidak ada, kedaluwarsa, atau tidak valid | Perbarui sesi atau minta nasabah masuk lagi. |
| `403` | Token valid, tetapi tidak memuat izin yang dibutuhkan | Tampilkan bahwa akses tidak tersedia. |
| `404` | ID pengajuan tidak ditemukan atau milik nasabah lain | Tampilkan pesan yang sama untuk keduanya. |
| `409` | Backend masih memproses kunci, atau kunci sudah dipakai dengan data berbeda | Baca `code` untuk menentukan apakah aplikasi perlu menunggu atau berhenti mengirim. |
| `422` | Nominal di luar batas atau jangka waktu tidak tersedia | Tandai kolom yang perlu diperbaiki dan jelaskan pilihannya. |
| `429` / `503` | Aplikasi mencapai batas permintaan, atau API sementara tidak tersedia | Tunggu sesuai `Retry-After`. Untuk `POST`, gunakan kunci dan data yang sama. |
| `500` atau koneksi putus | Aplikasi belum mengetahui hasil pengiriman | Coba lagi dengan jeda yang makin panjang. Gunakan kunci dan data yang sama dalam batas pengiriman ulang. |

Respons kesalahan memakai `application/problem+json`. Aplikasi membaca `code` untuk memilih tindakan yang sesuai. Jika data perlu diperbaiki, `errors[].pointer` menunjukkan kolomnya, misalnya `/requestedAmount`. Saat nasabah melapor, tim bisa memakai `traceId` untuk mencari catatan permintaannya di Kibana. [Format respons kesalahan di RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html)

Aplikasi memakai OAuth 2.0 Authorization Code dengan PKCE untuk proses masuk. Pada setiap permintaan, backend memeriksa izin `loan-applications:write` atau `loan-applications:read` sesuai endpoint. Saat nasabah mengecek status, backend juga memastikan pengajuan itu milik nasabah yang identitasnya tercantum dalam token. [Panduan OAuth 2.0 untuk aplikasi seluler di RFC 8252](https://www.rfc-editor.org/rfc/rfc8252.html)

API mengirim `Cache-Control: no-store` agar respons tidak disimpan di cache. Log memuat ID penelusuran, ID pengajuan jika sudah tersedia, nama operasi, dan hasilnya. Backend tidak mencatat token atau isi formulir lengkap.

## 6. Skenario uji saat implementasi

| Skenario | Hasil yang diharapkan |
| --- | --- |
| Aplikasi pertama kali mengirim data yang valid | Backend mengembalikan `201` dan `Location`. Backend membuat satu pengajuan yang bisa langsung dibaca. |
| Dua salinan Spring menerima permintaan dengan kunci dan data yang sama | Backend membuat satu pengajuan. Jika permintaan kedua mendapat `REQUEST_IN_PROGRESS`, pengiriman ulang mendapat ID yang sama. |
| Koneksi putus sesaat setelah backend menyimpan pengajuan | Backend mengembalikan ID yang sama saat aplikasi mengirim ulang, termasuk jika salinan Spring lain yang menerima permintaan. |
| Worker menerima pesan pengajuan dua kali setelah kembali aktif | Worker hanya membuat satu tugas pemeriksaan untuk pesan itu. |
| Nasabah mencoba membaca pengajuan milik nasabah lain | API mengembalikan `404` dengan kode dan pesan yang sama seperti saat ID tidak ditemukan. |
| Tim kredit menolak pengajuan | `GET` tetap `200` dan `status` menjadi `REJECTED`. |
| Sistem penilaian terganggu setelah pengajuan tersimpan | Nasabah masih bisa mengecek status. Backend mempertahankan status terakhir sampai penilaian bisa dilanjutkan. |
