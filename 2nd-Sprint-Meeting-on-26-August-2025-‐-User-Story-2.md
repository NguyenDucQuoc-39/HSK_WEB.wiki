# PHP Programming
## Chương 1: Giới thiệu về PHP và Laravel Khóa Coursera (Khóa 1) 
### 1. Giới thiệu về PHP
### Định nghĩa:
- PHP (Hypertext Preprocessor) là một ngôn ngữ lập trình kịch bản mã nguồn mở được sử dụng chủ yếu để phát triển web động. Nó có thể được nhúng trực tiếp vào mã HTML, giúp tạo ra các trang web có nội dung thay đổi linh hoạt thay vì chỉ hiển thị nội dung tĩnh.

### Các đặc điểm chính của PHP
- Dễ học: PHP có cú pháp đơn giản, tương tự như ngôn ngữ C, người mới bắt đầu dễ tiếp cận.
- Tương thích với nhiều nền tảng: Windows, Linux, macOS, ...
- Hỗ trợ đa dạng cơ sở dữ liệu: MySQL, PostgreSQL, Oracle, ...
- Cộng đồng lớn: cung cấp nhiều tài liệu, diễn đàn và hỗ trợ.

### 2. Cú pháp PHP
### 2.1 Thẻ PHP
- Mọi chương trình PHP bắt đầu và kết thúc bằng một thẻ PHP  `<?php` và `?>`. Ví dụ:

```
<?php
  // Mã PHP của bạn
  echo "Hello, World!";
?>
``` 

### 2.2 Câu lệnh và dấu chấm phẩy
- Mỗi câu lệnh trong PHP đều kết thúc bằng dấu chấm phẩy (;). Nó đóng vai trò như một bộ phân cách, cho phép bạn viết nhiều câu lệnh trên cùng một dòng.
```
<?php
  echo "Đây là câu lệnh thứ nhất.";
  echo " Đây là câu lệnh thứ hai.";
?>
```
### 2.3 Biến
- Biến trong PHP bắt đầu bằng ký tự $ và có thể chứa các giá trị như chuỗi, số, mảng. Ví dụ:
```
<?php
  $name = "Nguyễn Đức Quốc";
  $age = 21;
  echo "Tên của tôi là " . $name . " và tôi " . $age . " tuổi.";
?>
```
### 3. Các kiểu dữ liệu cơ bản
### 3.1 String (chuỗi)
- Là tập hợp ký tự, đặt trong dấu nháy đơn ' ' hoặc nháy kép " ". Ví dụ:
```
<?php
$ten = "Nguyễn Đức Quốc";
$loichao = 'Xin chào';

echo $loichao . " " . $ten; // Xin chào Nguyễn Đức Quốc
```
- Dùng dấu nháy kép " " có thể nội suy biến:
```
echo "Tôi tên là $ten"; // Tôi tên là Nguyễn Đức Quốc
```
### 3.2 Integer (Số Nguyên)
- Là số nguyên, dương hoặc âm, không có phần thập phân. Ví dụ:
```
<?php
$tuoi = 21;
echo $tuoi; // 21
```
### 3.3 Float / Double (Số thực)
- Là số có phần thập phân. Ví dụ:
```  
<?php
$pi = 3.14159;
$soAm = -1.25;

echo $pi + $soAm; // 1.89159
```
### 3.4 Boolean
- Chỉ có hai giá trị: true hoặc false. Thường dùng trong điều kiện. Ví dụ:
```
<?php
$kiemtra = true;

if ($kiemtra) {
    echo "Điều kiện đúng!";
} else {
    echo "Sai rồi!";
}
```
### 3.5 Array (Mảng)
- Mảng là tập hợp nhiều giá trị. Ví dụ:
```
<?php
$mang = ["Táo", "Cam", "Chuối"];
echo $mang[1]; // Cam
```
- Mảng kết hợp (Associative Array)
```
<?php
$sinhvien = ["ten" => "Quoc", "tuoi" => 20];
echo $sinhvien["ten"]; // Quoc
```
### 3.6 Object (Đối tượng)
- Được tạo từ **class** trong PHP.
```
<?php
class Nguoi {
    public $ten;
    function __construct($ten) {
        $this->ten = $ten;
    }
    function chao() {
        return "Xin chào, tôi là " . $this->ten;
    }
}

$ng = new Nguoi("Quoc");
echo $ng->chao(); // Xin chào, tôi là Quoc
```
### 4. Cấu trúc điều khiển
### 4.1 If - Else
```
if ($tuoi >= 18) {
    echo "Đủ tuổi.";
} else {
    echo "Chưa đủ tuổi.";
}
```
### 4.2 Switch
``` 
$ngay = "Thứ 2";
switch ($ngay) {
    case "Thứ 2":
        echo "Đầu tuần!";
        break;
    case "Thứ 6":
        echo "Sắp cuối tuần!";
        break;
    default:
        echo "Ngày bình thường.";
}
```

### 4.3 Các vòng lặp For / While / Foreach
```
// For
for ($i = 1; $i <= 5; $i++) {
    echo $i;
}

// While
$j = 1;
while ($j <= 5) {
    echo $j;
    $j++;
}

// Foreach
$ds = ["A", "B", "C"];
foreach ($ds as $ten) {
    echo $ten;
}
```

### 5. Hàm
- Định nghĩa hàm, ví dụ:
``` 
function chao($ten) {
    return "Xin chào, $ten!";
}

echo chao("Nam");
```
- Hàm có tham số mặc định, ví dụ:
```
function cong($a, $b = 10) {
    return $a + $b;
}

echo cong(5); // 15
```
### 6. Giới thiệu về Laravel
- Laravel là một framework PHP mã nguồn mở được phát triển theo mô hình MVC (Model – View – Controller). Lập trình viên xây dựng ứng dụng web nhanh chóng, dễ bảo trì với cú pháp rõ ràng, hỗ trợ nhiều tính năng mạnh như Routing, Authentication, Migration, Eloquent ORM, Blade Template và Artisan CLI.

### 7. Cài đặt môi trường phát triển Laravel
1. Cài đặt các công cụ cần thiết:
- PHP ≥ 8.1
- Composer (trình quản lý thư viện PHP)
- MySQL hoặc MariaDB (hệ quản trị cơ sở dữ liệu)
- XAMPP hoặc Laragon (tạo môi trường server cục bộ)

2. Cài đặt Laravel
- ```composer create-project laravel/laravel ten_du_an```
Hoặc là:
- ```laravel new ten_du_an```

3. Chạy dự án:
- ``` php artisan serve ```
Truy cập trình duyệt tại địa chỉ http://127.0.0.1:8000/

### 8. Cấu trúc mã nguồn Laravel
- Cấu trúc mã nguồn của Laravel như sau:
```
laravel_project/
│
├── app/                 → Chứa mã nguồn chính (Models, Controllers, Middleware, ...)
├── bootstrap/           → Khởi tạo framework
├── config/              → Các file cấu hình
├── database/            → Migration, Seeder, Factory
├── public/              → Tài nguyên công khai (index.php, CSS, JS)
├── resources/           → View (Blade), file ngôn ngữ, asset gốc
├── routes/              → Định nghĩa các tuyến đường (web.php, api.php)
├── storage/             → Log, cache, file upload
├── tests/               → Mã kiểm thử
└── vendor/              → Thư viện cài qua Composer
```