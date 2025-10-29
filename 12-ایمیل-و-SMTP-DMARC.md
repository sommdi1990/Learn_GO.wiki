### ایمیل، SMTP، تحویل‌پذیری و DMARC (از صفر تا پیشرفته)

این فصل راه‌اندازی ارسال/دریافت ایمیل، رکوردهای DNS (SPF/DKIM/DMARC) و نکات تحویل‌پذیری را پوشش می‌دهد.

## مفاهیم پایه

- SMTP: پروتکل ارسال ایمیل (پورت‌های 25/587/465).
- POP/IMAP: دریافت ایمیل (خارج از بحث این فصل).
- SPF: تعیین سرورهای مجاز برای ارسال از طرف دامنه.
- DKIM: امضای رمزنگاری‌شدهٔ بدنه/هدر ایمیل با کلید خصوصی دامنه.
- DMARC: سیاست برخورد گیرنده با ایمیل‌های شکست‌خورده در SPF/DKIM.

## ارسال ایمیل از Go

ابزار توسعه: MailHog/SMTP4Dev برای تست محلی.

```go
cfg := smtp.PlainAuth("", "user", "pass", "smtp.example.com")
msg := []byte("From: no-reply@example.com\r\nTo: u@example.com\r\nSubject: Hi\r\n\r\nHello!\r\n")
err := smtp.SendMail("smtp.example.com:587", cfg, "no-reply@example.com", []string{"u@example.com"}, msg)
```

نکات: TLS/STARTTLS فعال، عدم نگهداری رمز در ریپو، Retry معقول.

## دریافت ایمیل با `go-smtp`

```go
// github.com/emersion/go-smtp
// Session: پیاده‌سازی Mail/RCPT/Data برای ذخیرهٔ ایمیل خام و متادیتا
```

ذخیره‌سازی: فایل خام + JSON ساختاریافته؛ درج در DB برای جست‌وجو.

## رکوردهای DNS لازم

- MX: مقصد دریافت ایمیل دامنه.
- SPF (TXT): نمونه: `v=spf1 include:_spf.example.net -all`
- DKIM (TXT): انتشار کلید عمومی زیر `selector._domainkey.example.com`.
- DMARC (TXT): `v=DMARC1; p=quarantine; rua=mailto:dmarc@example.com; pct=100`

گام‌ها:

1) تولید جفت‌کلید DKIM و راه‌اندازی امضا در سرور خروجی
2) تنظیم SPF برای IP/دامنه‌های مجاز ارسال
3) تعریف سیاست DMARC و آدرس گزارش‌گیری (rua)

## امنیت و ضداسپم

- محدودسازی نرخ/اندازه، بررسی دامنه‌های مجاز، Greylisting، و فهرست‌های سیاه/سفید.
- TLS اجباری برای دریافت/ارسال؛ جلوگیری از Relay باز.

## مانیتورینگ و لاگ

- لاگ ساخت‌یافتهٔ SMTP، نرخ موفق/شکست، پاسخ‌های سرور گیرنده (کدهای 2xx/4xx/5xx).

## تست و تحویل‌پذیری

- Mail-Tester/Google Postmaster برای امتیاز ارسال؛ بررسی اسپم‌باکس.
- Warm-up آدرس‌های IP، Reputation مدیریت‌شده.

## نمونهٔ پروژهٔ آموزشی

- `dmarcz`: سرور SMTP سبک برای ثبت ایمیل و تحلیل DMARC.

## پرسش‌های متداول (FAQ)

- چرا DMARC مهم است؟ جلوگیری از جعل هویت دامنه و بهبود تحویل‌پذیری.
- تفاوت 587/465؟ 587 برای Submission با STARTTLS؛ 465 SMTPS قدیمی.

