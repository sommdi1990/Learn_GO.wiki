### HTTP Server

**مرور سریع**  
بستهٔ `net/http` ساخت سرور وب را بسیار ساده می‌کند. این صفحه
گسترش‌یافتهٔ [Go by Example - HTTP Servers](https://gobyexample.com/http-servers) است و از تعریف handler تا مدیریت
مسیرهای مختلف را در بر می‌گیرد.

**آنچه در `httpserver.go` پیاده شده**

- تعریف handler ساده با `http.HandleFunc("/", handler)` که `fmt.Fprintf` را برای پاسخ استفاده می‌کند.
- مدیریت مسیر خاص مثل `/hello` و `assets`.
- راه‌اندازی سرور با `http.ListenAndServe(":8090", nil)` که از `DefaultServeMux` بهره می‌برد.

**نکات حرفه‌ای**

- برای کنترل دقیق‌تر، به جای `nil` یک `http.ServeMux` سفارشی بسازید یا از routerهایی مانند `chi` و `gorilla/mux` استفاده
  کنید.
- حتماً خطای `ListenAndServe` را بررسی کنید:
  ```go
  log.Fatal(http.ListenAndServe(addr, mux))
  ```
- زمان‌بندی: با `http.Server{ReadTimeout: 5 * time.Second, ...}` می‌توان سرور production-ready ساخت.
- برای graceful shutdown از `http.Server.Shutdown(ctx)` استفاده کنید تا درخواست‌های جاری کامل شوند.

**اجرای نمونه**

```bash
cd /home/soroush/go/Learn_GO/samples/gobyexample
go run httpserver.go
# سپس به http://localhost:8090 مراجعه کنید
```

**تمرین تکمیلی**

- middleware ساده بنویسید که مدت زمان هر درخواست را لاگ کند.
- پاسخ JSON و هندلینگ خطا (کد وضعیت مناسب) را اضافه کنید تا API مینیمال شکل بگیرد.

