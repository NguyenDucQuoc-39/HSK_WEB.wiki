
# Sprint 7 – RESTful API & API Controller (Tuần 7)

## Mục tiêu
- Mở API cho tài nguyên **vocabularies** (CRUD đầy đủ).
- API **trả JSON**, dùng **HTTP status code** chuẩn và có **validate** đầu vào.

---

## Nội dung cần làm
- Khai báo **routes API** trong `routes/api.php` bằng `Route::apiResource(...)`.
- Viết **API Controller** (index/show/store/update/destroy) trả JSON + `validate()`.

---

## Code minh chứng 

### 1) `routes/api.php`
```php
// routes/api.php
use App\Http\Controllers\Api\VocabularyController;

Route::apiResource('vocabularies', VocabularyController::class);
````

### 2) `app/Http/Controllers/Api/VocabularyController.php`

```php
// app/Http/Controllers/Api/VocabularyController.php
namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use Illuminate\Http\Request;
use App\Models\Vocabulary;

class VocabularyController extends Controller
{
    // Lấy danh sách từ vựng
    public function index()
    {
        return response()->json(Vocabulary::all());
    }

    // Thêm từ mới
    public function store(Request $request)
    {
        $validated = $request->validate([
            'word' => 'required|string|max:255',
            'meaning' => 'required|string',
        ]);
        $vocab = Vocabulary::create($validated);
        return response()->json($vocab, 201);
    }

    // Lấy 1 từ
    public function show($id)
    {
        return response()->json(Vocabulary::findOrFail($id));
    }

    // Cập nhật từ
    public function update(Request $request, $id)
    {
        $vocab = Vocabulary::findOrFail($id);
        $vocab->update($request->all());
        return response()->json($vocab);
    }

    // Xóa từ
    public function destroy($id)
    {
        Vocabulary::destroy($id);
        return response()->json(null, 204);
    }
}
```

---


* **Thunder Client** chạy endpoint:

  * `GET  /api/vocabularies` → 200
<img width="1920" height="1032" alt="Image" src="https://github.com/user-attachments/assets/07b67ca3-6431-49c1-8c6f-7b8b7266b2c1" />
  * `GET  /api/vocabularies/{id}` → 200 (hoặc 404 nếu không tồn tại).
<img width="1920" height="1032" alt="Image" src="https://github.com/user-attachments/assets/4b242e14-353f-4bad-8406-fcc8302f73ef" />
  * `POST /api/vocabularies` → 201 
<img width="1920" height="1032" alt="Image" src="https://github.com/user-attachments/assets/482858c6-5a2a-4dbb-9baf-2790c04401b5" />
  * `PUT  /api/vocabularies/{id}` → 200.
<img width="1920" height="1032" alt="Image" src="https://github.com/user-attachments/assets/a4df96f7-4f74-4aed-9311-0b2cb0f9a461" />
  * `DELETE /api/vocabularies/{id}` → 204.
<img width="1920" height="1032" alt="Image" src="https://github.com/user-attachments/assets/8ebea6d1-2fa6-4dcb-ad61-37cf30b824c6" />
* Chèn ảnh log/response vào wiki:
  ![alt](url)

```

