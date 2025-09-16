# PHP Programming
## Chương 2: Xây dụng ứng dụng web với Laravel Khóa Coursera (Khóa 1)
### 1. Routing in Lavarel
- Routing xác định đường dẫn người dùng truy cập dựa trên URL và phương thức HTTP.
- Khi người dùng truy cập vào URL cụ thể thì route sẽ chỉ định phản hổi cho từng URL.
- Routing có phân loại yêu cầu như Xem (GET) hay Gửi (POST), Xóa (DELETE)...
- Nếu không có Routing thì ứng dụng không biết xử lý yêu cầu gì cho URL cụ thể hoặc sẽ không có phản hồi từ yêu cầu của người dùng vì không có route nào được định nghĩa để xử lý yêu cầu.
### Code 
- Ví dụ xác định đường dẫn truy cập đến Hồ Sơ Cá Nhân là 'Profile' trong file ```web.php```:
```
<?php
Route::middleware('auth')->group(function () {

    // phương thức edit của ProfileController để hiển thị trang chỉnh sửa thông tin cá nhân
    Route::get('/profile', [ProfileController::class, 'edit'])->name('profile.edit');

    //  gửi form cập nhật thông tin, gọi phương thức update của ProfileController.
    Route::patch('/profile', [ProfileController::class, 'update'])->name('profile.update');

    //  xóa tài khoản, gọi phương thức destroy của ProfileController
    Route::delete('/profile', [ProfileController::class, 'destroy'])->name('profile.destroy');
```
### 2. Controller in Laravel
- Controllers xử lý các yêu cầu HTTP đến và trả về phản hồi. Khi có yêu cầu HTTP đến URL cụ thể thì Routing sẽ tìm Controller nào được gọi để xử lý yêu cầu đó.
- Controllers sẽ làm các tác vụ như truy xuất CSDL hoặc xác thực đầu vào của người dùng...
### Code
- Ví dụ về Controller (xử lý logic) cho phần Hồ Sơ Cá Nhân trong file ```ProfileController.php```:
```
<?php
public function edit(Request $request)
{
    // Lấy thông tin user hiện tại và truyền sang view
    return view('profile.edit', [
        'user' => $request->user(),
    ]);
}

public function update(Request $request)
{
    // Xử lý cập nhật thông tin user
    $request->user()->update($request->all());
    return redirect()->route('profile.edit')->with('status', 'Profile updated!');
}

public function destroy(Request $request)
{
    // Xử lý xóa tài khoản user
    $request->user()->delete();
    return redirect('/')->with('status', 'Account deleted!');
}
```
### 3. View in Laravel
- View là các template Blade được sử dụng để tạo ra HTML hiển thị nội dung cho người dùng.
- Để dùng View trong Laravel thì phải trả nó về từ phương thức Controller, Controller sẽ quyết định thông tin nào được gửi và hiện thị ở View.
### Code
- Ví dụ View (giao diện) cho Hồ Sơ Cá Nhân trong file ```edit.blade.php```:
```
<?php
{{-- Hiển thị form chỉnh sửa thông tin cá nhân --}}
<form method="POST" action="{{ route('profile.update') }}">
    @csrf
    @method('PATCH')
    <input type="text" name="name" value="{{ $user->name }}">
    <input type="email" name="email" value="{{ $user->email }}">
    <button type="submit">Cập nhật</button>
</form>

{{-- Nút xóa tài khoản --}}
<form method="POST" action="{{ route('profile.destroy') }}">
    @csrf
    @method('DELETE')
    <button type="submit">Xóa tài khoản</button>
</form>
```
### 4. Database Migrations
- Khái niệm **DataBase Model**:
Là một Class, là một đối tượng 
Đối tượng được miêu tả thông qua các biến thành viên và các phương thức hoạt động.


### Code
- Ví dụ: Bài kiểm tra gồm: cấp độ, thời gian, tổng số câu hỏi.
```
class HskTest extends Model
{
    use HasFactory;

    protected $fillable = ['level', 'time_limit', 'total_questions'];

    public function questions()
    {
        return $this->hasMany(HskQuestion::class);
    }
}
```
- Khái niệm **Migrations Model**: 
Cho phép tạo, sửa đổi và xóa các bảng trong cơ sở dữ liệu thông qua mã nguồn thay vì phải thực hiện các thao tác trực tiếp trên cơ sở dữ liệu. Mỗi migration được định nghĩa trong một tệp PHP và chứa hai phương thức chính: ```up``` và ```down```.

- Phương thức ```up```: Được sử dụng để thực hiện các thay đổi trong cơ sở dữ liệu, chẳng hạn như tạo bảng mới hoặc thêm cột vào bảng hiện có

- Phương thức``` down```: Được sử dụng để hoàn tác các thay đổi mà phương thức```up``` đã thực hiện. Điều này hữu ích khi cần quay lại trạng thái trước đó của cơ sở dữ liệu.
 
### Code
- Ví dụ:
```
 public function up(): void
    {
        Schema::create('hsk_tests', function (Blueprint $table) {
            $table->id();
            $table->string('level'); //HSK1-2-3
            $table->string('time_limit'); //e.g. 60 minutes
            $table->string('total_questions'); //e.g. 30 questions
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('hsk_tests');
    }
```

### 5. Eloquent ORM in Laravel

### 6. Middleware 

### 7. Authentication

### 8. Blade Templating System

