### HTTP، API و الگوی cmd/internal

الگوی معمول:

- ورودی `cmd/api/main.go` برای بوت‌استرپ و wiring
- پکیج `internal/api` شامل روتینگ، هندلرها، DTO و middleware
- استخراج مشترکات به `go-utils/controller`

نکات عملی:

- استفاده از `context.Context` در کل مسیر درخواست
- `validator` برای ورودی‌ها و `pagination` آماده در `go-utils`
- middleware برای لاگ، ریکاوری، متریک و auth

#### CRUD الگوهای عملی

- GET `/items` و GET `/items/{id}`: فیلتر/صفحه‌بندی، 404 در صورت نبود.
- POST `/items`: اعتبارسنجی DTO ورودی، 201 + `Location`.
- PUT/PATCH `/items/{id}`: idempotent (PUT) یا partial update (PATCH).
- DELETE `/items/{id}`: 204 در موفقیت، 404 در صورت نبود.

نمونهٔ اجرایی امنیت و CRUD: [طراحی API و امنیت](./19-طراحی-API-و-امنیت.md)

### از پایه تا پیشرفته

1) پایه: Handler ساده
```go
http.HandleFunc("/ping", func(w http.ResponseWriter, r *http.Request){
    w.Header().Set("Content-Type", "application/json")
    w.Write([]byte(`{"pong":true}`))
})
```

2) DTO و اعتبارسنجی ورودی
```go
type createItemDTO struct{ Name string `json:"name"` }
// trim + چک طول/الگو + پیام خطای کاربرپسند
```

3) صفحه‌بندی و فیلتر
```go
pageStr := r.URL.Query().Get("page")
sizeStr := r.URL.Query().Get("size")
// پیش‌فرض امن: page=1 size=20 و سقف size=100
```

4) مدیریت خطا و پاسخ یکنواخت
```go
type apiError struct{ Code, Message string }
type apiResp struct{ Data any `json:"data,omitempty"`; Error *apiError `json:"error,omitempty"` }
```

5) نسخه‌بندی (Versioning)
- مسیر: `/v1/...`
- هدر: `Accept: application/vnd.example.v1+json`

6) Idempotency
- برای POSTهای حساس (پرداخت/ایجاد تکرارناپذیر): هدر `Idempotency-Key`

7) ETag و کش پاسخ
- محاسبهٔ ETag برای منابع GET و پاسخ 304 در صورت تطابق `If-None-Match`

### نمونه کد یکپارچه (استخراج‌شده از نمونهٔ `api-secure`)
```go
// GET /items/{id}: با ETag
func handleItemByID(w http.ResponseWriter, r *http.Request) {
    // محاسبه ETag بر اساس نمای JSON شیء
    // مقایسه با If-None-Match و بازگشت 304
}
```

### پرسش‌های متداول (FAQ)
- چگونه سایز بدنهٔ درخواست را محدود کنیم؟
    - با `http.MaxBytesReader(w, r.Body, N)` یا ریَپر روی `r.Body`.
- چگونه CORS امن فعال کنیم؟
    - Originهای مجاز، متدها و هدرها را محدود کنید، Preflight را پاسخ دهید.
- چه زمانی PUT و چه زمانی PATCH؟
    - PUT جایگزینی کامل منبع؛ PATCH به‌روزرسانی جزئی.

