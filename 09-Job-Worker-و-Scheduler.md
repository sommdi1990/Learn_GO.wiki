### Job/Worker، Scheduler، Rate Limiter و الگوهای مقاوم‌سازی

این فصل اجرای ایمن پردازش‌های پس‌زمینه، زمان‌بندی دوره‌ای و محدودسازی نرخ را پوشش می‌دهد.

**فهرست راهبری**

| مرحله | موضوع                                          | خروجی                             |
|-------|------------------------------------------------|-----------------------------------|
| 1     | [معماری پایه](#معماری-پایه)                    | تعیین Producer/Consumer/Scheduler |
| 2     | [Worker ایمن](#worker-ایمن-با-context-و-retry) | کنترل Concurrency و Retry         |
| 3     | [تابع retry](#retry-با-backoff)                | Backoff نمایی با context          |
| 4     | [Scheduler دوره‌ای](#scheduler-دوره‌ای)        | اجرای job تکرارشونده              |
| 5     | [Rate Limiting](#rate-limiting)                | Token Bucket محلی/توزیع‌شده       |
| 6     | [Idempotency](#idempotency-و-exactly-once)     | جلوگیری از پردازش تکراری          |
| 7     | [مانیتورینگ](#مانیتورینگ-و-هشدار)              | Lag و خطاهای متوالی               |
| 8     | [FAQ](#پرسش‌های-متداول-faq)                    | انتخاب Backoff مناسب              |

## معماری پایه

- Producer کارها را در صف (Kafka/Redpanda/Redis) می‌گذارد.
- Consumer آن‌ها را با کنترل همزمانی و با ایمنی در برابر خطا مصرف می‌کند.
- Scheduler کارهای دوره‌ای را با تکرار/Backoff اجرا می‌کند.

## Worker ایمن با Context و Retry

```go
type Worker struct {
  Concurrency int
  Consume     func(ctx context.Context, msg Message) error
}

func (w *Worker) Run(ctx context.Context, sub Subscriber) error {
  sem := make(chan struct{}, w.Concurrency)
  for {
    select { case <-ctx.Done(): return ctx.Err(); default: }
    msg, err := sub.Fetch(ctx)
    if err != nil { if errors.Is(err, context.Canceled) { return err }; time.Sleep(time.Second); continue }
    sem <- struct{}{}
    go func(m Message){
      defer func(){ <-sem }()
      _ = retry(ctx, 3, time.Second, func() error { return w.Consume(ctx, m) })
    }(msg)
  }
}
```

Retry با Backoff:

```go
func retry(ctx context.Context, n int, base time.Duration, f func() error) error {
  var err error
  for i := 0; i < n; i++ {
    if err = f(); err == nil { return nil }
    select { case <-ctx.Done(): return ctx.Err(); case <-time.After(base * time.Duration(1<<i)): }
  }
  return err
}
```

## Scheduler دوره‌ای

```go
func Every(ctx context.Context, d time.Duration, f func(context.Context) error) error {
  t := time.NewTicker(d); defer t.Stop()
  for {
    select {
    case <-ctx.Done():
      return ctx.Err()
    case <-t.C:
      if err := f(ctx); err != nil { log.Println("job error:", err) }
    }
  }
}
```

## Rate Limiting

- Token Bucket/Leaky Bucket برای API های خارجی؛ در توزیع‌شده از Redis استفاده کنید.

نمونهٔ ساده با time/rate:

```go
lim := rate.NewLimiter(10, 20) // 10 req/sec, burst 20
if !lim.Allow() { return apperror.Wrap(apperror.CodeInvalid, "rate limited", nil) }
```

## Idempotency و Exactly-Once

- برای جلوگیری از پردازش تکراری پیام، از کلید idempotency و جدول/کش Deduplication استفاده کنید.

## مانیتورینگ و هشدار

- متریک‌های consume latency، error rate، lag؛ آلارم روی خطاهای متوالی.

## پرسش‌های متداول (FAQ)

- Backoff نمایی یا ثابت؟ برای خطاهای موقت نمایی؛ برای محدودیت‌های قراردادی ثابت/پله‌ای.

