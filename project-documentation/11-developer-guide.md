# راهنمای توسعه‌دهنده

## درخت

```text
gemopt/           بسته واردشدنی
  app.py          پنجره و worker
  cli.py          زیرفرمان‌ها
  geometry.py     CutParams و مش
  optics.py       مواد و trace
  scope.py        دوربین و محیط
  metrics.py      قطبی و ScoreWeights
  evaluate.py     هدف CLI
  optimize.py     DE داخلی و Optuna
  inverse.py      عکس و پروفایل
  fold.py         تشخیص و نگاشت N
  design.py       انتقال تراش و رندر دوگانه
  params.py       برگه جستجو
  maxbridge.py    gem/obj/csv و کشف Max
  tomax.py        ساخت max
  vessel.py       ظرف، بدون wiring
  calibrate.py    کالیبراسیون، بدون wiring محصول
  pattern.py      نمودار، غیر از مش نوری
  diagram.py      PNG نمودار
  pattern_maxscript.py
  report.py       HTML آزمایش‌های CLI
  precision.py    DECIMALS
  ies.py          LM-63
maxscript/        import_stone.ms و export_stone.ms
tests/            pytest
optimise_diamond.py
optimise_target.py    در این SHA در _init شکسته است
compare_options.py
```

ورود کتابخانه در `gemopt/__init__.py` هندسه، نور، scope، metrics، evaluate، params و optimize را صادر می‌کند. inverse و app و vessel و calibrate در آن فهرست نیستند. وارد کردن آن‌ها با مسیر ماژول است.

## محیط توسعه

Python 3.10 یا جدیدتر. روی این بررسی 3.12.3 بوده است.

```bash
python -m pip install -r requirements.txt
python -m pip install -e ".[dev]"
python -m pytest tests/ -q
```

تست‌ها Max واقعی نمی‌خواهند. یک مورد subprocess در `tests/test_tomax.py` اگر بات stand-in روی Windows نباشد skip می‌شود.

خروجی جستجو را commit نکنید. `.gitignore` پوشه `results*` و `out/` و cache را کنار گذاشته است.

## دو تابع هدف را قاطی نکنید

اگر باگ در پنجره است، از `InverseProblem` و `_worker` شروع کنید. اگر باگ در `python -m gemopt optimise` است، از `EvalConfig` و `evaluate` و `_run_differential_evolution`. وزن‌ها، سقف پرش، و حتی نمای پیش‌فرض این دو مسیر یکی نیستند. جدول در [`01-project-overview.md`](01-project-overview.md).

تغییر دادن `ScoreWeights` ظاهر پنجره را عوض نمی‌کند. تغییر `min_return` پنجره، CLI را عوض نمی‌کند.

## قرارداد مش

فست اصلی باید تخت بماند. حلقه culet مثبت عمداً در شعاع `culet/cos(half step)` نشسته است. اگر این شعاع را به خود `culet` برگردانید، تست `test_a_flat_culet_leaves_every_pavilion_main_in_one_plane` باید شکست بخورد. کامنت همان بلوک در `build_stone` شرح هندسی را دارد.

`validate` را در مسیر امتیازدهی دور نزنید. هر دو هدف، لیست غیرخالی را امتیاز صفر می‌دهند تا بهینه‌ساز کران را بدون exception طی کند.

## افزودن پارامتر جستجو

1. فیلد روی `CutParams` با پیش‌فرض سازگار با سنگ فعلی.
2. اثر در `build_stone` و در صورت نیاز در `derived` و `validate`.
3. ردیف در `DEFAULT_SPACE` اگر باید در برگه باشد. `enabled=False` یعنی در بردار پیش‌فرض نیست.
4. اگر پنجره باید آن را قفل یا آزاد کند، فیلد `Job` و خواندن در `_prepare_job`. فقط افزودن به `Job` کافی نیست. `target_kind` نمونه فیلدی است که به UI رسیده و به امتیاز نرسیده است.
5. تست گرد در `tests/test_geometry.py` یا `tests/test_params.py`.

`load_space` نام ناشناس را خطا می‌دهد. برگه‌های قدیمی کارگاه با ستون اضافه جدید تا وقتی نام فیلد در dataclass نباشد خوانده نمی‌شوند.

## جنس تازه

ثابت جدید را به `MATERIALS` اضافه کنید تا CLI با `--material` بشناسد. برای پنجره یک سه‌تایی به `MATERIALS_FA` اضافه کنید. اگر نام وسط `None` باشد، worker ماده `custom` با پاشندگی `0.02` می‌سازد و ثابت موتور را استفاده نمی‌کند. زیرکونیا امروز همین حالت است.

## Max

اسکریپت را طوری بنویسید که `import_stone.ms` هنوز خط `v` و `f` و `ior` را بفهمد. تست‌های `tests/test_maxscript_format.py` یک مفسر کوچک Python از قواعد Max دارند و جایگزین اجرای Max نیستند. `tests/test_tomax.py` متن اسکریپت تولیدشده و یک subprocess ساختگی را می‌سنجد.

`shell=True` اضافه نکنید. مسیر را با `_literal` در `tomax.py` بنویسید.

## دقت چاپ

خروجی فایل باید از `precision.fmt` یا قالب `DECIMALS` بیاید. چاپ خلاصه CLI با `.2f` برای انسان است و با فایل پنج‌رقمی یکی نیست. اگر آن چاپ را هم دقیق می‌کنید، تستی اضافه کنید که تا امروز این تفاوت را قفل نکرده است.

## تست

۱۴ فایل، ۱۶۴ تابع `test_*`، ۲۲۳ مورد پس از parametrize در جمع‌آوری این بررسی. دستور:

```bash
python -m pytest tests/ -q
```

پوشش درصدی در مخزن ذخیره نشده و این بررسی ابزار coverage را اجرا نکرده است. ادعای درصد پوشش نکنید.

سناریوهای سنگین نوری در `tests/test_pipeline.py` هستند، از جمله جستجوی ۴۰ و ۲۵۰ ارزیابی. زمان اجرا به CPU بستگی دارد.

## اسکریپت‌های ریشه

`optimise_diamond.py` اگر تغییر می‌کند باید آرگومان‌های `_init` با `initargs` یکی بماند. `optimise_target.py` امروز این شرط را نقض می‌کند: `_init` به `CutParams`، `n_base` و `girdle_multiple` اشاره دارد و هیچ‌کدام در scope تابع نیستند. `main` آرگومان `--facets` را به `init_args` نمی‌دهد. تعمیر پیشنهادی، هم‌شکل کردن `_init` با نسخه الماس در `optimise_diamond.py` است. این سند کد را تغییر نداده است.

`compare_options.py` مسیر Edge مخصوص یک محیط WSL دارد. برای ماشین دیگر آن مسیر باید عوض شود. این بررسی آن اسکریپت را اجرا نکرده است.

## شاخه واگرا

`stone-pattern-map` را داخل مستندات master به‌عنوان قابلیت موجود توصیف نکنید. merge-base آن `b94c98df` است. ادغام آن یک تصمیم محصول جدا است، چون `import_stone.ms` در آن شاخه صدها خط اختلاف دارد.

## سبک

کامنت‌های موجود انگلیسی و متن UI فارسی است. پیام خطای اپراتور در worker فارسی است. پیام CLI مخلوط است. هنگام تغییر، رشته‌ای که اپراتور می‌بیند را در `FA` یا در همان `ValueError` فارسی نگه دارید و شناسه‌های فایل و آرگومان را انگلیسی رها کنید.
