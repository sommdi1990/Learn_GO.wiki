### Job/Worker، Scheduler و RateLimiter

مشاهدات از پروژه‌ها:

- وجود `worker.go` برای اجرای پردازش‌های پس‌زمینه
- وجود پکیج‌های `ratelimiter/` و `scheduler/` در `event-processing`

نکات عملی:

- صف‌بندی کارها (Kafka/Redpanda) و مصرف‌کنندهٔ ایمن
- محدودسازی نرخ برای منابع خارجی
- زمان‌بندی کارهای دوره‌ای با backoff

### مثال

```go
ticker := time.NewTicker(time.Minute)
for range ticker.C { runJob() }
```

### FAQ

- Backoff نمایی یا ثابت؟ بسته به حساسیت منبع؛ نمایی برای خطاهای موقت.

