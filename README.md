# Equipment Loans API on AWS

REST API peminjaman peralatan (Equipment Loans) yang berjalan di AWS: aplikasi Flask + Gunicorn di EC2 dengan database RDS MySQL (Track A). Proyek individu Cloud Computing (AWS) oleh **Farand Hafiz (24/540618/TK/60027)**: Week 12 (desain dan setup awal) dan Week 14 (deployment, pengujian, dan recovery).

- **Video demo & folder bukti:** https://drive.google.com/drive/folders/1jO_451BX5jjkh6t7Nphq4-WfNGNe1UDi?usp=sharing
- **Bukti pengujian:** [docs/TESTING.md](docs/TESTING.md) dan folder [docs/evidence/week14](docs/evidence/week14)
- **Rencana dan langkah deployment:** [deploy/DEPLOYMENT.md](deploy/DEPLOYMENT.md)

## Arsitektur (As-Built)

![Architecture](docs/architecture.png)

Alur request:

1. Client (PowerShell, curl, atau browser) mengirim HTTP request ke Public IP EC2 pada port 8000.
2. Service `equipment-api` (Gunicorn + Flask + PyMySQL, dijalankan oleh `systemd`) memproses request dan mengakses RDS MySQL pada port 3306 lewat jaringan privat VPC.
3. Respons JSON dikembalikan ke client.

Alasan pemilihan layanan dan *trade-offs*:

- **Amazon EC2 (`t3.micro`):** memberi kontrol penuh atas proses Gunicorn dan `systemd`, bebas masalah *cold start* untuk API yang aktif terus-menerus, serta kompatibel dengan batasan AWS Academy Sandbox (layanan serverless/container seperti Lambda, DynamoDB, dan ECR tidak diizinkan di lingkungan lab). *Trade-off*-nya memerlukan konfigurasi OS dan *service* secara manual.
- **Amazon RDS MySQL (`db.t3.micro`):** database terkelola yang memisahkan *state* data dari server aplikasi sehingga data tetap aman bila EC2 di-reboot atau diganti, sekaligus menyediakan *automated backup*. *Trade-off*-nya menggunakan konfigurasi Single-AZ untuk efisiensi biaya tahap pengembangan sehingga belum memiliki *failover* otomatis lintas zona.
- **Security Group berlapis:** `db-sg` hanya menerima trafik port 3306 yang berasal dari `web-sg`, dan RDS dikonfigurasi *Publicly accessible: No* sehingga tidak dapat dijangkau langsung dari internet.
- **`systemd` (`Restart=always`):** memastikan aplikasi pulih otomatis dalam hitungan detik apabila proses pekerja mengalami *crash* atau dihentikan paksa.

## Layanan AWS yang Digunakan

| Layanan | Konfigurasi | Fungsi |
|---|---|---|
| Amazon EC2 | `t3.micro`, Amazon Linux 2023 | Menjalankan API Flask + Gunicorn |
| Amazon RDS | MySQL 8.4, `db.t3.micro`, Single-AZ, Public access: No | Penyimpanan data relasional (`equipmentdb`) |
| VPC default + Security Group | `web-sg` (SSH 22 dari IP pemilik, TCP 8000), `db-sg` (MySQL 3306 dari `web-sg`) | Isolasi jaringan dan kontrol akses |

## Endpoint API

| Method | Path | Deskripsi | Respons sukses |
|---|---|---|---|
| GET | `/health` | Status service dan koneksi database | 200 |
| POST | `/equipment` | Tambah peralatan (`name` wajib) | 201 |
| GET | `/equipment` | Daftar seluruh peralatan | 200 |
| GET | `/equipment/{id}` | Detail peralatan berdasarkan ID | 200 (404 bila tidak ada) |
| PUT | `/equipment/{id}` | Ubah data atau status peminjaman peralatan | 200 |
| DELETE | `/equipment/{id}` | Hapus data peralatan | 200 |

Contoh penggunaan:

```bash
curl -X POST http://<IP-EC2>:8000/equipment \
  -H "Content-Type: application/json" \
  -d '{"name":"Proyektor Epson","category":"Elektronik"}'