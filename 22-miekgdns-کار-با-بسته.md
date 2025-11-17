### کار با miekg/dns (github.com/miekg/dns)

کتابخانه‌ی `miekg/dns` ابزاری کامل، سریع و سطح بالا برای ساخت کلاینت و سرور DNS در Go است؛ با پشتیبانی از انواع رکوردها،
DNSSEC، EDNS0 و امکانات تست و zonefile.

**فهرست راهبری**

| مرحله | موضوع                                                      | خروجی                                 |
|-------|------------------------------------------------------------|---------------------------------------|
| 1     | [مفاهیم اصلی](#مفاهیم-اصلی-و-نکات-کاربردی)                 | توانمندی‌های کتابخانه و موارد استفاده |
| 2     | [نصب و راه‌اندازی](#نصب-و-راه‌اندازی-اولیه)                | افزودن وابستگی به پروژه               |
| 3     | [مثال Query](#مثال-۱-ارسال-یک-query-نوع-a-به-سرور)         | ارسال درخواست نوع A به Resolver       |
| 4     | [مثال سرور سفارشی](#مثال-۲-سرور-dns-ساده-با-پاسخ-a-سفارشی) | پیاده‌سازی Handler و سرور UDP         |
| 5     | [کاربردهای پیشرفته](#مراحل-و-کاربردهای-پیشرفته)            | رکوردها، EDNS0، DNSSEC، zonefile      |
| 6     | [نکات عملی و FAQ](#نکات-عملی-و-faq)                        | توصیه‌های عملی برای handler/Client    |
| 7     | [منابع تکمیلی](#منابع)                                     | لینک مستندات README و pkg.go.dev      |
| 8     | [FAQ نهایی](#پرسش‌های-متداول-faq)                          | زمان استفاده و مقایسه با dnsmessage   |

[مستندات رسمی در GitHub](https://github.com/miekg/dns)

---

#### مفاهیم اصلی و نکات کاربردی

- ارسال و دریافت پیام DNS روی UDP/TCP (IPv4/IPv6)
- ساخت و تحلیل رکوردهای A، AAAA، MX، TXT، SRV، CAA و...
- Handler محور برای نوشتن DNS سرور اختصاصی
- ابزار zonefile و پارس آن
- کاملاً تست و Battle-tested (در محصولاتی چون CoreDNS و Consul)

---

#### نصب و راه‌اندازی اولیه

```bash
go get github.com/miekg/dns
```

یا صرفاً:

```go
import "github.com/miekg/dns"
```

---

#### مثال ۱: ارسال یک Query نوع A به سرور

```go
package main
import (
	"fmt"
	"github.com/miekg/dns"
)
func main() {
	m := new(dns.Msg)
	m.SetQuestion("example.com.", dns.TypeA)
	c := new(dns.Client)
	in, _, err := c.Exchange(m, "8.8.8.8:53")
	if err != nil { panic(err) }
	for _, a := range in.Answer {
		fmt.Println(a.String())
	}
}
```

---

#### مثال ۲: سرور DNS ساده با پاسخ A سفارشی

```go
package main
import (
	"fmt"
	"github.com/miekg/dns"
)
func handleDNS(w dns.ResponseWriter, r *dns.Msg) {
	msg := dns.Msg{}
	msg.SetReply(r)
	for _, q := range r.Question {
		if q.Qtype == dns.TypeA {
			rr, _ := dns.NewRR(fmt.Sprintf("%s 3600 IN A 1.2.3.4", q.Name))
			msg.Answer = append(msg.Answer, rr)
		}
	}
	_ = w.WriteMsg(&msg)
}
func main() {
	dns.HandleFunc(".", handleDNS)
	srv := &dns.Server{Addr: ":5353", Net: "udp"}
	fmt.Println("listening on :5353")
	srv.ListenAndServe()
}
```

---

#### مراحل و کاربردهای پیشرفته

۱. **رکوردهای بیشتر:** فقط نوع را در Handler مطابق نیاز بسازید (CNAME, AAAA, SRV, PTR, ...)
۲. **EDNS0 و OPT:** خودکار یا قابل افزودن به پیام
۳. **DNSSEC:** ساخت و بررسی امضاها و رکوردهای مرتبط (DNSKEY, RRSIG, ...)
۴. **تنظیم ویژگی‌های کلاینت:**

```go
c := &dns.Client{Timeout: 3 * time.Second, Net: "tcp"}
```

۵. **Zonefile parser:**

```go
zch := dns.ParseZone(r, origin, "")
```

---

#### نکات عملی و FAQ

- برای چند پرسش در یک پیام از `.Question` به صورت دستی استفاده کنید.
- سرور را با Net: "tcp" روی درخواست‌های TCP هم مستقر کنید.
- Handler تقریباً مثل http.Handler است؛ یعنی به هر رکویست با توجه به سوال پاسخ بدهید.
- ابزارهای داخلی برای تست و ساخت پیام/رکورد وجود دارد.

---

#### منابع

- [مستندات README](https://github.com/miekg/dns)
- [API Reference](https://pkg.go.dev/github.com/miekg/dns)
- [مثال‌های سرور/کلاینت](https://github.com/miekg/dns#example-server)

---

### پرسش‌های متداول (FAQ)

- **چه زمانی از miekg/dns استفاده کنیم؟**
  وقتی سرور/کلاینت کاستوم با کنترل کامل لازم داریم یا انواع رکورد و پشتیبانی پیشرفته می‌خواهیم.
- **تفاوت با dnsmessage چیست؟**
  miekg/dns سطح بالاتر، با امکانات کامل‌تر و API کاربرپسند برای کار عملی است؛ dnsmessage فقط پیام خام را Pack/Unpack
  می‌کند.

---

##### [برگشت به فهرست مستندات](./Home.md)

---

**برگرفته از مستندات رسمی [miekg/dns](https://github.com/miekg/dns)**
