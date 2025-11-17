### ClickHouse برای آنالیتیکس و رویدادها (طراحی، Insert انبوه، کوئری کارا)

این فصل ClickHouse را از مفاهیم تا پیاده‌سازی در Go پوشش می‌دهد.

**فهرست راهبری**

| مرحله | موضوع                                           | خروجی                                |
|-------|-------------------------------------------------|--------------------------------------|
| 1     | [چرا ClickHouse؟](#چرا-clickhouse)              | شناخت مزیت دیتابیس ستونی             |
| 2     | [مفاهیم کلیدی](#مفاهیم-کلیدی)                   | Engine، Partition، ORDER BY، TTL     |
| 3     | [طراحی اسکیمای ایونت](#طراحی-اسکیمای-ایونت)     | جدول نمونه و بهترین‌روش‌ها           |
| 4     | [اتصال Go و درج Batch](#اتصال-go-و-درج-batch)   | استفاده از `clickhouse-go`           |
| 5     | [کوئری‌نویسی کارا](#کوئری‌نویسی-کارا)           | فیلتر بر پایه partition و date funcs |
| 6     | [مانیتورینگ و نگه‌داری](#مانیتورینگ-و-نگه‌داری) | متریک‌ها و مدیریت merge              |
| 7     | [امنیت](#امنیت)                                 | کاربران، TLS، شبکه                   |
| 8     | [نمونه](#نمونه)                                 | ارجاع به `samples/clickhouse-demo`   |
| 9     | [FAQ](#پرسش‌های-متداول-faq)                     | زمان استفاده از Replicated/MergeTree |

## چرا ClickHouse؟

- دیتابیس ستونی با فشرده‌سازی بالا و کوئری‌های تحلیلی بسیار سریع روی داده‌های زیاد.

## مفاهیم کلیدی

- Engine: `MergeTree` (تکی)، `ReplicatedMergeTree` (HA)
- Partition: جداکردن داده بر اساس زمان/کلید برای مدیریت و کوئری سریع‌تر
- ORDER BY: ترتیب فیزیکی برای اسکن کاراتر
- TTL: پاک‌سازی خودکار دادهٔ قدیمی

## طراحی اسکیمای ایونت

- پارتیشن بر اساس ماه/روز (`toYYYYMM(event_time)`)؛ ORDER BY شامل زمان و کلید جست‌وجو (`(event_time, user_id)`).
- نوع‌های کم‌حجم: `LowCardinality(String)` برای رشته‌های تکراری.

نمونه جدول:

```sql
CREATE TABLE events (
  event_time  DateTime DEFAULT now(),
  user_id     UInt64,
  event_name  LowCardinality(String),
  props       JSON
) ENGINE = MergeTree
PARTITION BY toYYYYMM(event_time)
ORDER BY (event_time, user_id)
TTL event_time + INTERVAL 90 DAY
```

## اتصال Go و درج Batch

```go
conn, _ := clickhouse.Open(&clickhouse.Options{ Addr: []string{"127.0.0.1:9000"} })
batch, _ := conn.PrepareBatch(ctx, "INSERT INTO events (event_time, user_id, event_name, props)")
for i := 0; i < 1000; i++ { _ = batch.Append(time.Now(), uint64(i), "login", `{"k":"v"}`) }
_ = batch.Send()
```

## کوئری‌نویسی کارا

- فیلتر روی Partition/ORDER BY؛ از توابع تاریخ مثل `date_trunc` استفاده کنید.

## مانیتورینگ و نگه‌داری

- متریک‌های Disk/CPU/Query time، تنظیم TTL، تنظیمات Merge/Background.

## امنیت

- کاربران/نقش‌ها، TLS، محدودیت شبکه، و جداسازی منابع.

## نمونه

- `samples/clickhouse-demo`

## پرسش‌های متداول (FAQ)

- ReplicatedMergeTree کی لازم است؟ برای HA و مقیاس افقی.
- کاهش هزینه؟ TTL، LowCardinality، فشرده‌سازی پیش‌فرض و نگه‌داری فقط دادهٔ لازم.

