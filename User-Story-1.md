# PHP Programming
## Chương 1: Giới thiệu về PHP và Laravel Khóa Coursera (Khóa 1) 
### 1.1 Giới thiệu về PHP
### Định nghĩa:
- PHP (Hypertext Preprocessor) là một ngôn ngữ lập trình kịch bản mã nguồn mở được sử dụng chủ yếu để phát triển web động. Nó có thể được nhúng trực tiếp vào mã HTML, giúp tạo ra các trang web có nội dung thay đổi linh hoạt thay vì chỉ hiển thị nội dung tĩnh.

### Các đặc điểm chính của PHP
- Dễ học: PHP có cú pháp đơn giản, tương tự như ngôn ngữ C, người mới bắt đầu dễ tiếp cận.
- Tương thích với nhiều nền tảng: Windows, Linux, macOS, ...
- Hỗ trợ đa dạng cơ sở dữ liệu: MySQL, PostgreSQL, Oracle, ...
- Cộng đồng lớn: cung cấp nhiều tài liệu, diễn đàn và hỗ trợ.

### 1.2 Cú pháp PHP
### 1.2.1 Thẻ PHP
- Mọi chương trình PHP bắt đầu và kết thúc bằng một thẻ PHP  `<?php` và `?>`. Ví dụ:

```php
<?php
  // Mã PHP của bạn
  echo "Hello, World!";
?>
``` 

### 1.2.2 Câu lệnh và dấu chấm phẩy
- Mỗi câu lệnh trong PHP đều kết thúc bằng dấu chấm phẩy (;). Nó đóng vai trò như một bộ phân cách, cho phép bạn viết nhiều câu lệnh trên cùng một dòng.
```php
<?php
  echo "Đây là câu lệnh thứ nhất.";
  echo " Đây là câu lệnh thứ hai.";
?>
```
### 1.2.3 Biến
- Biến trong PHP bắt đầu bằng ký tự $ và có thể chứa các giá trị như chuỗi, số, mảng, ...
```php
<?php
  $name = "Nguyễn Đức Quốc";
  $age = 21;
  echo "Tên của tôi là " . $name . " và tôi " . $age . " tuổi.";
?>
```
### 1.3 Các kiểu dữ liệu cơ bản
### 1.3.1 String(chuỗi)
- Là tập hợp ký tự, đặt trong dấu nháy đơn ' ' hoặc nháy kép " ".
```php
<?php
$ten = "Nguyễn Đức Quốc";
$loichao = 'Xin chào';

echo $loichao . " " . $ten; // Xin chào Nguyễn Đức Quốc
```
- Dùng dấu nháy kép " " có thể nội suy biến:
```
echo "Tôi tên là $ten"; // Tôi tên là Nguyễn Đức Quốc
```


### 1.4 Cấu trúc điều khiển
### 1.5 Hàm
### 1.6 Vai trò của PHP trong phát triển ứng dụng web