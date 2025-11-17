### Go by Example — فهرست مباحث و نمونه‌ها

این مجموعه بازآفرینی فارسی‌شدهٔ مباحث [Go by Example](https://gobyexample.com/) است. برای هر موضوع:

- توضیح مفصل فارسی در ویکی (`Learn_GO.wiki/gbe-*.md`)
- کد قابل اجرا در `samples/gobyexample/*.go`

با دنبال کردن ترتیب زیر می‌توانید از معرفی زبان تا مباحث همزمانی و I/O پیش بروید:

| سطح      | موضوع                              | توضیح کوتاه                                 |
|----------|------------------------------------|---------------------------------------------|
| مقدماتی  | [Hello World](./gbe-hello.md)      | ساختار فایل Go، تابع `main` و `fmt.Println` |
|          | [Values](./gbe-values.md)          | کار با اعداد، بولین و عملگرهای پایه         |
|          | [Variables](./gbe-variables.md)    | تعریف متغیر، `var`، `:=` و صفر منطقی        |
|          | [If/Else](./gbe-ifelse.md)         | شرط‌ها، statement مقدماتی و زنجیرهٔ تصمیم   |
|          | [For](./gbe-forloop.md)            | حلقهٔ شمارنده، while و بی‌نهایت             |
| میان‌سطح | [Arrays](./gbe-arrays.md)          | آرایهٔ طول ثابت، اندیس‌گذاری و چندبعدی      |
|          | [Slices](./gbe-slices.md)          | برش پویا، ظرفیت، `append` و `copy`          |
|          | [Maps](./gbe-maps.md)              | نگاشت کلید/مقدار، الگوی `value, ok`         |
|          | [Functions](./gbe-functions.md)    | چند خروجی، امضای نام‌دار، high-order        |
|          | [Errors](./gbe-errors.md)          | مدل خطای Go، خطای سفارشی، `errors.Is/As`    |
| پیشرفته  | [Goroutines](./gbe-goroutines.md)  | اجرای همزمان، زمان‌بندی و نکات نشت          |
|          | [Channels](./gbe-channels.md)      | تبادل پیام، جهت‌دار، بافر و الگوهای sync    |
|          | [JSON](./gbe-json.md)              | `encoding/json`، tags، encoder/decoder      |
|          | [HTTP Server](./gbe-httpserver.md) | ساخت سرور، routing پایه، نکات production    |

> هر ردیف جدول به فایل wiki اختصاصی لینک شده که شامل مرور، جزئیات کد، نکات پیشرفته و تمرین است.  
> نسخهٔ نمونه‌کدها در پوشه‌ی `samples/gobyexample` قرار دارد و مستقل اجرا می‌شوند.

**نحوهٔ اجرا**

```bash
cd /home/soroush/go/Learn_GO/samples/gobyexample
go run hello.go        # یا هر فایل دیگری مانند values.go
```

در صورت نیاز به build پایدار، از `go build <file>.go` استفاده کنید تا باینری تولید شود. هر مثال بدون وابستگی خارجی اجرا
می‌شود و می‌توانید خروجی را مستقیماً در ترمینال مشاهده کنید.

