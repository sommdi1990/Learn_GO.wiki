### Goroutines

**مرور سریع**  
Goroutine سبک‌ترین واحد اجرای همزمان در Go است که توسط runtime مدیریت می‌شود. این متن نسخهٔ
مشروح [Go by Example - Goroutines](https://gobyexample.com/goroutines) است و از مقدمات تا سازوکار زمان‌بندی را پوشش
می‌دهد.

**داخل `goroutines.go`**

- هر بار که `go f("direct")` را صدا می‌زنید، تابع در goroutine مستقل اجرا می‌شود.
- main صبر نمی‌کند مگر اینکه مکانیزم همگام‌سازی (مثل `time.Sleep`, channel, WaitGroup) داشته باشید؛ نمونهٔ فایل برای
  سادگی از `time.Sleep` استفاده می‌کند.
- می‌توان goroutine از literal تابع ناشناس ساخت:
  ```go
  go func(msg string) {
      fmt.Println(msg)
  }("going")
  ```

**نکات پیشرفته**

- به جای `time.Sleep` از `sync.WaitGroup` یا channel استفاده کنید تا پایان کار goroutine تضمین شود.
- Goroutineها ارزان‌اند (کیلوبایت حافظه) اما بی‌نهایت هم نیستند؛ نشت goroutine باعث مصرف RAM و CPU می‌شود.
- با `runtime.NumGoroutine()` می‌توانید تعداد جاری را مانیتور کنید.

**اجرای نمونه**

```bash
cd /home/soroush/go/Learn_GO/samples/gobyexample
go run goroutines.go
```

**تمرین تکمیلی**

- سیستم worker ساده بسازید که چند goroutine وظایف را از channel بخوانند.
- توقف تمیز را با `context.WithCancel` و بستن channel پیاده کنید.

