# Sprint 5 — Middleware, Authentication & Blade Template (Tuần 5)

## Mục tiêu

* Bảo vệ route bằng **middleware `auth`**, yêu cầu đăng nhập trước khi thao tác.
* Hoàn thiện **layout Blade** (hiển thị flash message), giữ giao diện form gọn gàng.
* Chạy được **luồng end-to-end**: *login → vào trang “Ôn tập” → thêm từ vựng → nhận flash message*.

---

## Nội dung cần làm

### 1) Bật bảo vệ bằng `auth` cho các tính năng

> Dùng **route group** gắn middleware `auth` để chỉ người dùng đăng nhập mới truy cập được.

```php
<?php

use App\Http\Controllers\ProfileController;
use App\Http\Controllers\VocabularyController;
use Illuminate\Support\Facades\Route;

Route::middleware('auth')->group(function () {
    // Hồ sơ cá nhân (Profile)
    Route::get('/profile', [ProfileController::class, 'edit'])->name('profile.edit');
    Route::patch('/profile', [ProfileController::class, 'update'])->name('profile.update');
    Route::delete('/profile', [ProfileController::class, 'destroy'])->name('profile.destroy');

    // Ôn tập từ vựng (Vocabulary)
    Route::get('/on-tap', [VocabularyController::class, 'index'])->name('on-tap');
    Route::post('/on-tap', [VocabularyController::class, 'store'])->name('vocabulary.store');
    Route::put('/on-tap/{id}', [VocabularyController::class, 'update'])->name('vocabulary.update');
    Route::delete('/on-tap/{id}', [VocabularyController::class, 'destroy'])->name('vocabulary.destroy');

    // Phân cấp/flashcard (tùy dùng)
    Route::get('/on-tap/hsk/{id}', [VocabularyController::class, 'showByLevel'])->name('vocabulary.level');
    Route::get('/on-tap/{id}/flashcard', [VocabularyController::class, 'flashcardReview'])->name('vocabulary.flashcard');
});
```



**Giải thích ngắn gọn**

---

### 2) Controller xử lý & set flash message

> Sau khi thao tác (thêm/sửa/xóa), controller **redirect** kèm `session('success')` để layout hiển thị thông báo.

```php
<?php
// ProfileController: ví dụ các action cơ bản
public function edit(Request $request)
{
    return view('profile.edit', ['user' => $request->user()]);
}

public function update(Request $request)
{
    $request->user()->update($request->all());
    return redirect()->route('profile.edit')->with('status', 'Profile updated!');
}

public function destroy(Request $request)
{
    $request->user()->delete();
    return redirect('/')->with('status', 'Account deleted!');
}
```



```php
<?php
// VocabularyController: create từ vựng & (tùy chọn) tạo ví dụ đi kèm
public function store(Request $request)
{
    $validatedVocab = $request->validate([
        'word'        => 'required|string|max:50',
        'pinyin'      => 'required|string|max:100',
        'word_type'   => 'nullable|string|max:50',
        'meaning'     => 'required|string|max:255',
        'level_id'    => 'required|exists:hsk_levels,id',
    ]);

    $vocabulary = Vocabulary::create($validatedVocab);

    if ($request->filled('example_sentence') && $request->filled('example_meaning')) {
        $validatedExample = $request->validate([
            'example_sentence' => 'required|string',
            'example_pinyin'   => 'nullable|string',
            'example_meaning'  => 'required|string',
        ]);
        $vocabulary->examples()->create([
            'sentence' => $validatedExample['example_sentence'],
            'pinyin'   => $validatedExample['example_pinyin'],
            'meaning'  => $validatedExample['example_meaning'],
        ]);
    }

    return redirect()->route('on-tap')->with('success', 'Từ vựng và ví dụ đã được thêm thành công!');
}
```



---

### 3) Blade Template — form thêm từ vựng & sẵn sàng flash message

> Form có `@csrf`; giao diện tối giản, đúng “shape” dữ liệu tuần 4.

```php
{{-- resources/views/vocabulary/on-tap.blade.php (đoạn form) --}}
<form action="{{ route('vocabulary.store') }}" method="POST" class="space-y-5">
    @csrf
    <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
        <div>
            <label for="word" class="block text-sm font-medium">Chữ Hán *</label>
            <input type="text" name="word" id="word" class="w-full border rounded-lg" required>
        </div>
        <div>
            <label for="pinyin" class="block text-sm font-medium">Pinyin *</label>
            <input type="text" name="pinyin" id="pinyin" class="w-full border rounded-lg" required>
        </div>
        <div>
            <label for="word_type" class="block text-sm font-medium">Loại từ</label>
            <input type="text" name="word_type" id="word_type" class="w-full border rounded-lg">
        </div>
        <div>
            <label for="meaning" class="block text-sm font-medium">Nghĩa tiếng Việt *</label>
            <input type="text" name="meaning" id="meaning" class="w-full border rounded-lg" required>
        </div>
    </div>

    <div>
        <label for="level_id" class="block text-sm font-medium">Cấp độ HSK *</label>
        <select name="level_id" id="level_id" class="w-full border rounded-lg" required>
            <option value="" disabled selected>-- Chọn cấp độ --</option>
            @foreach($levels as $level)
                <option value="{{ $level->id }}">HSK {{ $level->id }}</option>
            @endforeach
        </select>
    </div>

    {{-- Khối ví dụ (tùy chọn) --}}
    <div class="border-t pt-5 space-y-4">
        <h4 class="text-md font-semibold">Ví dụ minh họa (tùy chọn)</h4>
        <textarea name="example_sentence" rows="2" class="w-full border rounded-lg" placeholder="Ví dụ: 我爱学习汉语。"></textarea>
        <input type="text" name="example_pinyin" class="w-full border rounded-lg" placeholder="Ví dụ: Wǒ ài xuéxí Hànyǔ.">
        <textarea name="example_meaning" rows="2" class="w-full border rounded-lg" placeholder="Ví dụ: Tôi yêu học tiếng Hán."></textarea>
    </div>

    <div class="flex justify-end gap-4 pt-4">
        <button type="submit" class="px-6 py-2 rounded-lg">Lưu Từ</button>
    </div>
</form>
```



> **Gợi ý đặt flash message trong layout**
> (Trang wiki đã nêu yêu cầu hiển thị `session('success')`/`session('error')`; bạn có thể thêm đoạn sau ở layout để hiện thông báo.)

```php
{{-- resources/views/layouts/app.blade.php (đoạn flash) --}}
@if (session('success'))
    <div class="mb-4 rounded-lg p-3 bg-green-100 text-green-800">
        {{ session('success') }}
    </div>
@endif
@if (session('error'))
    <div class="mb-4 rounded-lg p-3 bg-red-100 text-red-800">
        {{ session('error') }}
    </div>
@endif
```

---

## Demo cần có 

* **Luồng trình diễn**:
  `login` → truy cập **/on-tap** (được bảo vệ bởi `auth`) → mở form → **submit thêm từ vựng** → **flash message “Thêm thành công”** hiển thị → redirect về trang danh sách. (Yêu cầu “đúng tuần 5”: xác thực + middleware + Blade hiển thị thông báo). 

**Ảnh cần chèn (sau này):**

1. Màn hình đăng nhập.
<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/b2ae9a79-ac91-4774-8f17-e6708f5aa50f" />

2. Trang `/on-tap` sau khi login thành công.
<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/12138fb9-d165-4d33-b2a8-05bada953acd" />

3. Ảnh flash message xuất hiện sau khi tạo từ vựng.

