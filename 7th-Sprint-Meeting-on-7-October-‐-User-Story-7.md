# PHP Programming
## Chương 3: Tích hợp PHP với Laravel Khóa Coursera (Khóa 1)
### 1. Implementing PHP Libraries in Laravel

### 2. CSRF Protection and Session Security

### 3. Validating user input in Laravel

### 4. Developing Restful API in Laravel
- Định nghĩa: RESTful API là kiểu thiết kế giúp trao đổi dữ liệu qua giao thức HTTP.
Mỗi tài nguyên (ví dụ: “Từ vựng”) được truy cập thông qua endpoint URL và các HTTP method
### Ví dụ:
```
// routes/api.php
use App\Http\Controllers\Api\VocabularyController;

Route::apiResource('vocabularies', VocabularyController::class);
```
Dòng này tạo ra 5 endpoint RESTful là: lấy danh sách từ vựng, Lấy chi tiết 1 từ, Thêm từ mới, Cập nhật từ, Xóa từ.

### 5. API Controller
- Định nghĩa: API Controller là nơi viết logic xử lý cho các request mà RESTful API gửi đến.
### Ví dụ:
```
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
- Đây là API Controller, nó kế thừa từ ControllerXử lý các request từ RESTful API, trả về dữ liệu JSON, không trả về view HTML. Mỗi hàm (index, store, show, update, destroy) tương ứng với 1 HTTP Method trong RESTful API ở trên

### 6. Function in API Controller

### 7. Validating Functions in API Controller

### 8. API Development in Laravel