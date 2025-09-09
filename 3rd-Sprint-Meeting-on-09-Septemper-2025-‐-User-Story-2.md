# PHP Programming
## Chương 2: Xây dụng ứng dụng web với Laravel Khóa Coursera (Khóa 1)
### 1. Routing in Lavarel
- Routing xác định đường dẫn người dùng truy cập dựa trên URL và phương thức HTTP.
- Khi người dùng truy cập vào URL cụ thể thì route sẽ chỉ định phản hổi cho từng URL.
- Routing có phân loại yêu cầu như Xem (GET) hay Gửi (POST), Xóa (DELETE)...
- Nếu không có Routing thì ứng dụng không biết xử lý yêu cầu gì cho URL cụ thể hoặc sẽ không có phản hồi từ yêu cầu của người dùng vì không có route nào được định nghĩa để xử lý yêu cầu.
### Code 
- ví dụ xác định đường dẫn truy cập đến Hồ Sơ Cá Nhân là 'Profile' :
```
Route::middleware('auth')->group(function () {
    // phương thức edit của ProfileController để hiển thị trang chỉnh sửa thông tin cá nhân
    Route::get('/profile', [ProfileController::class, 'edit'])->name('profile.edit');
    //  gửi form cập nhật thông tin, Laravel gọi phương thức update của ProfileController.
    Route::patch('/profile', [ProfileController::class, 'update'])->name('profile.update');
    //  xóa tài khoản, Laravel gọi phương thức destroy của ProfileController
    Route::delete('/profile', [ProfileController::class, 'destroy'])->name('profile.destroy');
```
### 2. Controller in Laravel
- Controllers xử lý các yêu cầu HTTP đến và trả về phản hồi. Khi có yêu cầu HTTP đến URL cụ thể thì Routing sẽ tìm Controller nào được gọi để xử lý yêu cầu đó.
- Controllers sẽ làm các tác vụ như truy xuất CSDL hoặc xác thực đầu vào của người dùng...

### 3. View in Laravel
- View là các template Blade được sử dụng để tạo ra HTML hiển thị nội dung cho người dùng.
- Để dùng View trong Laravel thì phải trả nó về từ phương thức Controller, Controller sẽ quyết định thông tin nào được gửi và hiện thị ở View.

### 4. Database Migrations

### 5. Eloquent ORM in Laravel

### 6. Middleware 

### 7. Authentication

### 8. Blade Templating System

