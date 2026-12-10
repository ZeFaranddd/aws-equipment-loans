# Testing Evidence (Week 14)

Lingkungan: AWS Academy Sandbox, us-east-1. EC2 t3.micro + RDS MySQL 8.4 (db.t3.micro, Single-AZ).
Tanggal sesi: 10 Desember 2026

## 1. Uji Fungsional

| ID  | Skenario                           | Hasil diharapkan    | Hasil aktual | Bukti                                      |
| --- | ---------------------------------- | ------------------- | ------------ | ------------------------------------------ |
| F1  | GET /health                        | 200, db connected   | <isi>        | evidence/week14/10-functional-crud.txt     |
| F2  | POST /equipment                    | 201 + objek         | <isi>        | sama                                       |
| F3  | GET /equipment/{id}                | 200 + objek         | <isi>        | sama                                       |
| F4  | PUT /equipment/{id}                | 200 + objek terbaru | <isi>        | sama                                       |
| F5  | DELETE /equipment/{id}             | 200                 | <isi>        | sama                                       |
| F6  | GET /equipment/{id} setelah delete | 404                 | <isi>        | sama                                       |
| F7  | POST tanpa name                    | 400                 | <isi>        | evidence/week14/33-security-validation.txt |

## 2. Uji Persistensi

| ID  | Skenario              | Hasil diharapkan                       | Hasil aktual | Bukti                         |
| --- | --------------------- | -------------------------------------- | ------------ | ----------------------------- |
| P1  | Restart service API   | Data tetap ada                         | <isi>        | 20-persistence-restart.txt    |
| P2  | Reboot EC2            | Service otomatis hidup, data tetap ada | <isi>        | 21-persistence-reboot-ec2.png |
| P3  | Reboot RDS (opsional) | Data tetap ada, API pulih              | <isi>        | 22-persistence-reboot-rds.png |

## 3. Uji Keamanan

| ID  | Skenario                             | Hasil diharapkan                  | Hasil aktual | Bukti                       |
| --- | ------------------------------------ | --------------------------------- | ------------ | --------------------------- |
| S1  | RDS tidak public, 3306 dari luar     | Koneksi gagal                     | <isi>        | 30-security-ports.png       |
| S2  | db-sg hanya menerima dari web-sg     | Sumber 3306 = web-sg              | <isi>        | 03-security-groups.png      |
| S3  | Port 8000 terbuka, 3306 EC2 tertutup | 8000 True, 3306 False             | <isi>        | 30-security-ports.png       |
| S4  | Tidak ada secret di Git              | Scan bersih                       | <isi>        | 31-security-secret-scan.png |
| S5  | Payload SQL injection                | Disimpan sebagai teks, tabel utuh | <isi>        | 32-security-sqli.txt        |
| S6  | Input tidak valid                    | 400/404 terkendali                | <isi>        | 33-security-validation.txt  |

## 4. Failure dan Recovery

| ID  | Skenario                                      | Hasil diharapkan                                        | Waktu pulih | Bukti                          |
| --- | --------------------------------------------- | ------------------------------------------------------- | ----------- | ------------------------------ |
| R1  | Proses API di-kill                            | systemd menjalankan ulang otomatis                      | <isi>       | 40-recovery-crash.txt          |
| R2  | Database tidak terjangkau (aturan SG dihapus) | API gagal terkendali, pulih setelah aturan dikembalikan | <isi>       | 41-recovery-db-unreachable.txt |
| R3  | Data hilang, restore dari backup              | Data kembali dari dump                                  | <isi>       | 42-recovery-backup-restore.txt |

## 5. Kesimpulan dan Keterbatasan

-
