
# Sprint 6 — Security, Session/CSRF & Validation (Tuần 6)

## Mục tiêu
- Bảo vệ form bằng **CSRF token**, dùng **session** đúng.
- Thực hiện **server-side validation** bằng `validate()`.
- Hiển thị **flash message** sau thao tác (dựa trên layout/app hiện có).

---

## 1) CSRF & Session
- Mọi form POST/PUT/DELETE phải có `@csrf`. Nếu thiếu sẽ bị chặn (419).  
- Các route thao tác dữ liệu đặt trong **middleware `auth`** (đã dùng từ trước).

**Form có `@csrf`:**
```blade
<form action="{{ route('vocabulary.store') }}" method="POST" class="space-y-5">
    @csrf
    <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
        <div>
            <label for="word" class="block text-sm font-medium text-gray-700 mb-1">Chữ Hán <span class="text-red-500">*</span></label>
            <input type="text" name="word" id="word" class="w-full border-gray-300 rounded-lg shadow-sm" required>
        </div>
        <div>
            <label for="pinyin" class="block text-sm font-medium text-gray-700 mb-1">Pinyin <span class="text-red-500">*</span></label>
            <input type="text" name="pinyin" id="pinyin" class="w-full border-gray-300 rounded-lg shadow-sm" required>
        </div>
        <div>
            <label for="word_type" class="block text-sm font-medium text-gray-700 mb-1">Loại từ</label>
            <input type="text" name="word_type" id="word_type" class="w-full border-gray-300 rounded-lg shadow-sm">
        </div>
        <!-- ... (các field còn lại trong wiki) ... -->
    </div>
    <!-- select level + khối ví dụ (wiki) -->
    <!-- nút Hủy/Lưu (wiki) -->
</form>
````

---

## 2) Routing với middleware `auth`

**Đoạn route group:**

```php
Route::middleware('auth')->group(function () {
    // Ôn tập từ vựng
    // Hiển thị trang ôn tập từ vựng (GET)
    Route::get('/on-tap', [VocabularyController::class, 'index'])->name('on-tap');
    // Xử lý thêm từ vựng mới (POST)
    Route::post('/on-tap', [VocabularyController::class, 'store'])->name('vocabulary.store');
    // Cập nhật từ vựng theo id (PUT)
    Route::put('/on-tap/{id}', [VocabularyController::class, 'update'])->name('vocabulary.update');
    // Xóa từ vựng theo id (DELETE)
    Route::delete('/on-tap/{id}', [VocabularyController::class, 'destroy'])->name('vocabulary.destroy');
    // Lấy danh sách theo cấp độ HSK (GET)
    Route::get('/on-tap/hsk/{id}', [VocabularyController::class, 'showByLevel'])->name('vocabulary.level');
    // Chế độ ôn tập flashcard (GET)
    Route::get('/on-tap/{id}/flashcard', [VocabularyController::class, 'flashcardReview'])->name('vocabulary.flashcard');
});
```

---

## 3) Server-side Validation (Controller)

**Hàm `store()`:**

```php
public function store(Request $request)
{
    // 1. Validate và tạo từ vựng chính
    $validatedVocab = $request->validate([
        'word' => 'required|string|max:50',
        'pinyin' => 'required|string|max:100',
        'word_type' => 'nullable|string|max:50',
        'meaning' => 'required|string|max:255',
        'level_id' => 'required|exists:hsk_levels,id',
    ]);
    $vocabulary = Vocabulary::create($validatedVocab);

    // 2. Kiểm tra và lưu ví dụ nếu có
    if ($request->filled('example_sentence') && $request->filled('example_meaning')) {
        $validatedExample = $request->validate([
            'example_sentence' => 'required|string',
            'example_pinyin' => 'nullable|string',
            'example_meaning' => 'required|string',
        ]);
        // Tạo ví dụ và gắn nó với từ vựng vừa tạo
        $vocabulary->examples()->create([
            'sentence' => $validatedExample['example_sentence'],
            'pinyin' => $validatedExample['example_pinyin'],
            'meaning' => $validatedExample['example_meaning'],
        ]);
    }

    return redirect()->route('on-tap')->with('success', 'Từ vựng và ví dụ đã được thêm thành công!');
}
```



---

## 4) Migration liên quan 

**Ví dụ migration `vocabularies` :**

```php
use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;
return new class extends Migration
{
    public function up(): void
    {
        Schema::create('vocabularies', function (Blueprint $table) {
            $table->id();
            $table->string('word');           // chữ Hán
            $table->string('pinyin');         // phiên âm
            $table->string('word_type');      // loại từ (danh, động, tính, ...)
            // ...
        });
    }
    public function down(): void
    {
        Schema::dropIfExists('vocabularies');
    }
};
```



---

* **CSRF hoạt động**: bỏ `@csrf` → POST bị 419; thêm lại → submit OK 
* **Validation server-side**: nhập thiếu `word`/`pinyin` → bị chặn, hiển thị thông báo lỗi tổng quát/flash theo layout hiện có
* **Luồng đầy đủ**: login → `/on-tap` → submit hợp lệ → flash “Thành công” (1 ảnh).


# Kết nối Aiven và Cloudinary

***

## Kết nối Aiven (Database đám mây)

***

Dự án sử dụng Aiven làm dịch vụ database đám mây cho MySQL, thay vì database local. Aiven cung cấp database managed, scalable, bảo mật cao và dễ dàng tích hợp với Laravel.
### Tại sao dùng Aiven?
- Managed Service: Không cần quản lý server database, Aiven tự động backup, scale và bảo mật.
- Scalability: Dễ dàng nâng cấp plan khi ứng dụng phát triển.
- Security: Hỗ trợ SSL, encryption, và tuân thủ GDPR.
- Integration: Tích hợp dễ dàng với Laravel qua PDO.

### Quy trình kết nối chi tiết:
1. Tạo instance MySQL trên Aiven:
- Đăng nhập Aiven console (https://console.aiven.io/).
- Chọn "Create a new service" > MySQL.
- Chọn region gần nhất (ví dụ: eu-west-1 cho Europe).
- Đặt tên service (ví dụ: hsk-web-db).
- Click "Create service". Aiven sẽ provision trong vài phút.

2. Lấy thông tin kết nối:
- Sau khi tạo, vào tab "Overview" của service.
- Sao chép thông tin:
* Host: Ví dụ mysql-8c5868b-hsk-web.g.aivencloud.com
* Port: 18778
* Username: Ví dụ avnadmin
* Password: Sao chép từ "Service password" (hoặc tạo mới).
* Database name: Ví dụ defaultdb hoặc custom.

3. Cập nhật file .env
* Thêm cấu hình:
```php
DB_CONNECTION=mysql
DB_HOST=mysql-8c5868b-hsk-web.g.aivencloud.com
DB_PORT=18778
DB_DATABASE=defaultdb
DB_USERNAME=avnadmin
DB_PASSWORD=your-secure-password-here
```
- Lưu ý: Không commit .env vào Git (đã có trong .gitignore).

4. Chạy migration để tạo bảng:
* Trong terminal, chạy:
```php artisan migrate```

## Sau khi kết nối thành công trên Aiven, cơ sở dữ liệu đã khởi tạo sẽ được hiển thị ở trạng thái Running:
<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/b1595545-70c5-4005-a2ca-40a0502d2f23" />
