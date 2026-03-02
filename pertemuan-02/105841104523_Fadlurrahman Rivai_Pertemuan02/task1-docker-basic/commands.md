# Task 1: Eksplorasi Docker Dasar

## Daftar Commands yang Dijalankan

### 1. Pull image nginx alpine
```bash
docker pull nginx:alpine
```

### 2. Jalankan container dengan nama dan port mapping
```bash
docker run -d --name web-praktikum -p 8080:80 nginx:alpine
```

### 3. Akses di browser
```
http://localhost:8080
```

### 4. Lihat container yang sedang berjalan
```bash
docker ps
```

### 5. Lihat logs container
```bash
docker logs web-praktikum
```

### 6. Masuk ke dalam container
```bash
docker exec -it web-praktikum sh
```

### 7. Di dalam container
```bash
ls -la /usr/share/nginx/html
cat /etc/nginx/nginx.conf
exit
```

### 8. Stop container
```bash
docker stop web-praktikum
```

### 9. Hapus container
```bash
docker rm web-praktikum
```
