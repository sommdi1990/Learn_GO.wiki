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

