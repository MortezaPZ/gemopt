# اعتبارسنجی و تست

## چه چیزی در مخزن است

۱۴ فایل زیر `tests/`، ۱۶۴ تابع با نام `test_*`، و ۲۲۳ مورد پس از گسترش `@pytest.mark.parametrize`. جمع‌آوری با `python3 -m pytest tests/ --collect-only -q` روی همین SHA این عدد را داد (`E-043`).

پوشش ادعاشده در README مخزن به حوزه هندسه، نور در برابر Snell و زاویه بحرانی و Fresnel و بقای انرژی، قالب Max، ساخت `.max` با اجرایی ساختگی، و UI اشاره می‌کند. گزارش coverage درصدی در مخزن نیست و در این بررسی تولید نشده است.

CI پروژه که همین تست‌ها را روی push اجرا کند در درخت نیست. GitHub فقط workflow دینامیک Dependabot را فهرست کرد. نتیجه این فصل جایگزین آن CI نیست.

## اجرای این بررسی

| مورد | مقدار |
| --- | --- |
| فرمان | `python3 -m pytest tests/ -q --tb=line` |
| پوشه | `/workspace` |
| SHA | `6087bd6179bd90595bbec98040dcdf4155bf6fb9` |
| سیستم | Linux، Python 3.12.3 |
| بسته‌های نصب‌شده برای اجرا | numpy 2.5.5، scipy 1.18.1، pytest 9.2.0، pillow و openpyxl در حدی که import تست‌ها برقرار شود |
| مدت گزارش pytest | ۹۷٫۱۰ ثانیه |
| کد خروج | ۱ |
| نتیجه | ۲۲۱ پاس، ۱ شکست، ۱ skip، ۱ warning |

این محیط، محیط توسعه اصلی پروژه و Windows کارگاه نیست. نسخه numpy و scipy از حداقل `requirements.txt` جدیدترند. پاس شدن تست‌ها روی این ترکیب، رفتار روی Python 3.10 یا روی 3ds Max را ثابت نمی‌کند.

## شکست

`tests/test_tomax.py::test_backslash_escapes_cannot_eat_a_path`

انتظار تست این است که متن اسکریپت تولیدشده زیررشته `\\app\\stone.gem` را داشته باشد، چون در MAXScript بک‌اسلش باید دوبل شود و پوشه `results\app` اگر خام نوشته شود مسیر را خراب می‌کند.

روی این Linux مسیر موقت با `/` ساخته شد. اسکریپت تولیدشده مسیر POSIX داشت و آن زیررشته ویندوزی در آن نبود. خود `_literal` در `gemopt/tomax.py` بک‌اسلش را به دو بک‌اسلش تبدیل می‌کند. این اجرا مسیری که از قبل بک‌اسلش داشته باشد به آن تابع نداد.

تست هم‌خانواده `test_every_path_reaches_the_script` در همین اجرا پاس شد. آن تست مسیر واقعی resolve‌شده را بعد از escape با متن اسکریپت مقایسه می‌کند.

جمع‌بندی: شکست، فرض جداکننده Windows داخل تست است. از این نتیجه نباید برگشت باگ escape روی Windows را نتیجه گرفت. اثبات مثبت escape روی مسیر `results\app` هم در این محیط به دست نیامد.

## Skip

`tests/test_tomax.py::test_a_real_subprocess_run_produces_the_max`

بدنه، اگر اجرایی stand-in بات نباشد، `pytest.skip("the .bat stand-in only runs on Windows")` می‌زند. روی این Linux رد شد. یعنی زنجیره واقعی `subprocess` تا فایل `.max` ساختگی در این اجرا طی نشد. بقیه تست‌های `test_tomax.py` با monkeypatch روی `subprocess.run` پاس شدند و متن اسکریپت را سنجیدند.

## Warning

در `tests/test_preserve_form.py::test_real_worker_preserves_form_and_keeps_true_optics_separate`، SciPy هشدار داد که `vectorized=True` حالت updating را به `deferred` برمی‌گرداند. تست پاس شد. همان ترکیب آرگومان در `_worker` پنجره استفاده می‌شود. اثر این هشدار بر کیفیت جستجو در این بررسی جداگانه اندازه گرفته نشد.

## اجراهای دیگر

| اقدام | نتیجه | وضعیت |
| --- | --- | --- |
| `build_stone(STANDARD_BRILLIANT)` و یک سنگ با `culet=0.04` | معتبر، ۵۷ و ۷۳، بسته، حجم حدود 1.580175؛ culet مثبت گروه `culet` و شمارش ۵۸ | RUNTIME_OBSERVED |
| `python -m gemopt optimise` با بودجه واقعی اپراتور | اجرا نشد | NOT_VERIFIED |
| پنجره tkinter | اجرا نشد. محیط مرورگر برای این برنامه دسکتاپ مسیر محصول نیست | NOT_VERIFIED |
| `optimise_diamond.py` و `compare_options.py` | اجرا نشدند | NOT_VERIFIED |
| `optimise_target.py` | اجرا نشد. از روی سورس `NameError` در `_init` قابل مشاهده است و اجرای آن فقط همان خطا را با چند فرایند نشان می‌داد | SOURCE_CONFIRMED برای نقص؛ اجرا NOT_VERIFIED |
| 3ds Max | روی این ماشین نیست | NOT_VERIFIED |
| زمان‌های ۷، ۱۳ و ۲۲ دقیقه | اندازه‌گیری نشد | NOT_VERIFIED |

## معنی برای تحویل

تست‌های هندسه، نور تحلیلی، برگه پارامتر، قالب متنی `.gem`، حفظ فرم، و بیشتر پل Max در این محیط پاس شدند. این پاس‌ها وجود مسیر کد و چند جواب تحلیلی را پشتیبانی می‌کنند. جایگزین مشاهده سنگ در کارگاه و جایگزین باز کردن `.max` در 3ds Max نیستند.

شناسه این اجرا برای audit: نتیجه بالا، کد خروج ۱، همان فرمان و همان SHA.
