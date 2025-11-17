### HTTP، API و الگوی cmd/internal

این فصل از Handler ساده تا API تولیدی با امنیت، لاگ، متریک و نسخه‌بندی را پوشش می‌دهد.

**فهرست راهبری**

| مرحله | موضوع                                          | خروجی                            |
|-------|------------------------------------------------|----------------------------------|
| 1     | [ساختار لایهٔ وب](#ساختار-لایهٔ-وب)            | تفکیک `cmd/api` و `internal/api` |
| 2     | [پیکربندی سرور](#پیکربندی-سرور-و-زمان‌بندی‌ها) | زمان‌بندی‌ها و graceful shutdown |
| 3     | [Handler پایه](#handler-پایه)                  | پاسخ JSON ساده                   |
| 4     | [قرارداد پاسخ](#قرارداد-پاسخ-یکنواخت)          | `APIResp` و writer مشترک         |
| 5     | [اعتبارسنجی و DTO](#اعتبارسنجی-ورودی-و-dto)    | الگوی DTO و پاکسازی ورودی        |
| 6     | [صفحه‌بندی و فیلتر](#صفحه‌بندی-و-فیلتر)        | کنترل query params امن           |
| 7     | [Middleware ضروری](#middleware-های-ضروری)      | لیست حداقلی لاگ/امنیت            |
| 8     | [کش و ETag](#کش-و-etag)                        | پشتیبانی از 304                  |
| 9     | [Idempotency](#idempotency)                    | جلوگیری از عملیات تکراری         |
| 10    | [امنیت پایه](#security-پایه)                   | هدرها، CORS، TLS                 |
| 11    | [نسخه‌بندی API](#نسخه‌بندی-api)                | مسیر یا هدر اختصاصی              |
| 12    | [مستندسازی](#تولید-مستندات-openapiswagger)     | تولید Swagger                    |
| 13    | [متریک و مانیتورینگ](#متریک-و-مانیتورینگ)      | زمان پاسخ و خطاها                |
| 14    | [نمونهٔ CRUD](#نمونهٔ-crud-قراردادها)          | قرارداد وضعیت‌ها                 |
| 15    | [نکات پیشرفته](#نکات-پیشرفته)                  | Streaming، WebSocket، gRPC       |
| 16    | [FAQ](#پرسش‌های-متداول-faq)                    | پاسخ به سوال‌های اجرایی          |

## ساختار لایهٔ وب

- `cmd/api/main.go`: بوت‌استرپ، سیم‌کشی وابستگی‌ها، راه‌اندازی سرور، سیگنال‌ها.
- `internal/api`: روتینگ، هندلرها، DTO، middleware، پاسخ یکنواخت.

روترها: `net/http` کافی است؛ برای مسیرهای پیچیده از `chi` یا `gorilla/mux` استفاده کنید.

## پیکربندی سرور و زمان‌بندی‌ها

```go
srv := &http.Server{
  Addr:              cfg.HTTPAddr,
  Handler:           router,
  ReadHeaderTimeout: 5 * time.Second,
  ReadTimeout:       10 * time.Second,
  WriteTimeout:      10 * time.Second,
  IdleTimeout:       60 * time.Second,
}
```

خاتمهٔ ایمن: با `context.WithTimeout` و `srv.Shutdown`.

## Handler پایه

```go
http.HandleFunc("/ping", func(w http.ResponseWriter, r *http.Request){
  w.Header().Set("Content-Type", "application/json; charset=utf-8")
  _, _ = w.Write([]byte(`{"pong":true}`))
})
```

## قرارداد پاسخ یکنواخت

```go
type APIError struct{ Code, Message string }
type APIResp struct{
  Data  any      `json:"data,omitempty"`
  Error *APIError `json:"error,omitempty"`
}

func writeJSON(w http.ResponseWriter, status int, v any) {
  w.Header().Set("Content-Type", "application/json; charset=utf-8")
  w.WriteHeader(status)
  json.NewEncoder(w).Encode(v)
}
```

## اعتبارسنجی ورودی و DTO

```go
type CreateItemDTO struct{ Name string `json:"name"` }
// trim، طول، الگو و پیام خطای کاربرپسند
```

## صفحه‌بندی و فیلتر

```go
page, size := 1, 20
if p := r.URL.Query().Get("page"); p != "" { page = clampAtoi(p, 1, 1_000_000) }
if s := r.URL.Query().Get("size"); s != "" { size = clampAtoi(s, 1, 100) }
```

## Middleware های ضروری

- لاگینگ درخواست، ریکاوری پانیک، CORS امن، محدودیت اندازهٔ بدنه، Rate Limit، متریک Prometheus، Auth.

## کش و ETag

- برای GET منابع، `ETag` بسازید و در صورت تطابق `If-None-Match`، `304 Not Modified` برگردانید.

## Idempotency

- برای عملیات حساس POST از `Idempotency-Key` استفاده کنید و نتیجه را cache کنید.

## Security پایه

- `Content-Type` دقیق، محدودیت اندازهٔ بدنه، CORS با allowlist، هدرهای امنیتی (CSP, HSTS, X-Content-Type-Options).
- TLS اجباری در تولید؛ پشت Ingress/Proxy.

## نسخه‌بندی API

- مسیر (`/v1/...`) یا هدر (`Accept: application/vnd.example.v1+json`).

## تولید مستندات (OpenAPI/Swagger)

- از کامنت‌ها/Annotationها برای تولید خودکار Swagger استفاده کنید؛ فایل JSON را سرو کنید.

## متریک و مانیتورینگ

- زمان پاسخ، تعداد درخواست‌ها، کدهای وضعیت، خطاها، و گِیج‌های مربوط به منابع را ثبت کنید.

## نمونهٔ CRUD قراردادها

- GET `/items` و GET `/items/{id}`: 200 یا 404.
- POST `/items`: 201 + هدر `Location`.
- PUT/PATCH `/items/{id}`: PUT idempotent؛ PATCH برای partial update.
- DELETE `/items/{id}`: 204 در موفقیت.

نمونهٔ مباحث امنیتی: [طراحی API و امنیت](./19-طراحی-API-و-امنیت.md)

## نکات پیشرفته

- Streaming و فایل‌های حجیم: `io.Copy` و `http.Flusher`.
- وب‌سوکت/Server-Sent Events برای رویدادهای زنده.
- gRPC برای ارتباط سرویس‌به‌سرویس با قرارداد قوی.

## پرسش‌های متداول (FAQ)

- محدودسازی اندازهٔ بدنه؟ `http.MaxBytesReader(w, r.Body, N)`.
- CORS امن؟ فقط Origin/Method/Header های مجاز؛ پاسخ Preflight.
- انتخاب PUT یا PATCH؟ PUT جایگزینی کامل؛ PATCH به‌روزرسانی جزئی.

