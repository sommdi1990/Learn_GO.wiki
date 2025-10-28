### ClickHouse در سرویس‌های Go

ClickHouse یک پایگاه‌دادهٔ ستونی بسیار سریع برای آنالیتیکس و رویدادهاست. در برخی پروژه‌ها (مثل `en-manager`/
`en-webhook`) به‌عنوان انبار لاگ/ایونت استفاده می‌شود.

#### مفاهیم کلیدی

- موتورهای جدول: `MergeTree` برای نوشتن/خواندن متعادل، `ReplicatedMergeTree` برای HA
- پارتیشن‌بندی و ایندکس اولیه (primary key) برای اسکن کارا
- TTL برای پاک‌سازی خودکار داده‌های قدیمی
- Batch Insert برای کارایی بالاتر

#### نکات طراحی اسکیمای ایونت

- کلیدهای جست‌وجوی پرتکرار را در primary key/ordering key بگنجانید (مثلاً `(event_date, user_id)`)
- ستون‌های با کاردینالیتی بالا را با دقت انتخاب کنید
- از نوع‌های کم‌حجم (مثل `UInt32`, `LowCardinality(String)`) بهره ببرید

#### اتصال از Go

- کلاینت‌های معروف: `github.com/ClickHouse/clickhouse-go/v2`
- از context با timeout استفاده کنید
- برای درج‌های پرتعداد از batch استفاده کنید

نمونهٔ اجرایی را ببینید: `samples/clickhouse-demo`

### از پایه تا پیشرفته

1) الگوی جدول رویداد

```sql
CREATE TABLE events (
  event_date Date DEFAULT today(),
  user_id    UInt64,
  event_name LowCardinality(String),
  props      String
) ENGINE = MergeTree
PARTITION BY toYYYYMM(event_date)
ORDER BY (event_date, user_id)
TTL event_date + INTERVAL 90 DAY
```

2) درج Batch در Go

```go
batch, _ := conn.PrepareBatch(ctx, "INSERT INTO events (user_id, event_name, props)")
for i:=0;i<1000;i++ { _ = batch.Append(uint64(i), "login", "{}") }
_ = batch.Send()
```

3) کوئری‌نویسی کارا

- فیلتر بر روی ستون‌های ORDER BY/Partition
- استفاده از توابع `toYYYYMM`, `date_trunc`

### پرسش‌های متداول (FAQ)

- چه زمانی `ReplicatedMergeTree` لازم است؟ وقتی HA و replication بین نودها می‌خواهید.
- چطور هزینهٔ ذخیره‌سازی را کاهش دهیم؟ TTL، نوع‌های LowCardinality و فشرده‌سازی پیش‌فرض.

