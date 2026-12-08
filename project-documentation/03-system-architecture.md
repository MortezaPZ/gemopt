# معماری سیستم

نمودارها از ساختار همین commit استنباط شده‌اند. تصمیم معماریِ نوشته‌شده به‌صورت ADR در مخزن وجود ندارد. هر جا علت از کامنت کد خوانده شده، همان کامنت ذکر شده است. عنوان «استنباط از وضعیت فعلی» یعنی علت کسب‌وکار جداگانه‌ای در مخزن ثبت نشده است.

منبع Mermaid: [`diagrams/`](diagrams/). رندر به تصویر در این بررسی انجام نشده است (`NOT_RUN`).

## زمینه (C4 Context)

سیستم یک برنامه محلی است. اپراتور عکس و پارامتر می‌دهد. اگر 3ds Max روی همان ماشین باشد، فرایند جداگانه Max فایل `.max` را می‌نویسد. فایل IES فقط داده ورودی نور است.

```mermaid
flowchart LR
  operator["اپراتور کارگاه"]
  gemopt["gemopt 0.1.0<br/>Python محلی"]
  max["3ds Max<br/>اختیاری، همان ماشین"]
  files["پوشه نتایج<br/>gem, obj, json, png, ms"]

  operator -->|عکس، جنس، قطر، تعداد ستون| gemopt
  gemopt --> files
  gemopt -->|3dsmaxbatch یا 3dsmax.exe| max
  max -->|stone.max| files
```

عنوان: زمینه سیستم. محدوده: نسخه `master` در SHA هدف. 3ds Max خارج از فرایند Python است و فقط با فایل و خط فرمان به آن وصل می‌شود.

## ظرف‌ها (C4 Container)

یک مخزن و یک فرایند رابط. جستجو در فرایند فرزند `spawn` است و آن فرزند می‌تواند `ProcessPoolExecutor` بسازد. Max فرایند سوم است.

```mermaid
flowchart TB
  subgraph desktop["رایانه اپراتور"]
    ui["فرایند رابط tkinter<br/>gemopt.app"]
    worker["فرایند _worker"]
    pool["pool ارزیابی"]
    maxp["3dsmaxbatch.exe"]
  end
  ui -->|Job قابل pickle، Queue، Event| worker
  worker --> pool
  worker --> maxp
```

عنوان: ظرف‌های زمان اجرا. جهت پیکان از فراخواننده به فراخوانده است. ارتباط UI و worker حافظه مشترک نیست. صف پیام پیشرفت و رویداد توقف است.

## اجزا

| جزء | فایل | مسئولیت |
| --- | --- | --- |
| رابط | `gemopt/app.py` | فرم، اعتبار قطر و جدول، شروع فرایند |
| بار عکس | `gemopt/inverse.py` | ماسک، قاب قطبی، حل پروفایل |
| تقارن تصویر | `gemopt/fold.py` | تشخیص N و نگاشت شعاعی بدون تغییر شعاع |
| انتقال تراش | `gemopt/design.py` | عوض کردن فقط `n_base` و رندر دوگانه |
| مش | `gemopt/geometry.py` | `CutParams` به چندضلعی تخت و بسته |
| نور | `gemopt/optics.py` | برخورد و Fresnel برداری |
| دوربین scope | `gemopt/scope.py` | تصویر ارتوگرافیک و جمع انرژی |
| امتیاز CLI | `gemopt/evaluate.py`، `gemopt/metrics.py` | عدد واحد برای `optimise` |
| جستجوی CLI | `gemopt/optimize.py` | DE با بودجه ارزیابی یا Optuna |
| فضای پارامتر | `gemopt/params.py` | CSV/XLSX و قفل ردیف‌ها |
| تبادل | `gemopt/maxbridge.py`، `gemopt/tomax.py` | `.gem` و راه‌اندازی Max |
| ظرف | `gemopt/vessel.py` | مش توخالی، بدون entry point محصول |
| گزارش CLI | `gemopt/report.py` | HTML و CSV آزمایش |

وابستگی رو به پایین است: UI به inverse و design و tomax. inverse به optics و geometry و metrics. optics به geometry. geometry به `pattern.sector_degrees` برای گام زاویه. `optimize` به `evaluate` وابسته است و UI به `optimize` وابسته نیست.

## جریان داده جستجوی پنجره

نمودار توالی در [`diagrams/04-gui-search-sequence.md`](diagrams/04-gui-search-sequence.md).

خلاصه گام‌ها:

1. `_start` قطر را بین ۰٫۱ و ۱۰۰ و جدول قفل‌شده را بین ۴۵ و ۶۸ درصد می‌پذیرد.
2. `_prepare_job` جنس را می‌سازد، عکس را با تعداد مبدأ بار می‌کند، و فضای جستجو را با `bind_symmetry` روی همان تعداد می‌بندد.
3. DE بردار پارامترهای آزاد را به `_eval_one` می‌دهد و امتیاز منفی `InverseProblem.score` را کمینه می‌کند.
4. برنده با `transfer_cut` به `job.n_base` می‌رود.
5. `FixedInstrumentProblem` با پروفایل حل‌شده روی مش مقصد یک امتیاز نوری جدا می‌دهد. این امتیاز هدف جستجو نبوده است.
6. فایل‌ها نوشته می‌شوند و `gem_to_max` اجرا می‌شود.

## مرز شکست

| شکست | رفتار پیاده‌شده |
| --- | --- |
| هندسه نامعتبر | امتیاز صفر، بدون exception به بهینه‌ساز inverse |
| مش غیر بسته | همان |
| عکس بدون سنگ | `ValueError` از loader. پنجره آن را در دیالوگ خطا نشان می‌دهد |
| دو نما با تعداد پیکان ناسازگار | `ValueError` فارسی در `_prepare_job` |
| مرگ worker به‌خاطر حافظه | پیام `degraded` و ادامه سریال |
| توقف کاربر | `Event` و `KeyboardInterrupt` داخل نسل. خروجی نهایی نوشته نمی‌شود |
| Max نیست | `MaxResult.ok=False`، بقیه فایل‌ها نوشته شده‌اند، `result.json` فیلد `max_file` برابر null |
| Max تا ۴۲۰ ثانیه جواب ندهد | پیام timeout و باقی ماندن اسکریپت build |
| استثنای پیش‌بینی‌نشده worker | متن traceback از صف به دیالوگ |

جستجوی CLI در `evaluate` هم نامعتبر را با امتیاز صفر برمی‌گرداند. خطای فایل پارامتر ناشناخته در `load_space` استثنا است و اجرا را متوقف می‌کند.

## توپولوژی استقرار

یک دایرکتوری کاری. وابستگی به شبکه در کد محصول نیست. IES و عکس از دیسک محلی خوانده می‌شوند. نتایج زیر همان current working directory ساخته می‌شوند، چون `run-app.bat` ابتدا `cd /d "%~dp0"` می‌کند.

نمودار استقرار: [`diagrams/07-deployment.md`](diagrams/07-deployment.md).

## تصمیم‌های قابل خواندن از کد

این‌ها ADR رسمی نیستند.

| موضوع | آنچه کد انجام می‌دهد | منبع |
| --- | --- | --- |
| چرا Python به‌جای رندر Max در حلقه | کامنت ماژول نور: ردیابی عددی به‌جای فریم چنددقیقه‌ای | `gemopt/optics.py` ابتدای فایل |
| چرا DE داخلی در CLI | کامنت `optimize.py`: بودجه باید تعداد فراخوانی باشد نه تعداد نسل SciPy | `gemopt/optimize.py` |
| چرا پنجره SciPy DE است | پنجره نسل را خودش batch می‌کند و `vectorized=True` می‌دهد | `gemopt/app.py` تابع `_worker` |
| چرا culet پیش‌فرض خاموش است | کامنت `params.py`: صفحه کف نقص گزارش شده بوده است | `gemopt/params.py` ردیف `culet` |
| چرا شعاع داخلی ۱ است | کامنت `Job`: نور به اندازه مطلق حساس نیست و خروجی Max حساس است | `gemopt/app.py` کلاس `Job` |
| چرا دو تصویر وقتی N عوض می‌شود | docstring `design.py`: تغییر نرمال، مسیر نور را عوض می‌کند | `gemopt/design.py` |
| چرا `.gem` به‌جای فقط OBJ | کامنت `maxbridge.py`: MaxScript بدون دیالوگ importer | `gemopt/maxbridge.py` |

## آنچه معماری نیست

- `threading` در `app.py` وارد شده و در مسیر اجرا استفاده نشده است. همزمانی با `multiprocessing` است.
- `shape_vessel` معماری ظرف در محصول نیست.
- شاخه `stone-pattern-map` یک گسترش Max برای نشاندن طرح روی سنگ است و در این ظرف‌ها حضور ندارد.
