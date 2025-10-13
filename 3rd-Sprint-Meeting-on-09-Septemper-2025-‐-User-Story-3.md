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

### 3. View in Laravel
- View là các template Blade được sử dụng để tạo ra HTML hiển thị nội dung cho người dùng.
- Để dùng View trong Laravel thì phải trả nó về từ phương thức Controller, Controller sẽ quyết định thông tin nào được gửi và hiện thị ở View.
### Code
- Ví dụ View (giao diện) cho Trang Ôn Tập Từ Vựng trong file ```on-tap.blade.php```:
```
<?php
<div class="bg-slate-100 min-h-screen">

    {{-- ACTION HUB Ở GÓC PHẢI TRÊN --}}
    <div class="fixed top-4 right-4 z-50">
        <div class="bg-white/70 backdrop-blur-xl p-2 rounded-full shadow-lg border border-slate-200/70">
            <button id="addVocabBtn"
                title="Thêm từ vựng mới"
                class="flex items-center gap-2 bg-indigo-600 hover:bg-indigo-700 text-white font-semibold px-4 py-2 rounded-full shadow-md transition-all duration-300 transform hover:scale-105 focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:ring-offset-2 focus:ring-offset-white/80">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6v6m0 0v6m0-6h6m-6 0H6"></path></svg>
                <span class="hidden sm:inline">Thêm Từ Mới</span>
            </button>
        </div>
    </div>

    {{-- NỘI DUNG CHÍNH --}}
    <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16 sm:py-24">

        {{-- Header --}}
        <header class="text-center mb-16">
            <h1 class="text-4xl sm:text-5xl font-extrabold text-slate-800 tracking-tight">
                Hành Trình Chinh Phục HSK
            </h1>
            <p class="mt-4 max-w-2xl mx-auto text-lg text-slate-600">
                Chọn cấp độ bạn muốn ôn tập và bắt đầu ngay hôm nay.
            </p>
        </header>

        {{-- Thông báo thành công --}}
        @if (session('success'))
            <div class="max-w-3xl mx-auto mb-12 bg-green-100 border-l-4 border-green-500 text-green-800 p-4 rounded-lg shadow-sm" role="alert">
                <div class="flex items-center">
                    <svg class="w-6 h-6 mr-3 text-green-500" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
                    <div>
                        <p class="font-bold">Thành công!</p>
                        <p>{{ session('success') }}</p>
                    </div>
                </div>
            </div>
        @endif

        {{-- Lưới các cấp độ HSK --}}
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            @php
            $levelStyles = [
                1 => ['accent' => 'green-500'], 2 => ['accent' => 'green-500'],
                3 => ['accent' => 'yellow-500'], 4 => ['accent' => 'orange-500'],
                5 => ['accent' => 'red-500'], 6 => ['accent' => 'purple-500'],
            ];
            @endphp

            @forelse($levels as $level)
                @php
                    $style = $levelStyles[$level->id] ?? ['accent' => 'gray-500'];
                @endphp
                <a href="{{ route('vocabulary.level', $level->id) }}"
                   class="group block bg-white rounded-xl border-t-4 border-{{ $style['accent'] }} p-6 shadow-md hover:shadow-2xl hover:-translate-y-2 hover:ring-2 hover:ring-offset-2 hover:ring-{{ $style['accent'] }} transition-all duration-300 flex flex-col">
                    <div class="flex-grow">
                        <div class="flex justify-between items-start mb-4">
                            <h3 class="text-3xl font-extrabold text-slate-800">HSK {{ $level->id }}</h3>
                            <span class="text-4xl font-bold opacity-20 group-hover:opacity-100 group-hover:scale-110 transition-all duration-300 text-{{ $style['accent'] }}">
                                {{ $level->id }}
                            </span>
                        </div>
                        <p class="text-slate-500">
                            Cấp độ {{ $level->name ?? 'cơ bản' }}
                        </p>
                        
                        <div class="mt-4 pt-4 border-t border-slate-100 space-y-2 text-sm text-slate-600">
                            <p class="flex items-center">
                                <svg class="w-4 h-4 mr-2 text-slate-400" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M12 6.042A8.967 8.967 0 006 3.75c-1.052 0-2.062.18-3 .512v14.25A8.987 8.987 0 016 18c2.305 0 4.408.867 6 2.292m0-14.25a8.966 8.966 0 016-2.292c1.052 0 2.062.18 3 .512v14.25A8.987 8.987 0 0018 18a8.967 8.967 0 00-6 2.292m0-14.25v14.25" /></svg>
                                <strong>{{ $level->vocabularies_count }}</strong>&nbsp;từ vựng
                            </p>
                            <p class="flex items-center">
                                <svg class="w-4 h-4 mr-2 text-slate-400" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M8.25 6.75h12M8.25 12h12m-12 5.25h12M3.75 6.75h.007v.008H3.75V6.75zm.375 0a.375.375 0 11-.75 0 .375.375 0 01.75 0zM3.75 12h.007v.008H3.75V12zm.375 0a.375.375 0 11-.75 0 .375.375 0 01.75 0zm-.375 5.25h.007v.008H3.75v-.008zm.375 0a.375.375 0 11-.75 0 .375.375 0 01.75 0z" /></svg>
                                <strong>{{ $level->examples_count }}</strong>&nbsp;ví dụ
                            </p>
                        </div>
                    </div>

                    <div class="text-right mt-6">
                        <span class="font-semibold text-slate-500 group-hover:text-{{ $style['accent'] }} transition-colors">
                            Bắt đầu ôn tập &rarr;
                        </span>
                    </div>
                </a>
            @empty
                <div class="md:col-span-2 lg:col-span-3 text-center bg-white p-12 rounded-lg shadow-md">
                    <h3 class="mt-2 text-sm font-medium text-slate-900">Không tìm thấy dữ liệu</h3>
                    <p class="mt-1 text-sm text-slate-500">Chưa có cấp độ HSK nào trong cơ sở dữ liệu. Vui lòng chạy seeder.</p>
                </div>
            @endforelse
        </div>
    </main>
</div>
```
- Giao diện:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2b165a75-1e2b-4b07-8196-7891443f6b6a" />

### 4. Database Migrations
- Khái niệm **DataBase Model**:
Là một Class, là một đối tượng 
Đối tượng được miêu tả thông qua các biến thành viên và các phương thức hoạt động.


### Code
- Ví dụ: Một Từ Vựng bao gồm chữ cứng, phiên âm, loại từ, nghĩa...
```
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
- Khái niệm **Migrations Model**: 
Cho phép tạo, sửa đổi và xóa các bảng trong cơ sở dữ liệu thông qua mã nguồn thay vì phải thực hiện các thao tác trực tiếp trên cơ sở dữ liệu. Mỗi migration được định nghĩa trong một tệp PHP và chứa hai phương thức chính: ```up``` và ```down```.

- Phương thức ```up```: Được sử dụng để thực hiện các thay đổi trong cơ sở dữ liệu, chẳng hạn như tạo bảng mới hoặc thêm cột vào bảng hiện có

- Phương thức``` down```: Được sử dụng để hoàn tác các thay đổi mà phương thức```up``` đã thực hiện. Điều này hữu ích khi cần quay lại trạng thái trước đó của cơ sở dữ liệu.
 
### Code
- Ví dụ:
```
 return new class extends Migration
{
    /**
     * Run the migrations.
     */

    public function up(): void
    {
        Schema::create('vocabulary_examples', function (Blueprint $table) {
            $table->id();
            $table->foreignId('vocabulary_id')->constrained()->onDelete('cascade');
            $table->text('sentence');      // Ví dụ bằng chữ Hán
            $table->text('pinyin')->nullable();       // Pinyin của ví dụ
            $table->text('meaning');       // Nghĩa tiếng Việt của ví dụ
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('vocabulary_examples');
    }
};

```

### 5. Eloquent ORM in Laravel
- Định nghĩa: Eloquent ORM trong Laravel là thư viện quản lý cơ sở dữ liệu theo hướng đối tượng (Object Relational Mapping – ORM), giúp bạn làm việc với dữ liệu trong database một cách tự nhiên như làm việc với các đối tượng (object) trong PHP, thay vì phải viết truy vấn SQL thủ công.
- Hiểu đơn giản: Eloquent biến mỗi bảng (table) trong database thành một Model (class PHP). Mỗi dòng dữ liệu (record) trong bảng sẽ tương ứng với một object của Model đó.

### Ví dụ:
Thay vì viết:
``` INSERT INTO vocabularies (word, pinyin, meaning) VALUES ('你好', 'nǐ hǎo', 'Xin chào'); ```
-> Dùng Eloquent:
```Vocabulary::create([
    'word' => '你好',
    'pinyin' => 'nǐ hǎo',
    'word_type' => 'Động từ',
]);
```

### 6. Middleware 

### 7. Authentication

### 8. Blade Templating System

