
---

# 4th Sprint Meeting on 16 Septemper 2025 ‐ User Story 4

**Chủ đề:** Tích hợp CSDL & Eloquent CRUD (Laravel)

## Mục tiêu tuần

* Chạy **MySQL** với cấu hình `.env` và **migrate** thành công các bảng cần dùng.
* Nắm vững pipeline **Route → Controller → Model (Eloquent) → View** và bảo vệ bằng **`auth`**.
* Thực hiện **Create** từ vựng kèm **ví dụ** bằng **quan hệ Eloquent 1–N** (vocabulary → examples).

---

## 1) Kiến thức cần nắm

* **Migration**: “version control cho DB”, khai báo bảng bằng PHP; có `up()` (áp dụng) và `down()` (rollback).
* **Eloquent Model**: ánh xạ 1–1 với bảng; khai báo `$fillable`; định nghĩa **`belongsTo`**, **`hasMany`** để thao tác dữ liệu qua quan hệ.
* **Routing & Middleware `auth`**: gom các route chức năng vào **group** có `auth` để chỉ user đăng nhập mới truy cập được trang thao tác dữ liệu.
* **Blade View**: form có `@csrf`, validate phía server, hiển thị **flash message** sau thao tác.

---

## 2) Code minh chứng 

### 2.1 Migration – tạo bảng `vocabularies`

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;
return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::create('vocabularies', function (Blueprint $table) {
            $table->id();
            $table->string('word');           // chữ Hán
            $table->string('pinyin');         // phiên âm
            $table->string('word_type');      // loại từ (danh, động, tính, ...)
            $table->string('meaning');        // nghĩa tiếng Việt
            $table->foreignId('level_id')->constrained('hsk_levels')->onDelete('cascade');
            $table->timestamps();
        });
    }
    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('vocabularies');
    }
};
```



---

### 2.2 Model – `Vocabulary` (Eloquent, quan hệ 1–N)

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
class Vocabulary extends Model
{
    // Sử dụng trait HasFactory để hỗ trợ tạo dữ liệu mẫu (factory) cho model này
    use HasFactory;
    // Khai báo các trường có thể gán giá trị hàng loạt (mass assignment)
    protected $fillable = [
        'word',        // Từ vựng
        'pinyin',      // Phiên âm
        'word_type',   // Loại từ (danh từ, động từ, ...)
        'meaning',     // Nghĩa của từ
        'level_id',    // Khóa ngoại liên kết với bảng HskLevel
    ];
    // Định nghĩa quan hệ: Vocabulary thuộc về một HskLevel
    public function level()
    {
        return $this->belongsTo(HskLevel::class, 'level_id');
    }

    // Định nghĩa quan hệ: Vocabulary có nhiều VocabularyExample
    public function examples()
    {
        return $this->hasMany(VocabularyExample::class);
    }
}
```



---

### 2.3 Routes – gom nhóm với `auth` cho tính năng Ôn tập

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
    // Hiển thị từ vựng theo cấp độ HSK (GET)
    Route::get('/on-tap/hsk/{id}', [VocabularyController::class, 'showByLevel'])->name('vocabulary.level');
    // Chế độ ôn tập flashcard (GET)
    Route::get('/on-tap/{id}/flashcard', [VocabularyController::class, 'flashcardReview'])->name('vocabulary.flashcard');
});
```



---

### 2.4 Controller – `store()` tạo từ vựng + ví dụ qua quan hệ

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

### 2.5 View (Blade) – phần form thêm từ vựng (trích đoạn)

```blade
<form action="{{ route('vocabulary.store') }}" method="POST" class="space-y-5">
    @csrf
    <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
        <div>
            <label for="word" class="block text-sm font-medium text-gray-700 mb-1">
                Chữ Hán <span class="text-red-500">*</span>
            </label>
            <input type="text" name="word" id="word" class="w-full border-gray-300 rounded-lg shadow-sm" required>
        </div>
        <div>
            <label for="pinyin" class="block text-sm font-medium text-gray-700 mb-1">
                Pinyin <span class="text-red-500">*</span>
            </label>
            <input type="text" name="pinyin" id="pinyin" class="w-full border-gray-300 rounded-lg shadow-sm" required>
        </div>
        <div>
            <label for="meaning" class="block text-sm font-medium text-gray-700 mb-1">Nghĩa tiếng Việt *</label>
            <input type="text" name="meaning" id="meaning" class="w-full border-gray-300 rounded-lg shadow-sm" required>
        </div>
    </div>

    <div>
        <label for="level_id" class="block text-sm font-medium text-gray-700 mb-1">Cấp độ HSK *</label>
        <select name="level_id" id="level_id" class="w-full border-gray-300 rounded-lg shadow-sm" required>
            <option value="" disabled selected>-- Chọn cấp độ --</option>
            @foreach($levels as $level)
                <option value="{{ $level->id }}">HSK {{ $level->id }}</option>
            @endforeach
        </select>
    </div>

    <div class="border-t pt-5 space-y-4">
        <h4 class="text-md font-semibold text-gray-600">Ví dụ minh họa (Tùy chọn)</h4>
        <div>
            <label for="example_sentence" class="block text-sm font-medium text-gray-700 mb-1">
                Câu ví dụ (Chữ Hán)
            </label>
            <textarea name="example_sentence" id="example_sentence" rows="2"
                      class="w-full border-gray-300 rounded-lg shadow-sm"
                      placeholder="Ví dụ: 我爱学习汉语。"></textarea>
        </div>
        <div>
            <label for="example_meaning" class="block text-sm font-medium text-gray-700 mb-1">
                Nghĩa tiếng Việt của ví dụ
            </label>
            <textarea name="example_meaning" id="example_meaning" rows="2"
                      class="w-full border-gray-300 rounded-lg shadow-sm"
                      placeholder="Ví dụ: Tôi yêu học tiếng Hán."></textarea>
        </div>
    </div>

    <div class="flex justify-end gap-4 pt-4">
        <button type="submit" class="bg-indigo-600 text-white font-semibold px-6 py-2.5 rounded-lg hover:bg-indigo-700 transition shadow-sm hover:shadow-md">
            Lưu Từ
        </button>
    </div>
</form>
```



---

## 3) Hướng dẫn chạy & kiểm tra

```bash
# 1) Cập nhật .env kết nối MySQL
# 2) Tạo bảng
php artisan migrate
# 3) (Tuỳ chọn) seed dữ liệu nếu có seeder
php artisan db:seed
# 4) Chạy web
php artisan serve
```

* Đăng nhập → vào **/on-tap** (được bảo vệ bởi `auth`).
* Thêm một từ mới + (tuỳ chọn) thêm ví dụ 
<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/1b8544cd-f775-4b7f-a495-80a0deff9790" />
* → nhận **flash message** “Từ vựng và ví dụ đã được thêm thành công!”.
<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/707ada1c-a94d-4207-a693-f52b81cbc68a" />
* Sửa từ vựng
<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/f40e8ed6-0164-4380-aa9f-6697ca9b0175" />
<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/c7b0d909-c3dc-4360-b567-753e3b9150cf" />

* Xóa từ vựng
<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/371a6499-a825-4fcf-8f45-3e5969ef9d75" />

---

