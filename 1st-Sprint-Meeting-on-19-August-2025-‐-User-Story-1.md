# Tuần 1 — PHP căn bản (Module 1: 1.1–1.5)

## 1) Khái niệm & mục tiêu phải nắm 
- **PHP (server-side)**  
  PHP chạy trên **máy chủ**. Trình duyệt gửi **HTTP request**, PHP xử lý (logic, CSDL) rồi trả **HTTP response** (HTML/JSON). → Hiểu “PHP không chạy trên trình duyệt”; nó là “đầu bếp” ở phía bếp (server) nấu món (HTML/JSON) đưa ra quầy (trình duyệt).

- **Vòng đời request/response (luồng cơ bản)**  
  Trình duyệt ⟶ Web Server ⟶ PHP xử lý (có thể truy vấn DB) ⟶ trả về HTML/JSON + mã trạng thái.  
  Mục tiêu: nhận biết **status code** (200/302/404/500) và phân biệt **header** vs **body** để đoán lỗi nhanh.

- **Cách PHP thực thi: CLI vs SAPI**  
  *CLI*: chạy file `.php` bằng lệnh `php file.php` (tiện thử logic).  
  *SAPI/web server*: người dùng truy cập URL, web server gọi PHP xử lý và trả kết quả (cách chạy khi làm web thật).  
  Mục tiêu: hiểu vì sao khi “chạy web” phải khởi động server thay vì double-click file.

- **Cấu trúc chương trình & cú pháp tối thiểu**  
  Thẻ `<?php ... ?>`, câu lệnh kết thúc bằng `;`, chú thích `//` hoặc `/* ... */`, in ra bằng `echo`/`print`.  
  Mục tiêu: đọc được file `.php` cơ bản, biết cách debug nhanh bằng `echo`.

- **Biến & kiểu dữ liệu**  
  Biến có tiền tố `$` (ví dụ `$name`), phân biệt hoa/thường. Kiểu thường dùng: `int`, `float`, `string`, `bool`, `array`.  
  Mục tiêu: hiểu **ép kiểu** và vì sao so sánh lỏng `==` dễ gây lỗi, còn `===` an toàn vì so sánh **cả kiểu lẫn giá trị**.

- **Toán tử cốt lõi**  
  Số học `+ - * / %`, gán `=`, so sánh `==` vs `===`, logic `&& || !`, toán tử 3 ngôi `?:`.  
  Mục tiêu: viết được điều kiện gọn, tránh bug do so sánh sai kiểu.

- **Cấu trúc điều khiển**  
  Rẽ nhánh: `if / elseif / else`, `switch` (khi có nhiều nhánh cố định).  
  Lặp: `for`, `while`, `do…while`, `foreach` (duyệt mảng).  
  Mục tiêu: biết dùng `break/continue`, hiểu **truthy/falsey** trong điều kiện.

- **Hàm & phạm vi**  
  Khai báo `function`, tham số (mặc định), giá trị trả về.  
  Phạm vi biến: *local*/*global*; truyền tham chiếu `&` (có thể làm thay đổi biến bên ngoài).  
  Mục tiêu: “đóng gói” logic thành hàm để tái sử dụng và dễ test.

- **Chuỗi & mảng (nền tảng sẽ dùng suốt)**  
  Chuỗi: nối, nội suy `"Xin chào $name"`.  
  Mảng: mảng chỉ số, mảng kết hợp; thao tác/duyệt bằng `foreach`.  
  Mục tiêu: đủ dùng để đọc/hiểu dữ liệu đổ ra View sau này.

---

## 2) Chạy dự án để hiện “Laravel Welcome” (trích nguyên văn từ repo)
> Dùng đúng các lệnh trong README của dự án để khởi động server dev và chụp ảnh màn hình “Laravel Welcome”.

```bash
# 1) Clone project
git clone https://github.com/<username>/hsk_web.git
cd hsk_web

# 2) Cài đặt thư viện PHP
composer install

# 3) Cài đặt thư viện Frontend
npm install
npm run dev

# 4) Chạy server
php artisan serve
