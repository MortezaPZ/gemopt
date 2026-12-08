# تاریخچه تغییرات

Baseline جداگانه‌ای از کارفرما برای «شروع دوره» داده نشده است. بنابراین این فصل ادعا نمی‌کند که کدام بخش در یک قرارداد یا توسط کدام ایجنت اضافه شده است. آنچه هست، تاریخچه Git از اولین commit تا SHA هدف، به‌علاوه یک شاخه واگرا که در هدف نیست.

همه commitهای `master` در metadata نویسنده `MortezaPZ` هستند. این فیلد به‌تنهایی انجام شخصی کار را ثابت نمی‌کند.

تاریخ‌ها به‌وقت تهران (Asia/Tehran) از `AuthorDate` خود commit آمده‌اند.

## master تا SHA هدف

| SHA کوتاه | زمان تهران | پیام | اثر در درخت، نسبت به والد |
| --- | --- | --- | --- |
| `fe98a8c` | ۲۲ اوت ۲۰۲۶، ۱۸:۱۹ | Gem cut optimiser: flat facets, real size, 5-decimal output | ورود اولیه پروژه: بسته، تست‌ها، MaxScript، پنجره، CLI |
| `6c0ffd0` | ۲۲ اوت ۲۰۲۶، ۱۹:۴۹ | Compare the render and the photo in the same colour space | `app.py` و تست تک‌نما. گاما و برش در مسیر worker |
| `b558220` | ۲۲ اوت ۲۰۲۶، ۲۱:۱۴ | Find the stone whatever colour the background is | ماسک بر اساس حاشیه در `inverse.py` و `app.py` |
| `a09dc11` | ۲ سپتامبر ۲۰۲۶، ۱۳:۰۶ | Tidy .gitignore | یک خط از `.gitignore` |
| `92c60e3` | ۸ سپتامبر ۲۰۲۶، ۰۰:۳۰ | Make N-fold arrows scale instead of matching an 8-arrow photo | `fold.py`، `pattern.py`، `diagram.py`، نمونه ۸ و ۱۶، گسترش CLI و پنجره |
| `b94c98d` | ۲۵ سپتامبر ۲۰۲۶، ۱۵:۰۷ | Keep the fitted form when the output facet count differs from the photo | `design.py`، حفظ فرم، نمونه ۱۲، `tests/test_preserve_form.py` |
| `89e1a06` | ۹ اکتبر ۲۰۲۶، ۱۹:۰۶ | docs: publish project documentation in English | `README.md` و `CHANGES.md` انگلیسی، تغییر نام batها، حذف `تغییرات.md` |
| `0db0e65` | ۳۱ اکتبر ۲۰۲۶، ۰۲:۴۴ | chore: organize reference assets and normalize image paths | JPG مرجع به `assets/reference-stone.jpg` |
| `6087bd6` | ۱ نوامبر ۲۰۲۶، ۱۲:۴۰ | docs: add folder guides | READMEهای پوشه‌ها. HEAD هدف |

رفتار نهایی ترکیب این commitهاست. پیام commit اول درباره culet نوک‌تیز با پیش‌فرض کد فعلی سازگار است. بند culet در `CHANGES.md` که در `89e1a06` آمده با آن پیش‌فرض سازگار نیست. شرح رفتار در [`02-implementation-report.md`](02-implementation-report.md) است.

رابطه commitها خطی است. `git merge-base` برای این نه commit موضوع واگرایی داخل master نیست. تاریخچه squash جداگانه‌ای در همین شاخه دیده نشد. clone هم shallow نبود، پس این نه commit تمام تاریخ reachable از master در زمان fetch است.

## آنچه در diff هست و در رفتار نهایی ماندگار است

این فهرست از پیام و از حضور کد در HEAD است، نه از یک baseline قراردادی.

- فست تخت، شعاع کمربند واحد، خروجی پنج رقم، کشف Max، و تست stand-in از commit اول هنوز در HEAD هستند.
- مقایسه هم‌گامای رندر و عکس و ماسک پس‌زمینه هنوز در `app.py` و `inverse.py` هستند.
- نگاشت N و حفظ فرم هنوز مسیر پنجره هستند.
- مستندات انگلیسی README جایگزین متن قبلی شده‌اند. دقت آن مستندات در فصل ۰۲ جداگانه سنجیده شده است.

## حذف‌شده از درخت

در `89e1a06` فایل `تغییرات.md` و `بررسی نصب مکس.bat` از درخت حذف شده‌اند. بات بررسی با نام `check-max.bat` مانده است. این سند متن حذف‌شده را بازسازی نمی‌کند.

## شاخه `stone-pattern-map`

نوک: `a77bf94015e025d328f3c59cd9ee7738608c063b` در ۴ اکتبر ۲۰۲۶ ساعت ۱۵:۳۶ تهران.  
merge-base با master: `b94c98df06a2c2ecab0d7c9d20f751849038e7cd`.

Commitهایی که فقط روی این شاخه‌اند:

| SHA کوتاه | پیام |
| --- | --- |
| `f8fd311` | Map a pattern onto the stone in two deterministic ways inside the Max build. |
| `a77bf94` | Seat a fixed-angle drawing on the table as origami folds. |

Diff سه‌نقطه نسبت به master حدود ۱۶ فایل و بیش از ۳۰۰۰ خط اضافه نشان می‌دهد، از جمله ماژول‌هایی که در master وجود ندارند. master بعد از merge-base فقط commitهای مستندات و جابه‌جایی دارایی را دارد. پس این شاخه نه پشت master است و نه جلوترِ خالص. قابلیت‌های آن در شرح نسخه هدف نیامده‌اند.

برای نسبت دادن آن کار به تحویل master باید ادغام انجام شود و دوباره از روی درخت ادغام‌شده مستند شود. این مأموریت آن ادغام را انجام نداده است.

## Release

Tag و GitHub Release در این بررسی دیده نشد. شماره نسخه بسته در کل تاریخ همین `0.1.0` مانده است. تغییر نسخه در `pyproject.toml` و `gemopt/__init__.py` با هم است و هر دو هنوز `0.1.0` هستند.
