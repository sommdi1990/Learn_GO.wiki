### golangci-lint و Makefile در پروژه‌های Go

این راهنما نحوهٔ راه‌اندازی `golangci-lint` و یک `Makefile` ساده برای تسریع چرخهٔ توسعه را نشان می‌دهد.

#### نصب golangci-lint

```bash
go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest
```

#### فایل پیکربندی `.golangci.yml`

نمونهٔ حداقلی پیشنهادی:

```yaml
run:
  timeout: 3m
linters:
  enable:
    - govet
    - staticcheck
    - gosimple
    - ineffassign
    - deadcode
    - misspell
    - errcheck
issues:
  exclude-use-default: false
  max-same-issues: 0
  max-issues-per-linter: 0
```

#### Makefile پیشنهادی

اهداف رایج:

```Makefile
.PHONY: lint test fmt tidy

lint:
	golangci-lint run ./...

test:
	go test ./...

fmt:
	go fmt ./...

tidy:
	go mod tidy
```

نکات عملی:

- Lint را در CI اجرا کنید و قبل از commit با hook بررسی کنید.
- از `--fix` برای برخی لینترها استفاده کنید: `golangci-lint run --fix`.
- زمان اجرا را با محدودکردن مسیرها کاهش دهید (مثلاً `./internal/...`).

نمونهٔ اجرایی را در `samples/lint-demo` ببینید.

