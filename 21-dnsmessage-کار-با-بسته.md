### کار با dnsmessage (golang.org/x/net/dns/dnsmessage)

این بسته برای «Pack/Unpack» پیام‌های DNS مطابق RFC 1035 و پشتیبانی از EDNS(0) (RFC 6891) طراحی شده و حداقل تخصیص حافظه
را هدف می‌گیرد. مرجع: [dnsmessage در pkg.go.dev](https://pkg.go.dev/golang.org/x/net/dns/dnsmessage).

**فهرست راهبری**

| مرحله | موضوع                                     | خروجی                                     |
|-------|-------------------------------------------|-------------------------------------------|
| 1     | [تئوری ضروری DNS](#تئوری-ضروری-dns)       | درک ساختار پیام، نوع رکورد و EDNS         |
| 2     | [ساخت Query](#ساخت-query-با-builder)      | استفاده از `Builder` و ایجاد بخش Question |
| 3     | [پارس پاسخ](#پارس-پاسخ-دریافتی)           | به‌کارگیری `Parser` برای Answerها         |
| 4     | [ساخت پاسخ سفارشی](#ساخت-پاسخ-dns-سفارشی) | تولید پیام کامل برای سرور اختصاصی         |
| 5     | [نکات عملی](#نکات-عملی)                   | کار با `Name`، رکوردها و UDP              |
| 6     | [FAQ](#پرسش‌های-متداول-faq)               | زمان استفاده و تفاوت با کتابخانه‌های دیگر |

#### تئوری ضروری DNS

- پیام DNS شامل Header، Questions، Answers، Authorities و Additionals است.
- یک Query معمولی نوع رکورد (Type مانند `A`, `AAAA`, `MX`) و کلاس (`IN`) را مشخص می‌کند.
- EDNS(0) با رکورد `OPT` در بخش Additionals قابلیت‌های افزوده (مثل اندازهٔ UDP بزرگ‌تر) را فعال می‌کند.

#### ساخت Query با Builder

مراحل کلیدی:

1) ایجاد `Header` با `RecursionDesired=true`
2) فراخوانی `NewBuilder`
3) `StartQuestions` و سپس `Question`
4) (اختیاری) `StartAdditionals` و `OPTResource` برای EDNS(0)
5) `Finish()` برای دریافت بایت‌های پیام

نمونهٔ اجرایی: `samples/dnsmessage/query_pack.go`

#### پارس پاسخ دریافتی

با `Parser.Start()` هدر را می‌خوانیم، سپس با `AllAnswers()`/`Answer()` رکوردها را پیمایش می‌کنیم.

نمونهٔ اجرایی: `samples/dnsmessage/response_parse.go`

#### ساخت پاسخ DNS سفارشی

با `Builder` بخش Answers/Authorities/Additionals را پر کنید و `Finish()` را صدا بزنید.

نمونهٔ اجرایی: `samples/dnsmessage/build_response.go`

نکات عملی:

- از `Name` با `dnsmessage.NewName("example.com.")` استفاده کنید (نقطهٔ پایانی مهم است).
- برای رکورد A/AAAA از `AResource{A: [4]byte{...}}` و `AAAAResource{AAAA: [16]byte{...}}` استفاده کنید.
- برای کار با UDP واقعی، سوکت UDP باز کرده و پیام Packed را به Resolver ارسال کنید؛ پاسخ دریافتی را با `Parser` بخوانید.

منبع: [مستندات رسمی dnsmessage](https://pkg.go.dev/golang.org/x/net/dns/dnsmessage)

### پرسش‌های متداول (FAQ)
- چه زمانی از dnsmessage استفاده کنیم؟ وقتی کنترل سطح پایین بر پیام DNS نیاز است (Pack/Unpack دستی، سرور/کلاینت سفارشی).
- تفاوت با کتابخانه‌های سطح بالاتر چیست؟ dnsmessage فقط پیام را می‌سازد/می‌خواند؛ روتینگ/شبکه بر عهدهٔ شماست.

