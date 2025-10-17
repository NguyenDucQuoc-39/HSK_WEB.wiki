
# Sprint 2 — PHP nền tảng & cấu trúc Laravel (Tuần 2)

## Mục tiêu tuần
- Hiểu nhanh **PHP nền tảng** để đọc/viết snippet: cú pháp, biến/kiểu dữ liệu, điều khiển, hàm.
- Nắm **cấu trúc mã nguồn Laravel** và **cách cấu hình môi trường** (.env, APP_KEY, APP_NAME).

---

## 1) PHP nền tảng — nội dung cần học
- **Cú pháp tối thiểu**: `<?php ... ?>`, câu lệnh kết thúc `;`, comment `//`, `/* ... */`, in ra `echo`, `print`.  
  *Mục tiêu*: đọc được file PHP, biết cách in/log để kiểm tra.
- **Biến & kiểu dữ liệu**: `$var` (phân biệt hoa/thường); các kiểu `int`, `float`, `string`, `bool`, `array`.  
  *Điểm cần nhớ*: dùng **`===`** (so sánh cả kiểu + giá trị) an toàn hơn `==`.
- **Điều khiển luồng**: `if/elseif/else`, `switch`; vòng lặp `for/while/do…while/foreach`; `break/continue`.  
  *Mục tiêu*: viết được logic rẽ nhánh/lặp đơn giản.
- **Hàm**: `function`, tham số mặc định, giá trị trả về; *phạm vi biến* (local/global), truyền tham chiếu `&` (giới thiệu).  
  *Mục tiêu*: “đóng gói” logic thành hàm để tái sử dụng.
---

## 2) Laravel — cấu trúc & cấu hình môi trường
- **Cấu trúc thư mục cốt lõi**
  - `app/` — **Controllers**, **Models**, **Middleware** (code chính)  
  - `routes/` — `web.php` (tuyến giao diện), `api.php` (tuyến API)  
  - `resources/views/` — **Blade templates** render HTML  
  - `config/` — cấu hình (app, database, cache, …)  
  - `database/` — migration, seeder, factory  
  - `public/` — tài nguyên tĩnh & entry `index.php` khi deploy  
  *Cách đọc đúng*: **route → controller → view**: mở `routes/web.php` để xem URL map tới đâu, theo sang controller rồi mở đúng view.

- **.env & biến môi trường**
  - `.env` chứa cấu hình runtime: `APP_NAME`, `APP_ENV`, `APP_KEY`, `DB_*`, …  
  - Tạo `APP_KEY` nếu thiếu: `php artisan key:generate`  
  - **Đọc biến môi trường trong code**: dùng `config('app.name')` (đọc từ `config/app.php` → `APP_NAME`)  
    > Tránh gọi `env()` trực tiếp trong view; ưu tiên `config()` để an toàn & cache được.
---

## 3) Cách chạy dự án
```bash
# 1) Clone project
git clone https://github.com/<username>/hsk_web.git
cd hsk_web

# 2) Cài đặt thư viện PHP
composer install

# 3) Cài đặt thư viện Frontend
npm install
npm run dev

# 4) Tạo APP_KEY 
php artisan key:generate

# 5) Chạy server
php artisan serve

```

---

## 4) Giới thiệu ngắn về Laravel

* Laravel là framework PHP theo **MVC (Model–View–Controller)**, giúp phát triển nhanh, dễ bảo trì.
* Thành phần nổi bật: **Routing**, **Middleware**, **Validation**, **Migration**, **Eloquent ORM**, **Blade**, **Artisan CLI**.

---

## 5) Cài đặt môi trường phát triển 

1. **Công cụ cần thiết**: PHP ≥ 8.1 · Composer · MySQL/MariaDB · XAMPP/Laragon (tùy chọn)
2. **Tạo dự án mới**

```bash
composer create-project laravel/laravel ten_du_an
# hoặc (nếu đã cài Laravel Installer)
laravel new ten_du_an
```

3. **Chạy dự án**

```bash
php artisan serve
```

Truy cập: [http://127.0.0.1:8000/](http://127.0.0.1:8000/)

---
4. cài đặt Laravel Breeze (hệ thống xác thực đơn giản với Tailwind CSS)
- Cài đặt Laravel Breeze thông qua Composer:
```php
composer require laravel/breeze --dev
```
- Cài đặt scaffolding Breeze (tạo controllers, views, routes):
```bash
php artisan breeze:install
```
- Cài đặt dependencies của Node.js và build assets:
```bash
npm install
npm run dev
```
- Chạy migration để tạo các bảng cần thiết (users, password_reset_tokens, etc.):
```
php artisan migrate
```
### Breeze sẽ cài đặt:
- Controllers xác thực trong ```auth```
- Views đăng nhập/đăng ký trong ```auth```
- Routes xác thực trong ```auth.php```
- Middleware auth bảo vệ routes
- Layout với Tailwind CSS

### Sau khi cài đặt, bạn sẽ có:
- Đăng ký: /register
- Đăng nhập: /login
- Dashboard: /dashboard
- Profile: /profile

### Giao diện
<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/84326cba-27e5-45a4-958f-36dc27d11dc6" />
<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/28b2f514-dffd-42ed-8487-8d1d6929116b" />


## 6) Cấu trúc mã nguồn Laravel 

```text
laravel_project/
├─ app/                 → Mã nguồn chính (Models, Controllers, Middleware, …)
├─ bootstrap/           → Khởi tạo framework
├─ config/              → Các file cấu hình
├─ database/            → Migration, Seeder, Factory
├─ public/              → Tài nguyên công khai (index.php, CSS, JS)
├─ resources/           → Blade views, lang, assets gốc
├─ routes/              → Tuyến (web.php, api.php)
├─ storage/             → Log, cache, file upload
├─ tests/               → Kiểm thử
└─ vendor/              → Thư viện cài qua Composer
```

---

* **(B) Laravel khởi chạy & đọc biến môi trường**

  * Chạy `php artisan serve` → mở URL (thường `http://127.0.0.1:8000`).
  * Đổi `APP_NAME` trong `.env` (ví dụ: `APP_NAME="HSK Web"`), reload trang Welcome để thấy tên app thay đổi (view sử dụng `config('app.name')`).
  

