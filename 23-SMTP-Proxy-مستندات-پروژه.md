# مستندات پروژه SMTP-Proxy (Boostano)

## معرفی پروژه

پروژه `smtp-proxy` یک سیستم پیشرفته مدیریت و ارسال ایمیل است که به عنوان یک **SMTP Proxy Server** عمل می‌کند. این پروژه
با زبان Go نوشته شده و قابلیت‌های متنوعی برای مدیریت ایمیل‌ها، ردیابی تعاملات، اجرای workflow های خودکار، و یکپارچه‌سازی
با سرویس‌های مختلف ایمیل ارائه می‌دهد.

## معماری کلی

این پروژه بر اساس معماری **Microservices** و **Event-Driven** طراحی شده است و از چندین سرویس مستقل تشکیل شده که هر کدام
مسئولیت خاصی دارند:

```
┌─────────────┐
│ SMTP Proxy  │  ← دریافت ایمیل‌ها از کلاینت‌های SMTP
└─────┬───────┘
      │
      ▼
┌─────────────┐
│   Router    │  ← مسیریابی و تصمیم‌گیری برای ارسال
└─────┬───────┘
      │
      ▼
┌─────────────┐
│   Sender    │  ← ارسال ایمیل از طریق Email Providers
└─────────────┘

┌─────────────┐
│  Workflow   │  ← اجرای workflow های خودکار
└─────────────┘

┌─────────────┐
│ HTTP Caller │  ← اجرای درخواست‌های HTTP
└─────────────┘

┌─────────────┐
│  Scheduler  │  ← زمان‌بندی کارها
└─────────────┘
```

## کامپوننت‌های اصلی

### 1. SMTP Proxy (`smtp-proxy`)

**مسئولیت:** دریافت ایمیل‌ها از طریق پروتکل SMTP

**عملکرد:**

- گوش دادن به پورت‌های مختلف SMTP (25, 2525, 465 و ...)
- پشتیبانی از TLS/SSL برای اتصالات امن
- احراز هویت کاربران از طریق API Key
- ذخیره‌سازی لاگ‌های SMTP در پایگاه داده
- بافر کردن ایمیل‌ها برای پردازش بهتر
- ردیابی باز و کلیک در ایمیل‌ها

**فایل‌های کلیدی:**

- `cmd/smtpproxy.go`: نقطه ورود سرویس
- `internal/smtpproxy/proxy.go`: منطق اصلی پروکسی
- `internal/smtpproxy/backend.go`: مدیریت بک‌اند SMTP
- `internal/smtpproxy/authenticator.go`: احراز هویت
- `internal/smtpproxy/buffer.go`: بافر کردن ایمیل‌ها
- `internal/smtpproxy/session.go`: مدیریت session های SMTP

**پورت‌های پشتیبانی شده:**

- پورت 25: SMTP استاندارد (غیررمز)
- پورت 2525: SMTP با TLS
- پورت 465: SMTPS (رمزگذاری شده)

### 2. Mail Man Router (`router`)

**مسئولیت:** مسیریابی و تصمیم‌گیری برای ارسال ایمیل‌ها

**عملکرد:**

- مصرف پیام‌های CDC از Kafka (تغییرات در `smtp_logs`)
- تصمیم‌گیری برای ارسال یا نادیده گرفتن ایمیل
- بررسی نرخ ارسال (Rate Limiting)
- انتخاب Email Provider مناسب
- ارسال به صف ارسال (`mail-man-send-queue`)

**فایل‌های کلیدی:**

- `cmd/router.go`: نقطه ورود سرویس
- `internal/mailman/router.go`: منطق مسیریابی
- `internal/mailman/routerconsumer.go`: مصرف‌کننده Kafka

**نکات مهم:**

- از CDC (Change Data Capture) برای دریافت تغییرات استفاده می‌کند
- با Rate Limiter همکاری می‌کند تا نرخ ارسال کنترل شود
- طول صف (`queue length`) را بررسی می‌کند تا از overload جلوگیری کند

### 3. Mail Man Sender (`sender`)

**مسئولیت:** ارسال واقعی ایمیل‌ها از طریق Email Providers

**عملکرد:**

- مصرف پیام‌ها از صف `mail-man-send-queue`
- ارسال از طریق Email Provider های مختلف:
    - **Postal**: سیستم مدیریت ایمیل خودمیزبان
    - **Resend**: سرویس ارسال ایمیل مدرن
    - **EmailEngine**: سرویس دیگر
- به‌روزرسانی وضعیت ارسال در پایگاه داده
- مدیریت خطاها و retry

**فایل‌های کلیدی:**

- `cmd/sender.go`: نقطه ورود سرویس
- `internal/mailman/sender.go`: منطق ارسال
- `internal/mailman/senderconsumer.go`: مصرف‌کننده Kafka
- `pkg/emailprovider/`: اینترفیس و پیاده‌سازی‌های مختلف

**Email Providers:**

```go
// هر provider باید اینترفیس Client را پیاده‌سازی کند
type Client interface {
    Send(ctx context.Context, emails ...Email) error
}
```

### 4. Workflow Engine (`workflow-executor`)

**مسئولیت:** اجرای workflow های خودکار بر اساس رویدادها

**عملکرد:**

- مصرف workflow execution requests از Kafka
- اجرای مراحل workflow به ترتیب
- پشتیبانی از انواع مختلف Step:
    - **Email Step**: ارسال ایمیل
    - **Delay Step**: تاخیر در اجرا
    - **Condition Step**: شرط و branching
    - **HTTP Step**: فراخوانی HTTP API
    - **Interaction Step**: ثبت تعامل
    - **Update Contact Step**: به‌روزرسانی اطلاعات تماس
    - **Add Tag Step**: افزودن برچسب
    - **Tags Change Step**: تغییر برچسب‌ها
    - **Contacts Change Step**: تغییر مخاطبین
    - **Sink Step**: پایانه workflow

**فایل‌های کلیدی:**

- `cmd/workflowexecutor.go`: نقطه ورود سرویس
- `internal/workflow/engine.go`: موتور اجرای workflow
- `internal/workflow/steps/`: مراحل مختلف workflow
- `internal/workflow/repo.go`: دسترسی به داده‌ها

**مثال workflow:**

```
1. Contact joins workflow
2. Delay: Wait 1 day
3. Condition: Check if contact opened previous email
4. If yes: Send thank you email
5. If no: Send reminder email
```

### 5. Workflow CDC Consumer (`workflow-cdc-consumer`)

**مسئولیت:** پردازش تغییرات در داده‌های مرتبط با workflow

**عملکرد:**

- مصرف رویدادهای CDC از Kafka برای:
    - تغییرات در `contacts`
    - تغییرات در `contact_tags`
    - تغییرات در `interactions`
- فعال‌سازی workflow های مرتبط
- بافر کردن رویدادها برای پردازش batch

**فایل‌های کلیدی:**

- `cmd/workflowcdcconsumer.go`: نقطه ورود سرویس
- `internal/workflow/cdcconsumer.go`: منطق پردازش CDC

### 6. HTTP Caller (`httpcaller`)

**مسئولیت:** اجرای درخواست‌های HTTP به صورت async

**عملکرد:**

- مصرف HTTP call requests از Kafka
- اجرای درخواست‌های HTTP با retry
- پشتیبانی از template های مختلف:
    - Plain: درخواست ساده
    - با متغیرها و جایگزینی
- ذخیره‌سازی لاگ درخواست‌ها

**فایل‌های کلیدی:**

- `cmd/httpcaller.go`: نقطه ورود سرویس
- `internal/httpcaller/caller.go`: اجرای درخواست‌ها
- `internal/httpcaller/consumer.go`: مصرف‌کننده Kafka
- `internal/httpcaller/templates/`: template های مختلف

### 7. Rate Limiter (`ratelimiter`)

**مسئولیت:** کنترل نرخ ارسال ایمیل

**عملکرد:**

- مدیریت نرخ ارسال بر اساس محدودیت‌های مختلف
- همکاری با Router برای کنترل جریان
- ذخیره‌سازی اطلاعات در Redis
- استفاده از Kafka partitioning برای توزیع بار

**فایل‌های کلیدی:**

- `cmd/ratelimiter.go`: نقطه ورود سرویس
- استفاده از پکیج `github.com/boostano-org/event-processing/pkg/ratelimiter`

### 8. Scheduler (`scheduler`)

**مسئولیت:** زمان‌بندی کارها و اجرای آن‌ها در زمان مناسب

**عملکرد:**

- مدیریت schedule های مختلف
- اجرای کارها در زمان تعیین شده
- همکاری با سایر سرویس‌ها

**فایل‌های کلیدی:**

- `cmd/scheduler.go`: نقطه ورود سرویس
- استفاده از پکیج `github.com/boostano-org/event-processing/pkg/scheduler`

### 9. Tracker

**مسئولیت:** ردیابی باز و کلیک ایمیل‌ها

**عملکرد:**

- ایجاد لینک‌های tracking منحصر به فرد
- ثبت باز شدن ایمیل (open tracking)
- ثبت کلیک روی لینک‌ها (click tracking)
- ذخیره‌سازی در ClickHouse برای analytics
- بافر کردن رویدادها برای عملکرد بهتر

**فایل‌های کلیدی:**

- `internal/tracker/tracker.go`: منطق ردیابی
- `internal/api/controllers/tracker/`: API endpoints برای tracking

**API Endpoint:**

```
GET /public/t/{tracking_link_id}
```

## ساختار پایگاه داده

### CockroachDB (PostgreSQL)

پایگاه داده اصلی برای ذخیره‌سازی:

**جداول مهم:**

1. **users**: اطلاعات کاربران
2. **smtp_logs**: لاگ تمام ایمیل‌های دریافت شده
    - شامل: from, to, subject, body, status, campaign_id, workflow_id
3. **contacts**: اطلاعات مخاطبین
4. **contact_tag**: برچسب‌های مخاطبین
5. **campaigns**: کمپین‌های ایمیل
6. **workflows**: workflow های خودکار
7. **http_calls**: لاگ فراخوانی‌های HTTP
8. **interaction_logs**: لاگ تعاملات (باز، کلیک و ...)

**Migration Files:**

- `migrations/crdb/`: فایل‌های migration برای CockroachDB
- استفاده از `goose` برای مدیریت migration ها

### ClickHouse

پایگاه داده تحلیلی برای داده‌های حجیم:

**جداول:**

- **interaction_logs**: لاگ‌های تعاملات برای analytics سریع

**Migration Files:**

- `migrations/clickhouse/`: فایل‌های migration برای ClickHouse

## پیام‌رسانی و Event Streaming

### Kafka/Redpanda

استفاده از Kafka برای event streaming و صف‌های async:

**Topic های اصلی:**

1. **cdc-smtp-logs**: تغییرات در جدول smtp_logs
2. **mail-man-send-queue**: صف ارسال ایمیل
3. **workflows**: درخواست‌های اجرای workflow
4. **cdc-contacts**: تغییرات در contacts
5. **cdc-contact-tags**: تغییرات در contact_tag
6. **cdc-interactions**: تغییرات در interactions
7. **cdc-http-calls**: درخواست‌های HTTP برای اجرا
8. **schedules-cdc**: تغییرات در schedules

**Consumer Groups:**

- `mail-man-router`: برای Router
- `mail-man-sender`: برای Sender
- `workflow-executor`: برای Workflow Executor
- `workflow-cdc`: برای Workflow CDC Consumer
- `http-caller`: برای HTTP Caller

## کش و حافظه موقت

### Redis

استفاده از Redis برای:

- Rate Limiting
- کش اطلاعات (cache)
- صف‌های موقت
- Session management
- ذخیره‌سازی موقت داده‌ها

**پیکربندی:**

- پشتیبانی از Redis standalone و Sentinel
- Connection pooling و مدیریت اتصالات

## TLS/SSL Management

**عملکرد:**

- مدیریت خودکار گواهینامه‌های SSL/TLS
- استفاده از Let's Encrypt برای گواهینامه رایگان
- پشتیبانی از چندین DNS Provider (Cloudflare, etc.)
- تمدید خودکار گواهینامه‌ها

**فایل‌های کلیدی:**

- `internal/tls/provider.go`: مدیریت TLS
- استفاده از پکیج `github.com/foomo/simplecert`

## API Endpoints

### REST API

سرور HTTP برای ارائه API و endpoints عمومی:

**گروه‌های API:**

1. **`/api/v1`**: API های احراز هویت شده
    - ارسال ایمیل از طریق API

2. **`/public`**: API های عمومی
    - **`/public/t/{tracking_link_id}`**: ردیابی باز و کلیک
    - Rate limiting فعال

3. **`/health`**: Health check endpoints

**فایل‌های کلیدی:**

- `internal/api/controllers/server.go`: ساختار API
- `internal/api/controllers/email/`: کنترلر ایمیل
- `internal/api/controllers/tracker/`: کنترلر ردیابی
- `internal/api/controllers/health/`: Health check

**Rate Limiting:**

- محدودیت 1000 درخواست در ثانیه برای endpoints عمومی
- استفاده از Redis برای ذخیره‌سازی

## ساختار پروژه

```
smtp-proxy/
├── cmd/                    # فایل‌های نقطه ورود سرویس‌ها
│   ├── main.go            # نقطه ورود اصلی و CLI
│   ├── smtpproxy.go       # سرویس SMTP Proxy
│   ├── router.go          # سرویس Router
│   ├── sender.go          # سرویس Sender
│   ├── workflowexecutor.go
│   ├── workflowcdcconsumer.go
│   ├── httpcaller.go
│   ├── ratelimiter.go
│   └── scheduler.go
│
├── internal/              # کدهای داخلی پروژه
│   ├── api/              # REST API و controllers
│   ├── config/           # مدیریت کانفیگ
│   ├── db/               # دسترسی به پایگاه داده
│   ├── httpcaller/       # سرویس HTTP Caller
│   ├── mailman/          # Router و Sender
│   ├── metrics/          # Prometheus metrics
│   ├── smtpproxy/        # منطق SMTP Proxy
│   ├── tls/              # مدیریت TLS/SSL
│   ├── tracker/          # سیستم ردیابی
│   └── workflow/          # موتور Workflow
│
├── pkg/                   # پکیج‌های قابل استفاده مجدد
│   └── emailprovider/    # اینترفیس و پیاده‌سازی Email Providers
│
├── migrations/           # Migration های پایگاه داده
│   ├── crdb/            # Migration های CockroachDB
│   └── clickhouse/      # Migration های ClickHouse
│
├── production/           # کانفیگ‌های production
├── scripts/              # اسکریپت‌های کمکی
├── ch/                   # کانفیگ ClickHouse (احتمالا)
├── docker-compose.yaml   # Docker Compose برای توسعه
└── Makefile             # دستورات Make
```

## کانفیگ‌گذاری

### فایل کانفیگ (YAML)

پروژه از فایل YAML برای کانفیگ استفاده می‌کند. همچنین از متغیرهای محیطی نیز پشتیبانی می‌کند.

**بخش‌های مهم کانفیگ:**

1. **Database**: تنظیمات CockroachDB/PostgreSQL
2. **ClickHouse**: تنظیمات ClickHouse
3. **Redis**: تنظیمات Redis
4. **Kafka**: تنظیمات Kafka/Redpanda
5. **SMTP**: تنظیمات SMTP Proxy (پورت‌ها، TLS، ...)
6. **API**: تنظیمات سرور HTTP
7. **MailMan**: تنظیمات Router و Sender
8. **Workflow**: تنظیمات Workflow Engine
9. **Tracker**: تنظیمات سیستم ردیابی
10. **RateLimiter**: تنظیمات کنترل نرخ

**مثال:**

```yaml
database:
  driver: postgres
  host: localhost
  port: 45432
  username: boostano
  password: "123456"
  name: boostano

smtp:
  domainNames:
    - example.com
  ports: "25:false:false,2525:true:false,465:true:false"
  maxRecipients: 100
  maxMessageBytes: 1048576
```

## نحوه اجرا

### پیش‌نیازها

1. **Go 1.24.1** یا بالاتر
2. **Docker** و **Docker Compose**
3. **CockroachDB** یا PostgreSQL
4. **ClickHouse**
5. **Redis**
6. **Kafka** یا Redpanda

### نصب وابستگی‌ها

```bash
make dependency
```

این دستور نصب می‌کند:

- `golangci-lint`: برای linting
- `goose`: برای migration
- `mockgen`: برای تولید mock ها

### راه‌اندازی محیط توسعه

```bash
# راه‌اندازی Docker Compose (Kafka, Redis, ...)
make start-docker-compose

# اجرای Migration ها
go run cmd/* -c config.yml migrate
```

### اجرای سرویس‌ها

```bash
# SMTP Proxy
go run cmd/* -c config.yml smtp-proxy

# Router
go run cmd/* -c config.yml router

# Sender
go run cmd/* -c config.yml sender

# Workflow Executor
go run cmd/* -c config.yml workflow-executor

# Workflow CDC Consumer
go run cmd/* -c config.yml workflow-cdc-consumer

# HTTP Caller
go run cmd/* -c config.yml httpcaller

# Scheduler
go run cmd/* -c config.yml scheduler

# Rate Limiter
go run cmd/* -c config.yml ratelimiter
```

### Build

```bash
go build -o bin/app cmd/*.go
```

## Migration ها

### اجرای Migration های CockroachDB

```bash
goose -dir migrations/crdb postgres "postgres://boostano:@localhost:26258/boostano?sslmode=disable" up
```

### اجرای Migration های ClickHouse

```bash
goose -dir migrations/clickhouse clickhouse 'clickhouse://localhost:49000' up
```

### ایجاد Migration جدید

```bash
make create-migration-crdb name=my_migration_name
```

## تست‌ها

```bash
make test
```

## Linting

```bash
make lint
```

برای نصب git hooks:

```bash
make install-hooks
```

## مثال‌های استفاده

### ارسال ایمیل از طریق SMTP

کلاینت SMTP به پورت 25، 2525 یا 465 متصل می‌شود و ایمیل را ارسال می‌کند. پروکسی ایمیل را دریافت می‌کند، در پایگاه داده
ثبت می‌کند، و به صف ارسال می‌فرستد.

### ردیابی باز و کلیک

1. Router هنگام ارسال، لینک‌های tracking ایجاد می‌کند
2. باز شدن ایمیل از طریق pixel 1x1 ردیابی می‌شود
3. کلیک روی لینک‌ها به `/public/t/{tracking_link_id}` هدایت می‌شود
4. اطلاعات در ClickHouse ذخیره می‌شود

### اجرای Workflow

1. یک contact وارد workflow می‌شود
2. Workflow Engine مراحل را یکی یکی اجرا می‌کند
3. هر مرحله می‌تواند ایمیل بفرستد، تاخیر ایجاد کند، شرط بررسی کند، یا API فراخوانی کند

## وابستگی‌های کلیدی

- **gin-gonic/gin**: فریمورک HTTP
- **emersion/go-smtp**: پیاده‌سازی SMTP server
- **IBM/sarama**: Kafka client
- **ClickHouse/go**: ClickHouse driver
- **doug-martin/goqu**: Query builder
- **prometheus/client_golang**: Metrics
- **spf13/cobra**: CLI framework
- **uber-go/zap**: Logging

## نکات مهم

1. **Graceful Shutdown**: تمام سرویس‌ها graceful shutdown دارند
2. **Context Management**: استفاده صحیح از context برای cancellation
3. **Error Handling**: استفاده از error wrapping برای trace کردن خطاها
4. **Metrics**: استفاده از Prometheus برای monitoring
5. **Rate Limiting**: کنترل نرخ ارسال برای جلوگیری از spam
6. **Idempotency**: پشتیبانی از کلید idempotency برای جلوگیری از ارسال تکراری
7. **CDC**: استفاده از Change Data Capture برای real-time processing

## جمع‌بندی

این پروژه یک سیستم کامل و پیشرفته برای مدیریت ارسال ایمیل است که شامل:

- دریافت ایمیل از طریق SMTP
- مسیریابی هوشمند
- ارسال از طریق چندین Email Provider
- ردیابی باز و کلیک
- اجرای workflow های خودکار
- پردازش async با Kafka
- Analytics با ClickHouse

همه‌چیز برای ساخت یک سیستم Email Marketing و Transactional Email قدرتمند!

