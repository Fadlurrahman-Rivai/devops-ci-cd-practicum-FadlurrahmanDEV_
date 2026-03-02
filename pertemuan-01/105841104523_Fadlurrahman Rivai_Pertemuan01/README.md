# 📋 Laporan Praktikum Pertemuan 01
## DevOps Culture & Principles

---

## 👤 Identitas Mahasiswa

| Item | Keterangan |
|------|------------|
| **Nama** | Fadlurrahman Rivai |
| **NIM** | 105841104523 |
| **Kelas** | 5B |
| **Tanggal** | 2026-03-02 |

---

## 📚 Pemahaman DevOps

### Apa itu DevOps?

DevOps adalah singkatan dari **Development** dan **Operations**, sebuah pendekatan budaya dan praktik kerja yang menggabungkan tim pengembangan perangkat lunak (Development) dan tim operasional IT (Operations) untuk bekerja secara kolaboratif sepanjang siklus hidup software.
DevOps bukan hanya sekumpulan tools, melainkan sebuah **budaya kerja** yang berfokus pada:
- **Kolaborasi** antar tim
- **Otomatisasi** proses manual dan repetitif
- **Continuous Improvement** dalam setiap aspek delivery

### Mengapa DevOps Penting?

1. **Mempercepat Delivery** — Dengan otomatisasi CI/CD pipeline, software bisa di-deploy lebih cepat dan lebih sering.
2. **Meningkatkan Kualitas** — Automated testing membantu mendeteksi bug lebih awal sebelum masuk ke production.
3. **Mengurangi Risiko** — Deployment yang kecil dan sering mengurangi risiko dibanding deployment besar yang jarang.
4. **Kolaborasi Lebih Baik** — Dev dan Ops tidak lagi bekerja dalam silo, melainkan berbagi tanggung jawab.
5. **Feedback Loop Cepat** — Monitoring dan logging membantu tim mendapat umpan balik secara real-time tentang performa aplikasi.

### Contoh Perusahaan yang Menerapkan DevOps

Beberapa perusahaan besar yang sukses menerapkan DevOps adalah Netflix dan Amazon. Netflix menerapkan DevOps dengan menggunakan arsitektur microservices, di mana aplikasinya dipecah menjadi layanan-layanan kecil yang dapat dikembangkan dan dideploy secara independen. Mereka juga menerapkan Continuous Integration dan Continuous Deployment (CI/CD) sehingga setiap perubahan kode dapat secara otomatis dibangun, diuji, dan langsung dirilis ke production tanpa menunggu rilis besar. Selain itu, Netflix memanfaatkan cloud computing melalui AWS untuk memastikan sistem dapat melakukan auto-scaling dan tetap stabil meskipun diakses oleh jutaan pengguna di seluruh dunia. Netflix juga terkenal dengan praktik Chaos Engineering, yaitu menguji ketahanan sistem dengan sengaja menciptakan gangguan untuk memastikan layanan tetap berjalan dalam kondisi tidak terduga.

Amazon juga merupakan contoh perusahaan yang berhasil menerapkan DevOps. Amazon menggunakan pendekatan tim kecil yang dikenal dengan konsep “Two-Pizza Team”, di mana setiap tim cukup kecil untuk bergerak cepat dan mengambil keputusan secara mandiri. Mereka menerapkan continuous delivery sehingga dapat melakukan deployment secara sangat sering, bahkan dalam hitungan detik. Seluruh proses build, testing, dan deployment dilakukan secara otomatis untuk meminimalkan kesalahan manusia dan mempercepat waktu rilis fitur. Selain itu, Amazon menggunakan konsep Infrastructure as Code melalui layanan AWS, sehingga pengelolaan server dan infrastruktur dapat dilakukan secara otomatis dan konsisten. Dengan penerapan DevOps ini, Amazon mampu menghadirkan inovasi dengan cepat, menjaga stabilitas sistem, serta melayani pengguna dalam skala global.

---

## 🎯 Pemahaman Prinsip CALMS

| Prinsip | Penjelasan |
|---------|-----------|
| **C**ulture | Budaya kolaborasi antara tim Dev dan Ops |
| **A**utomation | Otomatisasi proses build, test, dan deployment |
| **L**ean | Menghilangkan proses yang tidak memberikan nilai (waste) |
| **M**easurement | Mengukur metrik performa, kualitas, dan kecepatan delivery |
| **S**haring | Berbagi pengetahuan, tools, dan tanggung jawab antar tim |


---

## 🔧 Setup Development Environment

### Versi Software

| Software | Versi |
|----------|-------|
| Git | 2.53.0 |
| Docker | 29.0.1 |

### Konfigurasi Git

```
user.name=FadlurrahmanDEV_
user.email=105841104523@student.unismuh.ac.id
```

### VS Code Extensions

_Belum diisi_

### GitHub Account

- Username: -

---

## 📸 Screenshots

| No | Screenshot | Keterangan |
|----|------------|------------|
| 1 | ![Git Version](screenshots/01-git-version.png) | Output git --version |
| 2 | ![Git Config](screenshots/02-git-config.png) | Output git config --list |
| 3 | ![Docker Version](screenshots/03-docker-version.png) | Output docker --version |
| 4 | ![Docker Hello World](screenshots/04-docker-hello-world.png) | Output docker run hello-world |
| 5 | ![VS Code](screenshots/05-vscode-extensions.png) | VS Code dengan extensions |

---



---

## ✅ Checklist

- [x] Git terinstall dan terkonfigurasi dengan benar
- [x] Docker dapat menjalankan container hello-world
- [x] VS Code terinstall dengan semua extensions yang diminta
- [x] Laporan ditulis dengan bahasa yang baik dan benar
- [x] Semua screenshot jelas dan terbaca

---

*Laporan ini dibuat pada Senin, 2 Maret 2026*
