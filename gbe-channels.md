### Channels

**مرور سریع**  
Channels امکان تبادل امن داده بین goroutineها را فراهم می‌کنند. این توضیحات بر
پایهٔ [Go by Example - Channels](https://gobyexample.com/channels) است و مفاهیم بافر، جهت‌دار و همگام‌سازی را پوشش
می‌دهد.

**آنچه در `channels.go` نشان داده شده**

- ساخت channel بدون بافر: `messages := make(chan string)`. ارسال/دریافت بلاک می‌شود تا طرف مقابل حاضر شود.
- ارسال از goroutine و دریافت در main با `<-messages`.
- مثال با channel بافر شده: `buffered := make(chan string, 2)` که اجازه می‌دهد دو پیام قبل از گیرنده ذخیره شود.

**نکات پیشرفته**

- جهت channel را می‌توان در امضای تابع مشخص کرد: `func ping(pings chan<- string, msg string)`.
- بستن channel (`close(ch)`) به گیرنده می‌گوید داده‌ای باقی نمانده؛ با الگوی `for msg := range ch` می‌توانید مصرف کنید.
- از `select` برای multiplex کردن چند channel استفاده کنید (در صفحهٔ مربوط توضیح داده شده).
- دسترسی همزمان به map یا slice از طریق channel پیام‌محور می‌تواند نیاز به قفل را حذف کند.

**اجرای نمونه**

```bash
cd /home/soroush/go/Learn_GO/samples/gobyexample
go run channels.go
```

**تمرین تکمیلی**

- pipeline ساده بسازید که داده را از یک channel بگیرد، پردازش کند و به channel بعدی بفرستد.
- رفتار channel بافر صفر، یک و چند را اندازه‌گیری کنید و latency را بسنجید.

