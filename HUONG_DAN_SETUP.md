# Tài liệu dặc tả

- [Tài liệu đặc tả](./docs/SRS-he-thong-quan-ly-truong-mam-non.md)
- [Tông quan dự án](./README.md)

# Yeu cau cai dat

- Nodejs version >= 18
- Cai dat docker
- Docker desktop (bắt buôc mở trước khi thuc hien run backend)

---

# Cac buoc chay local

## 1. Run backend

Mo terminal cmd, truy cap vao thu muc DATN_BE `cd DATN_BE`
**Notes (bat buoc)** Copy noi dung file `.env.example` vao `.env`

- B1: Chay lenh build docker container `docker compose up -d`
- B2: Chay lenh run composer install `docker exec -it datn-be-app composer install`
- B3: Composer install xong chay lenh `docker exec -it datn-be-app php artisan key:generate`
- B4: Chay lenh tao database `docker exec -it datn-be-db mysql -u root -p -e "CREATE DATABASE datn_be;"`
  - Nhap mat khau: root
  - Chu y: nho de o tieng anh, vi neu de tieng viet oo -> loi sai password
- B5: Chay lenh migrate php `docker exec -it datn-be-app php artisan migrate`
- B6: Chay lenh seed database `docker exec -it datn-be-app php artisan db:seed`
- B7: Truy cập vào đương link Swagger API (danh sách endpoint API) `http://localhost:8000/api/documentation`

## 2. Run front end

Mo terminal cmd, truy cap vao thu muc DATN_FE `cd DATN_FE`

- B1: Cai dat thu vien `npm install`
- B2: Chay local `npm run dev`
  - Truy cap vao duong dan: `http://localhost:5173/` -> navigate đến trạng login `http://localhost:5173/login`
  - Co 3 mode front-end:
    - Mode nguoi dung thuong: login theo `http://localhost:5173/login`
    - Mode admin (quan ly lop hoc,...): login theo `http://localhost:5173/admin/login`
    - Mode teacher (danh cho giao vien): login theo `http://localhost:5173/teacher/login`

  - Lấy thông tin user đăng nhập bằng seed data trong thu muc `DATN_BE\database\seeders`
    <br/>VD: can dang nhap vao admin, mo file seed `DATN_BE/database/seeders/NhanVienSeeder.php` - lay thong tin email, password (lay chuoi ben trong bcrypt('xxx')) => password la `xxx`
