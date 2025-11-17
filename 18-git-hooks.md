### Git Hooks در پروژه‌های Go

Git hooks اسکریپت‌هایی هستند که قبل/بعد از عملیات گیت اجرا می‌شوند (مثل `pre-commit`, `pre-push`).
هدف: جلوگیری از ورود کد غیراستاندارد با اجرای خودکار `lint` و `test`.

**فهرست راهبری**

| مرحله | موضوع                                      | خروجی                                 |
|-------|--------------------------------------------|---------------------------------------|
| 1     | [روش راه‌اندازی](#روش-راه‌اندازی-پیشنهادی) | تعریف `.githooks/` و `core.hooksPath` |
| 2     | [نمونهٔ pre-commit](#نمونهٔ-pre-commit)    | اجرای lint/test قبل از commit         |
| 3     | [نمونهٔ pre-push](#نمونهٔ-pre-push)        | اجرای تست‌های سنگین پیش از push       |
| 4     | [بهترین‌عمل‌ها](#بهترین‌عمل‌ها)            | پیام مناسب و اجرای selective          |

#### روش راه‌اندازی پیشنهادی

1) قرار دادن اسکریپت‌ها در پوشهٔ `.githooks/` داخل ریپو
2) تنظیم مسیر hooks برای این ریپو:

```bash
git config core.hooksPath .githooks
```

یا نصب خودکار از طریق Makefile:

```Makefile
.PHONY: install-hooks uninstall-hooks

install-hooks:
	git config core.hooksPath .githooks

uninstall-hooks:
	git config --unset core.hooksPath || true
```

#### نمونهٔ `pre-commit`

اهداف:

- جلوگیری از commit در صورت خطای Lint/Test
- سریع، بی‌نیاز از ورودی کاربر

نمونه را در `samples/git-hooks-demo/.githooks/pre-commit` ببینید. محتوای پیشنهادی:

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "[pre-commit] running lint & unit-tests"
golangci-lint run ./...
go test ./...
```

بهترین‌عمل‌ها:

- خروج با کد 0/1 واضح
- پیام خطای کاربرپسند
- اجرای selectiv روی فایل‌های تغییرکرده (در صورت نیاز)

#### نمونهٔ `pre-push`

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "[pre-push] running race tests & coverage"
go test -race -cover ./...
```


