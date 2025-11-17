### Errors

**مرور سریع**  
مدل خطا در Go مبتنی بر مقادیر است؛ تابع می‌تواند `error` بازگرداند و فراخواننده موظف است آن را بررسی کند. این بخش توضیح
کامل‌تری از [Go by Example - Errors](https://gobyexample.com/errors) ارائه می‌دهد.

**چه چیزی در `errors.go` وجود دارد؟**

- تعریف خطای سفارشی با پیاده‌سازی متد `Error() string` روی struct.
- بازگرداندن چند مقدار (`result, err := f(2)`).
- استفاده از `fmt.Println(err)` برای چاپ پیام کاربرپسند.
- مقایسهٔ خطا با `==` زمانی ممکن است که همان نمونه یا sentinel error باشد.

**نکات تکمیلی**

- از `errors.Is` و `errors.As` (Go 1.13+) برای مقایسهٔ تو در تو استفاده کنید، مخصوصاً وقتی با `fmt.Errorf("%w", err)`
  wrap می‌کنید.
- خطاهای موقتی را با interface اختصاصی (مانند `Temporary() bool`) مشخص کنید.
- برای context بیشتر می‌توانید از بسته‌های شخص ثالث مثل `github.com/pkg/errors` یا logging structure استفاده کنید، ولی
  مدل اصلی همان error value است.

**اجرای نمونه**

```bash
cd /home/soroush/go/Learn_GO/samples/gobyexample
go run errors.go
```

**از مقدمات تا پیشرفته**

- خطاهای نوعی (typed errors) تعریف کنید تا کد مصرف‌کننده بتواند با type assertion رفتار متفاوتی داشته باشد.
- در سرویس‌های بزرگ، سطح پیام (info/warn/error) و متادیتا را در کنار error مدیریت کنید تا رصد آسان شود.

