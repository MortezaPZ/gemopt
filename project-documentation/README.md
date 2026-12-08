# مستندات پروژه gemopt

بسته مستندات نسخه هدف `master` در commit `6087bd6179bd90595bbec98040dcdf4155bf6fb9`.

این پوشه مستقل از راهنماهای کوتاه داخل مخزن نوشته شده است. ادعای رفتاری آن با سورس همین commit تطبیق شده و در [`evidence/evidence-matrix.md`](evidence/evidence-matrix.md) شناسه دارد. متن‌های `README.md` و `CHANGES.md` خود پروژه، وقتی با کد اختلاف دارند، در مستندات به‌عنوان اختلاف ثبت شده‌اند و رفتار کد ملاک است.

زمان بررسی سورس: ۸ دسامبر ۲۰۲۶، ساعت ۱۲:۳۵ به‌وقت تهران (Asia/Tehran). شناسه commit پس از `git fetch origin master` با remote یکسان بود.

## مسیر مطالعه

| مخاطب | از اینجا شروع کند | سپس |
| --- | --- | --- |
| کارفرما | [`00-executive-summary.md`](00-executive-summary.md) | [`10-user-guide.md`](10-user-guide.md) |
| مدیر فنی | [`01-project-overview.md`](01-project-overview.md) | [`02-implementation-report.md`](02-implementation-report.md)، [`03-system-architecture.md`](03-system-architecture.md)، [`12-testing-validation.md`](12-testing-validation.md) |
| تیم توسعه | [`11-developer-guide.md`](11-developer-guide.md) | [`04-feature-and-module-guide.md`](04-feature-and-module-guide.md)، [`05-api-and-integrations.md`](05-api-and-integrations.md)، [`06-database-and-data-flow.md`](06-database-and-data-flow.md) |
| تیم بهره‌برداری | [`08-configuration-deployment.md`](08-configuration-deployment.md) | [`09-operations-and-maintenance.md`](09-operations-and-maintenance.md)، [`10-user-guide.md`](10-user-guide.md)، [`07-security-and-access.md`](07-security-and-access.md) |

## فهرست فایل‌ها

| فایل | کاربرد |
| --- | --- |
| [`00-executive-summary.md`](00-executive-summary.md) | ارزش، دامنه واقعی و محدودیت‌های مؤثر برای تحویل |
| [`01-project-overview.md`](01-project-overview.md) | زمینه، مرز سیستم و دو مسیر جستجو |
| [`02-implementation-report.md`](02-implementation-report.md) | قابلیت‌های تحویل‌شده در نسخه هدف، با شواهد |
| [`03-system-architecture.md`](03-system-architecture.md) | معماری C4، جریان و تصمیم‌های استنباط‌شده از کد |
| [`04-feature-and-module-guide.md`](04-feature-and-module-guide.md) | ماژول‌ها و قواعد رفتاری |
| [`05-api-and-integrations.md`](05-api-and-integrations.md) | قرارداد CLI، قالب `.gem` و پل 3ds Max |
| [`06-database-and-data-flow.md`](06-database-and-data-flow.md) | مدل پارامتر، فایل‌های خروجی و جریان داده |
| [`07-security-and-access.md`](07-security-and-access.md) | مرز اعتماد، اجرای فرایند و داده محلی |
| [`08-configuration-deployment.md`](08-configuration-deployment.md) | نصب، متغیرها، اجرا و بازگشت به خروجی قبلی |
| [`09-operations-and-maintenance.md`](09-operations-and-maintenance.md) | بهره‌برداری و رفع اشکال |
| [`10-user-guide.md`](10-user-guide.md) | راهنمای اپراتور پنجره گرافیکی |
| [`11-developer-guide.md`](11-developer-guide.md) | نقشه کد، build و توسعه |
| [`12-testing-validation.md`](12-testing-validation.md) | تست‌های موجود و نتیجه اجرای این بررسی |
| [`13-change-history.md`](13-change-history.md) | تاریخچه مخزن و شاخه واگرا |
| [`diagrams/`](diagrams/) | منبع نمودارهای Mermaid |
| [`evidence/`](evidence/) | manifest، پوشش، ماتریس شواهد، audit و گزارش اقدامات |
| [`gemopt-documentation.pdf`](gemopt-documentation.pdf) | نسخه چاپی همین فصل‌ها، فارسی و راست‌به‌چپ |

## نسخه بررسی‌شده

| مخزن | شاخه هدف | SHA | Baseline کارفرما |
| --- | --- | --- | --- |
| [MortezaPZ/gemopt](https://github.com/MortezaPZ/gemopt) | `master` | `6087bd6179bd90595bbec98040dcdf4155bf6fb9` | داده نشده |

شاخه `stone-pattern-map` روی GitHub وجود دارد و در این مستندات به‌عنوان قابلیت نسخه هدف توصیف نمی‌شود. جزئیات در [`13-change-history.md`](13-change-history.md) و [`evidence/repository-manifest.md`](evidence/repository-manifest.md) است.

## وضعیت انتشار این بسته

فایل‌های این پوشه محصول همین مأموریت مستندسازی هستند. سورس اجرایی پروژه در این مأموریت تغییر داده نشده است. جزئیات commit و pull request در خلاصه تحویل و [`evidence/mission-log.md`](evidence/mission-log.md) ثبت می‌شود.
