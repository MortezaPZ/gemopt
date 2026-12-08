# پیکربندی، نصب و استقرار

محیط جداگانه‌ای به‌نام staging یا production در مخزن تعریف نشده است. «استقرار» یعنی کپی همین درخت روی رایانه کارگاه و نصب وابستگی Python. Docker، Compose، Kubernetes و pipeline انتشار در نسخه هدف نیستند.

## پیش‌نیاز

| ابزار | نسخه‌ای که مخزن اعلام کرده | نقش |
| --- | --- | --- |
| Python | `>=3.10` در `pyproject.toml` | اجرا |
| pip | همان Python | نصب |
| 3ds Max | نسخه‌ای در کد pin نشده | فقط برای `.max` |
| Windows | برای `run-app.bat`، `check-max.bat`، `build-max-file.bat` و دیالوگ explorer | مسیر اپراتور |

این بررسی روی Linux با Python 3.12.3 انجام شد. بات‌فایل‌ها اینجا اجرا نشدند.

## وابستگی

`requirements.txt`:

| بسته | قید | الزام عملی |
| --- | --- | --- |
| `numpy` | `>=1.24` | هسته |
| `scipy` | `>=1.10` | پنجره، inverse، calibrate، اسکریپت‌های ریشه |
| `pillow` | `>=9.0` | عکس و PNG |
| `openpyxl` | `>=3.1` | فقط xlsx. CSV بدون آن کار می‌کند |
| `pytest` | `>=7.0` | فقط تست |
| `optuna` | `>=3.0` | فقط `--backend optuna` |

`pyproject.toml` در `[project].dependencies` فقط `numpy` و `pillow` را دارد و SciPy را در extra هم نیاورده است. نصب با `pip install .` به‌تنهایی پنجره را راه نمی‌اندازد. مسیر پشتیبانی‌شده در `run-app.bat` و README، `pip install -r requirements.txt` است.

`app.REQUIRED` سه‌تایی `numpy`، `scipy` و `pillow` را هنگام شروع پنجره چک می‌کند.

## نصب

روی ماشین مقصد، در پوشه مخزن:

```bash
python -m pip install -r requirements.txt
```

برای برگه Excel:

```bash
python -m pip install "openpyxl>=3.1"
```

برای backend اختیاری:

```bash
python -m pip install "optuna>=3.0"
```

نصب editable برای توسعه:

```bash
python -m pip install -e ".[dev]"
```

این extra طبق `pyproject.toml` شامل pytest و openpyxl و optuna است و باز هم SciPy را از metadata پروژه نمی‌آورد. کنار آن `requirements.txt` لازم است.

## متغیرها

| نام | پیش‌فرض | اثر |
| --- | --- | --- |
| `GEMOPT_MAX_EXE` | خالی | اگر فایل وجود داشته باشد همان اجرایی Max استفاده می‌شود |
| `OMP_NUM_THREADS` و همتایان BLAS | برنامه در worker آن‌ها را `1` می‌کند | موازی‌سازی عددی داخل هر فرایند |

هیچ فایل `.env` در مخزن نیست.

## راه‌اندازی اپراتور

Windows، از پوشه مخزن:

```bat
run-app.bat
```

معادل:

```bat
python -m gemopt.app
```

یا:

```bat
python -m gemopt --gui
```

`run-app.bat` کدصفحه را UTF-8 می‌کند، به پوشه خودش `cd` می‌کند، و اگر Python خطا بدهد مکث می‌کند تا پیام خوانده شود.

بررسی Max:

```bat
check-max.bat
```

معادل `python -m gemopt maxcheck`.

## ساخت `.max` بعد از جستجو

پنجره خودش `gem_to_max` را صدا می‌زند. برای تکرار روی یک `.gem` موجود:

```bat
build-max-file.bat "C:\path\stone.gem"
```

بدون آرگومان، بات فایل `results\app\stone.gem` را می‌خواهد. پوشه واقعی پنجره `results\app\<برچسب زمان>\stone.gem` است. آرگومان را بدهید یا فایل را به همان مسیر پیش‌فرض کپی کنید.

اگر Max روی ماشین جستجو نیست، `stone_build.ms` را به ماشین Max ببرید و از Scripting سپس Run Script اجرا کنید. اسکریپت مسیر مطلق `gemFile` را در خود دارد. اگر پوشه بین دو ماشین جابه‌جا شده باشد، آن مسیر مطلق دیگر معتبر نیست و باید اسکریپت دوباره ساخته شود یا مسیر داخل آن با محل جدید فایل یکی شود.

## فرمان‌های بررسی سلامت

```bash
python -m gemopt maxcheck
python -m gemopt render -o stone.png
python -m gemopt export --diameter 6.5 -o export
python -m pytest tests/ -q
```

`render` بدون استدلال اضافه یک PNG از برلیان استاندارد با جنس شیشه و نمای تاج می‌سازد. این سلامت موتور است و به عکس کارگاه وابسته نیست.

`maxcheck` روی ماشینی که Max ندارد باید با پیام فارسی و کد ۱ تمام شود. این شکست نصب Python نیست.

## خروجی و بازگشت

هر اجرای پنجره پوشه جدید می‌سازد. بازگشت به نتیجه قبلی یعنی استفاده از همان پوشه قدیمی. برنامه دکمه بازگشت نسخه ندارد.

بازگشت کد برنامه به یک commit قدیمی با Git ممکن است و روی نتایج تولیدشده اثری ندارد. این مخزن tag انتشار ندارد. SHA هدف این سند `6087bd6179bd90595bbec98040dcdf4155bf6fb9` است.

فرمان `optimise` پوشه `--outdir` را درجا به‌روز می‌کند. قبل از اجرای دوباره، پوشه قبلی را کپی کنید اگر باید بماند.

## تفاوت ماشین‌ها

| موقعیت | انتظار |
| --- | --- |
| Windows با Python و requirements و بدون Max | پنجره و فایل‌های متنی و `stone_build.ms` |
| Windows با Max در مسیر استاندارد یا `GEMOPT_MAX_EXE` | همان‌ها به‌علاوه `.max` اگر Max در مهلت ۴۲۰ ثانیه فایل را بسازد |
| Linux یا macOS | ماژول Python و تست‌ها. بات‌فایل، explorer، و رجیستری Max در دسترس نیستند |
| نصب فقط از metadata پروژه بدون requirements | کمبود SciPy هنگام باز کردن پنجره |

## آنچه نباید از این فصل انتظار داشت

اسکریپت خاموش‌کردن سرویس، health check شبکه‌ای، backup پایگاه، و rollback استقرار خوشه‌ای در مخزن نیست و اینجا اختراع نشده است.
