### DNS و CoreDNS (راه‌اندازی، Template، استقرار Docker/K8s)

این فصل اصول DNS و تنظیم CoreDNS برای پاسخ‌های پویا را توضیح می‌دهد.

**فهرست راهبری**

| مرحله | موضوع                                                  | خروجی                               |
|-------|--------------------------------------------------------|-------------------------------------|
| 1     | [مفاهیم کوتاه DNS](#مفاهیم-کوتاه-dns)                  | شناخت رکوردها و zone                |
| 2     | [CoreDNS چیست](#coredns-چیست)                          | آشنایی با پلاگین‌ها و قابلیت‌ها     |
| 3     | [Corefile پایه](#corefile-پایه)                        | نمونهٔ Resolver عمومی               |
| 4     | [پاسخ پویا با template](#پاسخ-پویا-با-پلاگین-template) | ساخت رکورد A سفارشی                 |
| 5     | [اجرای محلی با Docker](#اجرای-محلی-با-docker-compose)  | بالا آوردن CoreDNS روی پورت 1053    |
| 6     | [استقرار در Kubernetes](#استقرار-در-kubernetes)        | ویرایش ConfigMap CoreDNS            |
| 7     | [ابزارهای سطح پایین](#ابزارهای-سطح-پایین)              | پیوند به `dnsmessage` و `miekg/dns` |
| 8     | [FAQ](#پرسش‌های-متداول-faq)                            | علت انتخاب CoreDNS و الگوی template |

## مفاهیم کوتاه DNS

- رکوردها: A/AAAA, CNAME, MX, TXT, SRV, NS
- ناحیه (Zone): بخشی از فضای نام دامنه که توسط یک سرور مدیریت می‌شود.

## CoreDNS چیست؟

- سرور DNS افزونه‌پذیر؛ با پلاگین‌ها (file, forward, template, log, health, metrics, cache).

## Corefile پایه

```text
. {
  log
  errors
  health
  prometheus :9153
  cache 30
  forward . 8.8.8.8 1.1.1.1
}
```

## پاسخ پویا با پلاگین template

```text
example.com {
  log
  template IN A api.example.com {
    answer "api.example.com 30 IN A 10.0.0.10"
  }
}
```

یا بر اساس ENV/فایل تولید Corefile در استقرار.

## اجرای محلی با Docker Compose

```yaml
services:
  coredns:
    image: coredns/coredns:1.11.1
    command: ["-conf", "/Corefile"]
    volumes:
      - ./Corefile:/Corefile:ro
    ports: ["1053:53/udp", "1053:53/tcp"]
```

Resolver سیستم را برای استفاده از پورت 1053 تنظیم کنید (یا ابزار dig با `@127.0.0.1 -p 1053`).

## استقرار در Kubernetes

- معمولاً CoreDNS به‌صورت افزونهٔ خوشه نصب است؛ برای زون‌های سفارشی از ConfigMap CoreDNS استفاده کنید.

نمونهٔ ConfigMap:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: coredns
  namespace: kube-system
data:
  Corefile: |
    .:53 {
      log
      errors
      health
      ready
      kubernetes cluster.local in-addr.arpa ip6.arpa {
        pods insecure
        fallthrough in-addr.arpa ip6.arpa
        ttl 30
      }
      prometheus :9153
      forward . /etc/resolv.conf
      cache 30
      loop
      reload
    }
```

## ابزارهای سطح پایین

- برای کار سطح پایین با پیام DNS: [dnsmessage](./21-dnsmessage-کار-با-بسته.md)
- برای پیاده‌سازی کلاینت/سرور سفارشی: [miekg/dns](./22-miekgdns-کار-با-بسته.md)

## پرسش‌های متداول (FAQ)

- چرا CoreDNS؟ افزونه‌پذیری، عملکرد بالا، و پشتیبانی کامل از Kubernetes.
- تفاوت با BIND؟ CoreDNS مدرن‌تر، کانفیگ ساده‌تر، و مناسب میکروسرویس‌ها.
- چگونه template پویا کنیم؟ از ENV یا فایل خارجی برای تولید Corefile استفاده کنید.

