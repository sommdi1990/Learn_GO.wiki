### golangci-lint و Makefile در پروژه‌های Go

این راهنما نحوهٔ راه‌اندازی `golangci-lint` و یک `Makefile` ساده برای تسریع چرخهٔ توسعه را نشان می‌دهد.

**فهرست راهبری**

| مرحله | موضوع                                                  | خروجی                          |
|-------|--------------------------------------------------------|--------------------------------|
| 1     | [نصب golangci-lint](#نصب-golangci-lint)                | دریافت باینری و نسخهٔ پایدار   |
| 2     | [پیکربندی `.golangci.yml`](#فایل-پیکربندی-golangciyml) | فعال‌سازی لینترها و قوانین     |
| 3     | [Makefile پیشنهادی](#makefile-پیشنهادی)                | اهداف lint/test/fmt/tidy/build |
| 4     | [نکات عملی](#نکات-عملی)                                | Hook، cache، کاهش زمان اجرا    |
| 5     | [نمونهٔ اجرایی](#نمونهٔ-اجرایی)                        | ارجاع به `samples/lint-demo`   |

#### نصب golangci-lint

```bash
go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest
```

#### فایل پیکربندی `.golangci.yml`

نمونهٔ حداقلی پیشنهادی:

```yaml
run:
  timeout: 3m
  tests: true
linters:
  enable:
    - govet
    - staticcheck
    - gosimple
    - ineffassign
    - deadcode
    - misspell
    - errcheck
     - nolintlint
     - gofmt
     - goimports
issues:
  exclude-use-default: false
  max-same-issues: 0
  max-issues-per-linter: 0
  exclude-rules:
    - path: _test\.go
      linters:
        - errcheck
```

#### Makefile پیشنهادی

اهداف رایج:

```Makefile
.PHONY: lint test fmt tidy

lint:
	golangci-lint run ./...

test:
	go test -race -cover ./...

fmt:
	go fmt ./...
	goimports -w .

tidy:
	go mod tidy

build:
	GOFLAGS="-trimpath" go build ./...

docker-build:
	docker build -t myapp:dev .

compose-up:
	docker compose up -d

compose-down:
	docker compose down -v
```

نکات عملی:

- Lint را در CI اجرا کنید و قبل از commit با hook بررسی کنید.
- از `--fix` برای برخی لینترها استفاده کنید: `golangci-lint run --fix`.
- زمان اجرا را با محدودکردن مسیرها کاهش دهید (مثلاً `./internal/...`).
- کش golangci-lint را در CI فعال کنید تا سرعت بالا رود.
- از اهداف `compose-*` برای آماده‌سازی وابستگی‌ها (DB/Redis) در تست‌های یکپارچه استفاده کنید.

نمونهٔ اجرایی را در `samples/lint-demo` ببینید.

