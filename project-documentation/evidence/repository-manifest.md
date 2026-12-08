# Repository manifest

زمان ثبت: ۸ دسامبر ۲۰۲۶، ۱۲:۳۵ به‌وقت تهران (Asia/Tehran).  
بررسی‌کننده این فایل، clone محلی workspace را با `git fetch origin master` و API شاخه‌های GitHub تطبیق داده است.

## مخزن هدف

| فیلد | مقدار |
| --- | --- |
| نام | `gemopt` |
| URL | `https://github.com/MortezaPZ/gemopt` |
| دید | public |
| شاخه پیش‌فرض و شاخه هدف | `master` |
| SHA هدف | `6087bd6179bd90595bbec98040dcdf4155bf6fb9` |
| پیام HEAD | `docs: add folder guides` |
| Author / Committer metadata | `MortezaPZ <mortezapzhm@gmail.com>` |
| AuthorDate / CommitDate | `2026-11-01T12:40:15+03:30` |
| یکسانی با `origin/master` پس از fetch | بله، هر دو SHA برابرند |
| Tag | هیچ tagی در clone نیست |
| Shallow | `git rev-parse --is-shallow-repository` برابر `false` |
| Submodule | `.gitmodules` وجود ندارد |
| Git LFS | بدون خروجی `git lfs ls-files` |
| وضعیت کاری هنگام شروع تحلیل | clean، بدون تغییر محلی، ۶۸ فایل tracked |
| Baseline کارفرما | داده نشده. commit ریشه تاریخچه `fe98a8ca10ebc907763cd59aff5ac8c4f72e4273` فقط نقطه شروع تاریخچه مخزن است و به‌عنوان baseline قراردادی یک دوره کاری استفاده نشده است |
| تعداد commit از ریشه تا HEAD | ۹ |
| CI تست داخل درخت | پوشه `.github/` در نسخه هدف نیست. GitHub فقط workflow دینامیک Dependabot با نام Dependency Graph را نشان می‌دهد |

SHA بالا برای تمام فصل‌های این بسته ثابت است. تحلیل رفتار از working tree همین SHA است. فایل مستندات بعداً روی شاخه `cursor/gemopt-full-documentation-5242` اضافه شده و سورس اجرایی را عوض نمی‌کند.

## شاخه دیگر همین مخزن

| شاخه | SHA نوک | نسبت با master |
| --- | --- | --- |
| `stone-pattern-map` | `a77bf94015e025d328f3c59cd9ee7738608c063b` | merge-base برابر `b94c98df06a2c2ecab0d7c9d20f751849038e7cd`. سه commit مستندات روی master در این شاخه نیست. دو commit این شاخه در master نیست: `f8fd311` و `a77bf94` |

`git diff --stat master...origin/stone-pattern-map` فایل‌های `gemopt/drape.py`، `gemopt/origami.py`، `gemopt/motif_cut.py`، `gemopt/design_output.py`، گسترش `import_stone.ms`، تست‌ها و `پترن روی سنگ.txt` را نشان می‌دهد. این فایل‌ها در درخت نسخه هدف نیستند و قابلیت آن‌ها در شرح محصول master نیامده است.

حفاظت شاخه: API برای هر دو شاخه `protected: false` برگرداند.

## مخازن در دسترس که بررسی و کنار گذاشته شدند

فهرست `GET /user/repos` برای حساب متصل `MortezaPZ`، ۳۲ مخزن در یک صفحه `per_page=100`. جست‌وجوی نام و توضیح:

| مخزن | تصمیم | دلیل |
| --- | --- | --- |
| `MortezaPZ/gemopt` | هدف | توضیح مخزن: بهینه‌ساز تراش سنگ و خروجی 3ds Max. `pushed_at` فهرست‌شده `2026-11-01T09:10:22Z` با تاریخ آخرین commit هم‌خوان است |
| `MortezaPZ/GlassMark` | خارج از محدوده محصول | توضیح: کاهش بازتاب روغن روی صفحه شیشه و جدا کردن نقطه مارکر. کد این workspace به آن ارجاع ندارد. جست‌وجوی code search برای `repo:MortezaPZ/GlassMark` با عبارت gemopt / stone.gem / pavilion نتیجه‌ای نداد |
| سایر مخازن همان حساب و دو مخزن `abadianparsa51/*` و `VahhabBM/webRTC-project` | خارج از محدوده | موضوع آن‌ها دفترکل، WebRTC، فروش، یادگیری ماشین، ربات و نمونه‌های دیگر است و در manifest، submodule یا importهای `gemopt` ارجاع نشده‌اند |

جست‌وجوی `org:MortezaPZ stone.gem OR gemopt` در GitHub code search مقدار `total_count: 0` برگرداند. این نتیجه با وجود خود مخزن `gemopt` سازگار نیست و به‌عنوان شاخص پوشش ایندکس استفاده نشده است. تصمیم محدوده بر اساس فهرست مخازن، توضیح‌ها، و نبود ارجاع در سورس هدف است.

## اجزای داخل همین مخزن

یک مخزن، یک بسته Python، سه اسکریپت ریشه، MaxScript، دارایی مرجع و تست. frontend جدا، worker جدا، و پایگاه داده جدا وجود ندارد. فرایند worker فقط فرزند همان برنامه دسکتاپ است.

## فایل‌های باینری و محرمانه

در نسخه هدف secret، توکن یا connection string مشاهده نشد. `.gitignore` ویدیوهای `Rec*.mp4`، فایل‌های `.opus` و `.zip` و `taj_test.png` را از انتشار کنار می‌گذارد. آن فایل‌ها در clone نیستند.

PDFهای `docs/setup.pdf` و `راهنمای برنامه.pdf` و تصویرها به‌عنوان منطق اجرایی خوانده نشدند. ادعای این مستندات از آن‌ها استخراج نشده است.
