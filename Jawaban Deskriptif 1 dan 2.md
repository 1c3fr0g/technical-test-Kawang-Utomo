# Test Integration Analyst - PT. XYZ (Aplikasi Pinjaman Online)

Repo ini berisi jawaban untuk dua soal test.

- Soal 1 ada di bagian bawah README ini, gambarnya di `Jawaban No 1.png`
- Soal 2 ada di `Jawaban No 2_Specifation API untuk Loan Application.json`

---

## Soal 1 - Deskripsi Diagram

![Architecture flow](<Jawaban No 1.png>)

### Arti setiap gambar

| Gambar | Arti | Peran dalam aplikasi pinjol |
|---|---|---|
| Service Worker (ikon gear) | Proses yang jalan di belakang layar, terpisah dari request utama | Mengerjakan tugas async seperti retry callback, kirim notifikasi, dan job terjadwal supaya mobile app tidak menunggu lama |
| Tiga ikon Spring Boot (dalam satu kotak) | Service backend berbasis Java Spring Boot, ada tiga unit | Tempat business logic seperti pengajuan pinjaman, scoring, pencairan, dan pembayaran cicilan |
| Diagram SOA | Service Oriented Architecture | Sistem dipecah jadi service yang berdiri sendiri dan saling bicara lewat API |
| Core Banking System | Sistem inti bank yang menyimpan rekening, saldo, dan transaksi | Sumber data resmi untuk pencairan dana dan pencatatan pembayaran |
| OpenAPI 3.1 | Standar dokumentasi dan kontrak REST API | Mendefinisikan endpoint, format request, response, dan error sebelum coding dimulai |
| Kibana | Tools visualisasi log dari Elastic stack | Memantau log dan error service, berguna untuk troubleshooting dan audit |
| Jenkins (ikon bapak berdasi) | Tools CI/CD | Otomatis build, test, dan deploy service ke environment |

Catatan saya soal ikon merah dengan panah melingkar di samping logo Spring. Ikon ini kurang jelas di PDF. Saya membacanya sebagai penanda platform container atau instance service yang bisa di-scale, tapi sebaiknya dicek ulang dengan zoom ke gambar aslinya sebelum submit.

### Deskripsi alur

Diagram ini menggambarkan arsitektur backend untuk aplikasi pinjaman online milik PT. XYZ. Pusatnya ada di sekelompok service Spring Boot yang disusun dengan pendekatan SOA. Artinya, fungsi aplikasi tidak ditumpuk dalam satu aplikasi besar, tetapi dibagi ke beberapa service kecil. Tiga ikon yang berjejer bisa dibaca sebagai tiga service berbeda, misalnya service user, loan, dan repayment, atau sebagai tiga replika dari service yang sama untuk menahan beban yang lebih besar.

Alurnya dimulai dari mobile app. Saat nasabah mengajukan pinjaman, app mengirim request ke backend. Bentuk request dan response itu sudah disepakati lebih dulu lewat dokumen OpenAPI 3.1, sehingga tim mobile dan tim backend bisa bekerja paralel dengan acuan yang sama. Request lalu diproses oleh service Spring Boot, yang menjalankan validasi dan business logic. Bila perlu data rekening atau transaksi keuangan, misalnya saat pencairan dana atau mencatat pembayaran cicilan, service akan memanggil Core Banking System sebagai sumber data utama bank.

Pekerjaan yang tidak perlu langsung dijawab ke user, seperti kirim notifikasi, retry saat core banking sedang lambat, atau proses terjadwal, diserahkan ke service worker. Dengan begitu respon ke aplikasi tetap cepat dan sistem lebih tahan saat ada gangguan.

Di sisi operasional, Jenkins mengurus pipeline CI/CD sehingga setiap perubahan kode di-build, dites, lalu di-deploy secara otomatis dan konsisten. Sementara Kibana dipakai untuk membaca log dari semua service di satu tempat, jadi tim bisa cepat melacak error dan memantau kesehatan sistem. Untuk fintech, log yang rapi juga penting untuk kebutuhan audit dan kepatuhan regulasi.

---

## Soal 2 - Spesifikasi API

Fitur yang saya pilih adalah pengajuan pinjaman (loan application). Spesifikasi lengkap (format OpenAPI 3.1 dalam JSON) ada di file [Jawaban No 2_Specifation API untuk Loan Application.json](<Jawaban No 2_Specifation API untuk Loan Application.json>). Bisa dibuka di [Swagger Editor](https://editor.swagger.io).

| Method | Endpoint | Fungsi |
|---|---|---|
| POST | `/v1/loans/applications` | Ajukan pinjaman baru |
| GET | `/v1/loans/applications` | Lihat daftar pengajuan milik user, bisa difilter dengan `?status=` |
| GET | `/v1/loans/applications/{id}` | Lihat detail dan status satu pengajuan |
| PUT | `/v1/loans/applications/{id}` | Ubah data pengajuan selama status masih SUBMITTED |

Beberapa catatan desain

- Autentikasi memakai Bearer JWT.
- Nominal memakai integer dalam Rupiah supaya tidak ada masalah pembulatan.
- Status pengajuan ada tiga, yaitu SUBMITTED, APPROVED, dan REJECTED.
- Error dikembalikan dengan format sama di semua endpoint, berisi `code` dan `message`.
