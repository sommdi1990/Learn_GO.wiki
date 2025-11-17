### JSON

**مرور سریع**  
بستهٔ `encoding/json` ابزار استاندارد Go برای Marshal/Unmarshal است. این متن نسخهٔ
مشروح [Go by Example - JSON](https://gobyexample.com/json) بوده و سناریوهای کاربردی بیشتری را پوشش می‌دهد.

**آنچه در `jsondemo.go` انجام می‌شود**

- Marshalling انواع پایه، struct و map با `json.Marshal`.
- استفاده از برچسب struct (`json:"page"`) برای کنترل نام فیلد.
- Unmarshal به map یا struct با `json.Unmarshal`.
- استریم JSON در `io.Writer` از طریق `json.NewEncoder(os.Stdout).Encode(data)`.

**نکات پیشرفته**

- برای کنترل دقیق تاریخ/زمان، نوع سفارشی بنویسید که متدهای `MarshalJSON` و `UnmarshalJSON` را پیاده کند.
- فیلدهای اختیاری را با اشاره‌گر (`*string`) یا نوع `sql.NullString` در struct‌ها نگه دارید تا وضعیت nil مشخص باشد.
- امنیت: ورودی نامعتبر ممکن است خطای `unexpected end of JSON input` بدهد؛ همیشه خطاها را بررسی و هندل کنید.
- عملکرد: برای JSON بسیار بزرگ، از Decoder و متد `Token` برای پردازش استریمی استفاده کنید.

**اجرای نمونه**

```bash
cd /home/soroush/go/Learn_GO/samples/gobyexample
go run jsondemo.go
```

**تمرین تکمیلی**

- struct تو در تو بسازید که آرایه‌ها و نقشه‌ها را شامل شود و JSON آن را تست کنید.
- نسخه‌ای از struct را با field tag `omitempty` بسازید تا فیلدهای صفر در خروجی حذف شوند.

