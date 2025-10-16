# PHP Programming
## Chương 2: Xây dụng ứng dụng web với Laravel Khóa Coursera (Khóa 1)
### 1. Routing in Lavarel
- Routing xác định đường dẫn người dùng truy cập dựa trên URL và phương thức HTTP.
- Khi người dùng truy cập vào URL cụ thể thì route sẽ chỉ định phản hổi cho từng URL.
- Routing có phân loại yêu cầu như Xem (GET) hay Gửi (POST), Xóa (DELETE)...
- Nếu không có Routing thì ứng dụng không biết xử lý yêu cầu gì cho URL cụ thể hoặc sẽ không có phản hồi từ yêu cầu của người dùng vì không có route nào được định nghĩa để xử lý yêu cầu.

- **Khai báo route nhóm tính năng (GET/POST/PUT/DELETE) có middleware `auth`.**
  - Dùng **route group** với `prefix('on-tap')->name('vocab.')->middleware('auth')`
  - Đặt **route name** chuẩn: `vocab.index`, `vocab.create`, `vocab.store`, `vocab.edit`, `vocab.update`, `vocab.destroy`
  - Lưu ý: ngoài `index/store/update/destroy`, **bổ sung thêm** GET `create` và GET `edit` để hiển thị form.
### Code 
- Ví dụ xác định đường dẫn truy cập đến Hồ Sơ Cá Nhân là 'Profile' trong file ```web.php```:
```php
<?php
Route::middleware('auth')->group(function () {

    // phương thức edit của ProfileController để hiển thị trang chỉnh sửa thông tin cá nhân
    Route::get('/profile', [ProfileController::class, 'edit'])->name('profile.edit');

    //  gửi form cập nhật thông tin, gọi phương thức update của ProfileController.
    Route::patch('/profile', [ProfileController::class, 'update'])->name('profile.update');

    //  xóa tài khoản, gọi phương thức destroy của ProfileController
    Route::delete('/profile', [ProfileController::class, 'destroy'])->name('profile.destroy');
```

- Ví dụ khác về chức năng Ôn tập từ vựng là 'Vocabulary' trong file ```web.php```:
```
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

    // Hiển thị từ vựng theo cấp độ HSK
    // Lấy danh sách từ vựng theo cấp độ HSK (GET)
    Route::get('/on-tap/hsk/{id}', [VocabularyController::class, 'showByLevel'])->name('vocabulary.level');
    // Hiển thị chế độ ôn tập flashcard cho từ vựng (GET)
    Route::get('/on-tap/{id}/flashcard', [VocabularyController::class, 'flashcardReview'])->name('vocabulary.flashcard');
```
### 2. Controller in Laravel
- Controllers xử lý các yêu cầu HTTP đến và trả về phản hồi. Khi có yêu cầu HTTP đến URL cụ thể thì Routing sẽ tìm Controller nào được gọi để xử lý yêu cầu đó.
- Controllers sẽ làm các tác vụ như truy xuất CSDL hoặc xác thực đầu vào của người dùng...
- **Tạo Controller (ví dụ `VocabularyController`) với action `index/store/update/destroy`.**
  - **Chuẩn REST đủ 6 action**: `index`, `create`, `store`, `edit`, `update`, `destroy`
  - Tuần 3 **dùng dữ liệu mock** (không DB): mảng tĩnh đúng “shape” tuần 4:  
    `id`, `word`, `pinyin`, `meaning`, `level_id`
  - Trả về view tương ứng và **set flash message** sau `store/update/destroy`.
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
- Ví dụ khác về Controller (xử lý logic) cho phần Ôn Tập Từ Vựng trong file ```VocabularyController.php```:
```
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

### 3. View & Blade Templating System
- View là tầng chịu trách nhiệm hiển thị giao diện cho người dùng. Laravel sử dụng Blade, một hệ thống template engine mạnh mẽ, giúp viết HTML gọn gàng và có thể tái sử dụng.
Tạo một file view tại resources/views/vocabulary/on-tap.blade.php. Nội dung 1 phần của file này sẽ là form để người dùng nhập từ vựng.
- **Dựng View (Blade): form thêm/sửa từ vựng (word, pinyin, meaning, level...).**
  - Tách **partial** `vocab/_form.blade.php` để **create** và **edit** dùng chung
  - Bắt buộc có **`@csrf`** cho mọi form; **`@method('PUT')`/`@method('DELETE')`** khi update/destroy
  - Hiển thị **flash message** ở layout: `session('success')` / `session('error')`
### Code
- Ví dụ View (giao diện) cho Thêm Từ Vựng trong file ```on-tap.blade.php```:
```
<?php
<div id="addVocabModal" class="hidden fixed inset-0 bg-gray-900/80 backdrop-blur-sm justify-center items-center z-[100] transition-opacity duration-300 px-4">
    <div class="bg-white rounded-xl shadow-2xl w-full max-w-lg p-6 sm:p-8 relative animate-fadeIn">
        <div class="flex justify-between items-center border-b pb-3 mb-6">
            <h3 class="flex items-center gap-3 text-2xl font-bold text-gray-800">
                <svg class="w-7 h-7 text-indigo-500" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M12 9v6m3-3H9m12 0a9 9 0 11-18 0 9 9 0 0118 0z" /></svg>
                <span>Thêm từ vựng mới</span>
            </h3>
            <button id="closeModalIcon" class="text-gray-400 hover:text-gray-600 transition">
                <svg class="w-7 h-7" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path></svg>
            </button>
        </div>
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
                <div>
                    <label for="meaning" class="block text-sm font-medium text-gray-700 mb-1">Nghĩa tiếng Việt <span class="text-red-500">*</span></label>
                    <input type="text" name="meaning" id="meaning" class="w-full border-gray-300 rounded-lg shadow-sm" required>
                </div>
            </div>
            <div>
                <label for="level_id" class="block text-sm font-medium text-gray-700 mb-1">Cấp độ HSK <span class="text-red-500">*</span></label>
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
                    <label for="example_sentence" class="block text-sm font-medium text-gray-700 mb-1">Câu ví dụ (Chữ Hán)</label>
                    <textarea name="example_sentence" id="example_sentence" rows="2" class="w-full border-gray-300 rounded-lg shadow-sm" placeholder="Ví dụ: 我爱学习汉语。"></textarea>
                </div>
                 <div>
                    <label for="example_pinyin" class="block text-sm font-medium text-gray-700 mb-1">Pinyin ví dụ</label>
                    <input type="text" name="example_pinyin" id="example_pinyin" class="w-full border-gray-300 rounded-lg shadow-sm" placeholder="Ví dụ: Wǒ ài xuéxí Hànyǔ.">
                </div>
                <div>
                    <label for="example_meaning" class="block text-sm font-medium text-gray-700 mb-1">Nghĩa tiếng Việt của ví dụ</label>
                    <textarea name="example_meaning" id="example_meaning" rows="2" class="w-full border-gray-300 rounded-lg shadow-sm" placeholder="Ví dụ: Tôi yêu học tiếng Hán."></textarea>
                </div>
            </div>

            <div class="flex justify-end gap-4 pt-4">
                <button type="button" id="closeModal" class="bg-slate-200 text-slate-800 font-semibold px-6 py-2.5 rounded-lg hover:bg-slate-300 transition">Hủy</button>
                <button type="submit" class="bg-indigo-600 text-white font-semibold px-6 py-2.5 rounded-lg hover:bg-indigo-700 transition shadow-sm hover:shadow-md">Lưu Từ</button>
            </div>
        </form>
    </div>
</div>
```
- Giao diện:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f92f42f8-2d4a-44ad-a8d3-1a73a740ca66" />

### 4. Database Migrations
- Khái niệm: 
Migrations giống như hệ thống quản lý phiên bản (version control) cho database của bạn. Nó cho phép bạn định nghĩa cấu trúc bảng bằng code PHP, dễ dàng chia sẻ và cập nhật.
### Ví dụ: 
1. Tạo Migrations cho bảng Vocabulary:
``` php artisan make:migration create_vocabularies_table ```
2. Mở file migration vừa được tạo trong thư mục database/migrations và định nghĩa cấu trúc bảng.
```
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
3. Chạy migration để tạo bảng trong database:
```php artisan migrate```

- Cho phép tạo, sửa đổi và xóa các bảng trong cơ sở dữ liệu thông qua mã nguồn thay vì phải thực hiện các thao tác trực tiếp trên cơ sở dữ liệu. Mỗi migration được định nghĩa trong một tệp PHP và chứa hai phương thức chính: ```up``` và ```down```.
- Phương thức ```up```: Được sử dụng để thực hiện các thay đổi trong cơ sở dữ liệu, chẳng hạn như tạo bảng mới hoặc thêm cột vào bảng hiện có
- Phương thức``` down```: Được sử dụng để hoàn tác các thay đổi mà phương thức```up``` đã thực hiện. Điều này hữu ích khi cần quay lại trạng thái trước đó của cơ sở dữ liệu.
 

### 5. Eloquent ORM in Laravel
- Định nghĩa: Eloquent ORM trong Laravel là thư viện quản lý cơ sở dữ liệu theo hướng đối tượng (Object Relational Mapping – ORM), giúp bạn làm việc với dữ liệu trong database một cách tự nhiên như làm việc với các đối tượng (object) trong PHP, thay vì phải viết truy vấn SQL thủ công.
- Hiểu đơn giản: Eloquent biến mỗi bảng (table) trong database thành một Model (class PHP). Mỗi dòng dữ liệu (record) trong bảng sẽ tương ứng với một object của Model đó.

### Ví dụ:
1. Tạo model Vocabulary tương ứng với bảng Vocabularies
``` php artisan make:model Vocabulary ```
2. Mở file ```app/Models/Vocabulary.php.``` Laravel sẽ tự động liên kết model ```Vocabulary``` với bảng ```vocabularies```. Chúng ta cần khai báo các trường được phép gán hàng loạt (mass assignment)
```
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
### 6. Middleware & Authentication: Bảo Vệ Routes
- Middleware hoạt động như một "người gác cổng". Mọi yêu cầu HTTP đến ứng dụng của bạn đều phải đi qua nó. Middleware có thể kiểm tra xem người dùng đã đăng nhập chưa, có quyền truy cập không, v.v.
- Authentication là quá trình xác thực danh tính người dùng (thường là qua đăng nhập). Laravel cung cấp một hệ thống authentication gần như hoàn chỉnh.
- Để đảm bảo chỉ những người dùng đã đăng nhập mới có thể tạo từ vựng, chúng ta sẽ áp dụng middleware auth cho các routes liên quan.
### Ví dụ: cập nhât file ```routes/web.php```
```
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
```
- Bây giờ, nếu một người dùng chưa đăng nhập cố gắng truy cập /on-tap/index , Laravel sẽ tự động chuyển hướng họ đến trang đăng nhập. Sau khi đăng nhập thành công, họ sẽ được đưa trở lại trang họ muốn truy cập ban đầu.




