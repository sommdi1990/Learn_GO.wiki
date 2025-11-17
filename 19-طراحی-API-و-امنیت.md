### طراحی API و امنیت در سرویس‌های Go

این راهنما اصول طراحی API، نکات امنیتی و الگوهای پیاده‌سازی را پوشش می‌دهد. نمونهٔ اجرایی: `samples/api-secure`.

**فهرست راهبری**

| مرحله | موضوع                                               | خروجی                             |
|-------|-----------------------------------------------------|-----------------------------------|
| 1     | [اصول طراحی REST](#اصول-طراحی-rest)                 | قرارداد مسیر/متد/کد وضعیت         |
| 2     | [نکات امنیتی کلیدی](#نکات-امنیتی-کلیدی)             | احراز هویت، مجوز، CORS، هدرها     |
| 3     | [تهدیدها و مقابله](#تهدیدها-و-مقابله)               | Injection، DoS، Auth Bypass       |
| 4     | [هدرها و CORS](#هدرها-و-cors)                       | پیکربندی هدرهای دفاعی             |
| 5     | [احراز هویت API Key/JWT](#احراز-هویت-api-key-و-jwt) | انتخاب مکانیزم و نمونه‌های اجرا   |
| 6     | [Rate Limiting](#rate-limiting)                     | سطوح و پیاده‌سازی Redis           |
| 7     | [ETag و Cache](#etag-و-cache)                       | مدیریت کش پاسخ‌های GET            |
| 8     | [مثال عملی](#مثال-عملی-مبتنی-بر-نمونهٔ-api-secure)  | snippet های کلیدی در `api-secure` |
| 9     | [پرسش‌های متداول](#پرسش‌های-متداول-faq)             | TLS، تفاوت 401/403، replay        |
| 10    | [اعتبارسنجی ورودی](#اعتبارسنجی-ورودی)               | DTO امن و محدودیت اندازه          |
| 11    | [ثبت رخداد و مانیتورینگ](#ثبت-رخداد-و-مانیتورینگ)   | لاگ ساخت‌یافته و متریک            |
| 12    | [مدیریت خطا](#مدیریت-خطا)                           | پاسخ یکنواخت و mapping            |
| 13    | [پاسخ‌های قابل کش](#پاسخ‌های-قابل-کش)               | کنترل Cache-Control و ETag        |

#### اصول طراحی REST

- منابع (Resource) با اسم جمع: `/users`, `/orders`
- شناسه‌ها در مسیر: `/users/{id}`
- متدها: `GET` (خواندن)، `POST` (ایجاد)، `PUT/PATCH` (به‌روزرسانی)، `DELETE` (حذف)
- کدهای وضعیت مناسب: `200/201/204/400/401/403/404/409/422/429/500`
- پاسخ JSON با ساختار ثابت: `{ "data": ..., "error": {"code":"","message":""} }`

#### نکات امنیتی کلیدی

- احراز هویت: توکن Bearer یا کلید API (حداقل)
- مجوزدهی: بررسی نقش/مالکیت منبع
- محدودسازی نرخ (Rate Limiting): بر اساس IP/کلید
- CORS امن: مبادی مجاز، روش‌ها و هدرهای مجاز، `OPTIONS`
- ورودی امن: اعتبارسنجی سخت‌گیرانه و محدودیت اندازهٔ بدنه
- خطاها: عدم افشای جزئیات داخلی در پیام کاربر
- هدرهای امنیتی: `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`
- TLS اجباری در محیط‌های غیرمحلی

افزوده‌های مهم:

- CSRF برای درخواست‌های stateful (کوکی): SameSite=Lax/Strict، CSRF token.
- SSRF: whitelist مقصدها، عدم فوروارد هدرهای ورود.
- Mass Assignment: DTOهای حداقلی و bind امن.
- Logging امن: عدم لاگ رازها/PII؛ استفاده از `request_id`.

#### تهدیدها و مقابله
- Injection (SQL/JSON/Path): پاکسازی ورودی، پارامترایز، whitelist
- DoS: محدودسازی نرخ، محدودیت سایز بدنه، timeoutها، صف‌بندی
- Auth Bypass: اعتبارسنجی توکن، انقضا، revocation، scoped tokens
- Data Exposure: حداقل‌سازی فیلدها، mask، ETag/Cache صحیح

#### هدرها و CORS
مثال هدرهای پیشنهادی:
```http
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: no-referrer
Content-Security-Policy: default-src 'none'
```
پیکربندی CORS امن:
```text
Allow-Origin: https://example.com
Allow-Methods: GET,POST,PUT,PATCH,DELETE
Allow-Headers: Content-Type,Authorization,X-API-Key
```

#### احراز هویت: API Key و JWT
- API Key: ساده، مناسب سرویس-به-سرویس، نگه‌داری امن کلید.
- JWT: امضاشده، شامل claims (exp, sub, roles)، راستی‌آزمایی امضا و انقضا.
- RS256 (کلید نامتقارن) برای سرویس‌های توزیع‌شده؛ چرخش کلید با JWKS.
- OAuth2/OIDC برای لاگین کاربر و اتصال با IdP.

نمونهٔ pseudo-code برای JWT:
```go
// token := strings.TrimPrefix(r.Header.Get("Authorization"), "Bearer ")
// parse & validate signature, exp, audience, scope
```

نمونهٔ اجرایی: `samples/jwt-auth`
نمونهٔ پیشرفته RS256: `samples/jwt-rs256`

#### Rate Limiting
- سطوح: IP، کلید، مسیر
- پیاده‌سازی: توکن‌باکت در حافظه، یا Redis برای مقیاس‌پذیری
  نمونهٔ اجرایی Redis: `samples/redis-ratelimit`

#### ETag و Cache
- تولید ETag از نمای JSON/نسخهٔ رکورد
- احترام به `If-None-Match` و بازگشت 304

### مثال عملی (مبتنی بر نمونهٔ `api-secure`)
```go
// محدودیت سایز بدنه: حداکثر 1MB
r.Body = http.MaxBytesReader(w, r.Body, 1<<20)

// درخواست‌ها با request-id
rid := r.Header.Get("X-Request-ID")
if rid == "" { rid = generateID() }
w.Header().Set("X-Request-ID", rid)

// ETag روی GET
etag := computeETag(objJSON)
w.Header().Set("ETag", etag)
if inm := r.Header.Get("If-None-Match"); inm == etag { w.WriteHeader(http.StatusNotModified); return }

// احراز هویت JWT (HS256)
tok := strings.TrimPrefix(r.Header.Get("Authorization"), "Bearer ")
_, err := jwt.Parse(tok, func(t *jwt.Token) (any, error) { return []byte(os.Getenv("JWT_SECRET")), nil })

// متریک‌های Prometheus در /metrics و شمارش درخواست‌ها با labelهای path/method/status

// هدرهای امنیتی پایه
w.Header().Set("X-Content-Type-Options", "nosniff")
w.Header().Set("X-Frame-Options", "DENY")
w.Header().Set("Referrer-Policy", "no-referrer")
w.Header().Set("Content-Security-Policy", "default-src 'none'")
```

### پرسش‌های متداول (FAQ)
- آیا باید همواره TLS اجباری باشد؟ بله؛ حداقل در محیط‌های staging/production.
- تفاوت 401 و 403 چیست؟ 401 بدون احراز هویت معتبر؛ 403 مجوز کافی وجود ندارد.
- چگونه replay را کاهش دهیم؟ با Idempotency-Key برای عملیات حساس و تاریخ‌انقضا کوتاه توکن‌ها.

#### اعتبارسنجی ورودی

- استفاده از ساختار DTO جدا از مدل دیتابیس
- محدودیت طول رشته، الگوها، مقادیر مجاز
- Normalization و Trim ورودی‌ها

#### ثبت رخداد و مانیتورینگ

- لاگ ساخت‌یافته با `request_id`
- زمان پاسخ، وضعیت، اندازهٔ بدنه
- پراب‌های سلامت و متریک‌ها

#### مدیریت خطا

- نگاشت خطاهای دامنه‌ای به کدهای HTTP
- همواره یک پاسخ JSON واحد برگردانید

#### پاسخ‌های قابل کش

- `ETag`/`Last-Modified` برای منابع خواندنی
- کنترل cache با `Cache-Control`

نمونهٔ کامل را اجرا کنید: `samples/api-secure`.

