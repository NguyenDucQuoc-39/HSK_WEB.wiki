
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

## Demo cần có

* **Postman/Insomnia** chạy đủ 5 endpoint:

  * `GET  /api/vocabularies` → 200, trả JSON list.
  * `GET  /api/vocabularies/{id}` → 200 (hoặc 404 nếu không tồn tại).
  * `POST /api/vocabularies` → 201, body có `word`, `meaning`.
  * `PUT  /api/vocabularies/{id}` → 200.
  * `DELETE /api/vocabularies/{id}` → 204.
* Chèn ảnh log/response vào wiki:
  `docs/images/week7/api-list.png`, `api-show.png`, `api-create-201.png`, `api-update-200.png`, `api-delete-204.png`.

---

## Definition of Done (Tuần 7)

* `routes/api.php` có `Route::apiResource('vocabularies', ...)` hoạt động. (
* `VocabularyController` (API) đủ 5 action, **trả JSON** + **validate** như trên. 

```

