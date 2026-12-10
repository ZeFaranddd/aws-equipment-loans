# Deployment Plan: Equipment Loans API (Track A)

Lingkungan: AWS Academy Cloud Foundations Sandbox, region **us-east-1**.
Batasan Sandbox yang dipatuhi: EC2 `t3.micro`, EBS `gp2` (maks 35 GB), RDS MySQL tanpa Multi-AZ dan tanpa Enhanced Monitoring, RDS `db.t3.micro` `gp2`.
Semua resource dihapus otomatis saat sesi berakhir, sehingga langkah deployment di bawah dijalankan ulang setiap memulai sesi lab baru.

## Status Deployment (Sesi 10 Desember 2026)

| Resource | Nama | Status |
| -------- | ---- | ------ |
| Security Group web | `web-sg` | [x] |
| Security Group database | `db-sg` | [x] |
| RDS MySQL | `equipment-db` | [x] |
| EC2 Instance | `equipment-api-ec2` | [x] |
| Service API | `equipment-api` (`systemd` + Gunicorn) | [x] |
| Uji CRUD & Recovery | `scripts/test-crud.sh` + suite Week 14 | [x] |

* **Catatan sesi 10 Des 2026:** Endpoint RDS `equipment-db.cj1hpuxmmna0.us-east-1.rds.amazonaws.com` | Public IP EC2 `34.207.249.87`
* **Versi terpasang:** MySQL 8.4 (RDS), Amazon Linux 2023 dengan `python3` bawaan, Flask, Gunicorn, dan PyMySQL.

## Langkah Deployment

1. **Start Lab** sampai status *ready*, buka AWS Console, dan pastikan region berada di **us-east-1**.
2. **Security Group `web-sg`** (Default VPC):
   * Inbound: SSH (`22`) dari *My IP*, Custom TCP (`8000`) dari `0.0.0.0/0`.
3. **Security Group `db-sg`** (Default VPC):
   * Inbound: MySQL/Aurora (`3306`) dengan Source = `web-sg`.
4. **RDS MySQL**:
   * *Standard create*, MySQL 8.4.x, template *Dev/Test*, Single-AZ, identifier `equipment-db`, master username `admin`, kelas `db.t3.micro`, storage `gp2` 20 GB (*autoscaling off*), *Public access* **No**, security group `db-sg`, *Enhanced monitoring off*, initial database `equipmentdb`.
5. **EC2 Instance**:
   * Nama `equipment-api-ec2`, AMI Amazon Linux 2023, tipe `t3.micro`, key pair `vockey`, security group `web-sg`, *Auto-assign public IP: Enable*, root volume `gp2` 8 GB, IAM instance profile `LabInstanceProfile`.
6. Tunggu status RDS menjadi **Available**, salin *Endpoint*, lalu masuk ke EC2 via SSH (`ssh -i labsuser.pem ec2-user@<public-ip>`).
7. Di terminal EC2, clone repository dan jalankan skrip setup otomatis:
   ```bash
   sudo dnf install -y git
   sudo mkdir -p /opt/equipment-api && sudo chown ec2-user:ec2-user /opt/equipment-api
   git clone [https://github.com/ZeFaranddd/aws-equipment-loans.git](https://github.com/ZeFaranddd/aws-equipment-loans.git) /opt/equipment-api
   cd /opt/equipment-api
   read -s -p "DB password: " DB_PASSWORD; echo; export DB_PASSWORD
   DB_HOST=<endpoint-rds> bash deploy/ec2-setup.sh