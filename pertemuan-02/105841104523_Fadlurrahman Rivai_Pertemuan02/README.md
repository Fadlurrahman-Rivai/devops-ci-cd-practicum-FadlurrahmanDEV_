# 🐳 Laporan Praktikum Pertemuan 02
## Docker Fundamentals — Kontainerisasi Aplikasi

---

## 👤 Identitas Mahasiswa

| Item | Keterangan |
|------|------------|
| **Nama** | Rifki Nur Fahrezi Ahmad |
| **NIM** | 105841104723 |
| **Tanggal** | 26 Februari 2026 |

---

## 📚 Pemahaman Docker

### Apa itu Docker?

Docker adalah platform open-source yang digunakan untuk mengembangkan, mengirim, dan menjalankan aplikasi dalam sebuah **container**. Container adalah unit standar perangkat lunak yang mengemas kode aplikasi beserta semua dependensinya sehingga aplikasi dapat berjalan dengan konsisten di berbagai environment. Berbeda dengan Virtual Machine (VM), container tidak memerlukan Guest OS tersendiri karena berbagi kernel dengan host OS, sehingga lebih ringan, lebih cepat start-up, dan lebih hemat resource.

### Komponen Utama Docker

1. **Docker Images** — Template read-only yang berisi instruksi untuk membuat container. Image bisa dibuat menggunakan Dockerfile dan berisi semua yang diperlukan untuk menjalankan aplikasi (kode, runtime, library, environment variables, dan konfigurasi).

2. **Docker Containers** — Instance yang berjalan dari sebuah Docker Image. Container adalah lingkungan terisolasi yang menjalankan aplikasi. Container bisa dibuat, dimulai, dihentikan, dipindahkan, dan dihapus menggunakan Docker CLI.

3. **Docker Registry** — Tempat untuk menyimpan dan mendistribusikan Docker Images. Docker Hub adalah registry publik yang paling umum digunakan, namun bisa juga menggunakan private registry.

### Perbedaan Docker vs Virtual Machine

| Aspek | Docker Container | Virtual Machine |
|-------|-----------------|-----------------|
| **Ukuran** | Ringan (MB) | Berat (GB) |
| **Startup** | Detik | Menit |
| **OS** | Berbagi kernel host | Memiliki Guest OS sendiri |
| **Isolasi** | Process-level | Full hardware-level |
| **Performa** | Near-native | Overhead karena hypervisor |
| **Portabilitas** | Sangat portable | Terbatas |

---

## 🔧 Task 1: Eksplorasi Docker Dasar

### Commands yang Dijalankan

```bash
# 1. Pull image nginx alpine
docker pull nginx:alpine

# 2. Jalankan container dengan nama dan port mapping
docker run -d --name web-praktikum -p 8080:80 nginx:alpine

# 3. Lihat container yang berjalan
docker ps

# 4. Lihat logs container
docker logs web-praktikum

# 5. Masuk ke dalam container
docker exec -it web-praktikum sh

# Di dalam container:
ls -la /usr/share/nginx/html
cat /etc/nginx/nginx.conf
exit

# 6. Stop dan hapus container


```

### Screenshot

| No | Screenshot | Keterangan |
|----|------------|------------|
| 1 | ![Container Running](screenshots/01-container-running.png) | Output `docker ps` saat container berjalan |
| 2 | ![Nginx Browser](screenshots/02-nginx-browser.png) | Tampilan browser mengakses nginx di localhost:8080 |
| 3 | ![Docker Logs](screenshots/03-docker-build.png) | Output dari `docker logs` |

---

## 📄 Task 2: Membuat Docker Image

### Struktur Proyek

```
task2-dockerfile/
├── Dockerfile
└── app/
    └── index.html
```

### Isi Dockerfile

```dockerfile
# Gunakan nginx alpine sebagai base image
FROM nginx:alpine

# Copy file HTML ke direktori nginx
COPY app/index.html /usr/share/nginx/html/index.html

# Expose port 80
EXPOSE 80

# Command default nginx
CMD ["nginx", "-g", "daemon off;"]
```

### Penjelasan Dockerfile

| Instruksi | Penjelasan |
|-----------|------------|
| `FROM nginx:alpine` | Menggunakan image nginx versi alpine sebagai base image, karena ukurannya kecil dan ringan |
| `COPY app/index.html ...` | Menyalin file `index.html` dari folder `app/` di host ke direktori default nginx di dalam container |
| `EXPOSE 80` | Mendokumentasikan bahwa container akan menggunakan port 80 |
| `CMD ["nginx", "-g", "daemon off;"]` | Menjalankan nginx di foreground agar container tidak langsung exit |

### Build dan Run

```bash
# Build image
docker build -t praktikum-docker:v1 .

# Jalankan container
docker run -d -p 8080:80 --name praktikum-web praktikum-docker:v1

# Akses di browser: http://localhost:8080
```

### Screenshot

| No | Screenshot | Keterangan |
|----|------------|------------|
| 3 | ![Docker Build](screenshots/03-docker-build.png) | Output proses `docker build` |
| 4 | ![Custom Image](screenshots/04-custom-image.png) | Output `docker images` menampilkan image yang dibuat |
| 5 | ![Browser](screenshots/05-app-browser.png) | Tampilan browser hasil deployment |

---

## 🐙 Task 3: Docker Compose Multi-Container

### Isi docker-compose.yml

```yaml
version: '3.8'

services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    volumes:
      - ./app:/usr/share/nginx/html:ro
    depends_on:
      - api
    networks:
      - praktikum-net

  api:
    image: httpd:alpine
    ports:
      - "8081:80"
    networks:
      - praktikum-net

  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: praktikum
      POSTGRES_PASSWORD: devops123
      POSTGRES_DB: praktikum_db
    volumes:
      - db_data:/var/lib/postgresql/data
    networks:
      - praktikum-net

networks:
  praktikum-net:
    driver: bridge

volumes:
  db_data:
```

### Penjelasan Docker Compose

- **Service `web`**: Menggunakan image `nginx:alpine` untuk melayani halaman HTML statis. Port 8080 di host di-mapping ke port 80 di container. Volume local `./app` di-mount sebagai read-only ke direktori html nginx.

- **Service `api`**: Menggunakan image `httpd:alpine` (Apache HTTP Server) sebagai API service. Dapat diakses melalui port 8081 di host.

- **Service `db`**: Menggunakan image `postgres:15-alpine` sebagai database. Environment variable diatur untuk user, password, dan nama database. Data disimpan di named volume `db_data` agar persisten.

- **Network `praktikum-net`**: Semua service terhubung dalam satu bridge network sehingga dapat berkomunikasi satu sama lain menggunakan nama service.

### Menjalankan Docker Compose

```bash
# Jalankan semua services
docker compose up -d

# Cek status
docker compose ps

# Lihat logs
docker compose logs -f

# Akses web: http://localhost:8080
# Akses api: http://localhost:8081

# Cleanup
docker compose down -v
```

### Screenshot

| No | Screenshot | Keterangan |
|----|------------|------------|
| 5 | ![Compose PS](screenshots/05-compose-ps.png) | Output `docker compose ps` |
| 6 | ![Compose Services](screenshots/06-compose-services.png) | Browser mengakses kedua services |

---

## 💭 Refleksi & Kesimpulan

### Yang Dipelajari

Dari praktikum ini, saya mempelajari konsep dasar kontainerisasi menggunakan Docker. Saya memahami bagaimana Docker memungkinkan aplikasi berjalan secara konsisten di berbagai environment tanpa masalah "works on my machine". Saya juga belajar cara membuat Docker Image menggunakan Dockerfile dan mengelola aplikasi multi-container menggunakan Docker Compose.

### Manfaat Docker dalam Pengembangan Software

Docker sangat bermanfaat dalam workflow development karena:
- **Konsistensi environment**: Semua developer bekerja di environment yang sama
- **Isolasi**: Setiap aplikasi berjalan di container terisolasi, tidak saling mengganggu
- **Portabilitas**: Aplikasi yang sudah di-containerize bisa berjalan di mana saja
- **Skalabilitas**: Mudah menambah atau mengurangi instance container sesuai kebutuhan
- **CI/CD**: Docker mempermudah proses deployment yang otomatis dan konsisten

### Tantangan dan Solusi

| Tantangan | Solusi |
|-----------|--------|
| Port conflict saat menjalankan container | Menggunakan port yang berbeda dengan flag `-p` |
| Memahami konsep volume mounting | Membaca dokumentasi Docker dan mempraktikkan langsung |
| Konfigurasi network antar container | Menggunakan Docker Compose dengan custom network |

---

## ✅ Checklist

- [x] Memahami perbedaan container vs virtual machine
- [x] Dapat menjalankan dan mengelola container Docker
- [x] Berhasil membuat custom Docker image dengan Dockerfile
- [x] Berhasil menjalankan multi-container dengan Docker Compose
- [ ] Semua screenshot lengkap dan jelas
- [x] Laporan ditulis dengan rapi

---

*Laporan ini dibuat pada 26 Februari 2026*
