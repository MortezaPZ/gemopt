# Coverage ledger

SHA: `6087bd6179bd90595bbec98040dcdf4155bf6fb9`.  
فایل‌های tracked هنگام تحلیل: ۶۸.  
این ledger همان فهرست `git ls-files` است. وضعیت `reviewed` یعنی رفتار قابل استناد این مستند از خواندن همان فایل در این مأموریت آمده است. `partial` یعنی ساختار، امضا، یا بخش مؤثر خوانده شده و همه شاخه‌ها خط‌به‌خط بازگو نشده‌اند. `excluded-with-reason` یعنی از آن فایل ادعای منطقی استخراج نشده است.

هیچ فایل trackedی در وضعیت `pending` یا `inaccessible` نمانده است. پوشش، بررسی همین ۶۸ مسیر است و شامل فایل‌های untracked شاخه `stone-pattern-map` نمی‌شود.

| Repo | SHA | Module/Path | Review scope | Status | Evidence | Exclusion/Gap |
| --- | --- | --- | --- | --- | --- | --- |
| gemopt | 6087bd6 | `.gitignore` | قوانین نادیده‌گرفتن نتایج و رسانه | reviewed | E-041 | — |
| gemopt | 6087bd6 | `CHANGES.md` | ادعاهای متنی در برابر کد | reviewed | E-010 | متن با culet کد ناسازگار است |
| gemopt | 6087bd6 | `README.md` | ادعاهای محصول | reviewed | E-006 | چند عدد با موتور فرق دارد |
| gemopt | 6087bd6 | `assets/075 SPARK 5000 840 30D.ies` | وجود فایل و پذیرش `TILT=NONE` از راه کد | partial | E-038 | جدول کاندلا دوباره انتگرال گرفته نشد |
| gemopt | 6087bd6 | `assets/README.md` | راهنمای پوشه | reviewed | — | ادعای نوری ندارد |
| gemopt | 6087bd6 | `assets/reference-stone.jpg` | مسیر پیش‌فرض اسکریپت‌ها | excluded-with-reason | — | تصویر باینری؛ منطق از آن استخراج نشد |
| gemopt | 6087bd6 | `build-max-file.bat` | مسیر پیش‌فرض و فرمان tomax | reviewed | E-033 | — |
| gemopt | 6087bd6 | `check-max.bat` | فرمان maxcheck | reviewed | E-049 | — |
| gemopt | 6087bd6 | `compare_options.py` | ورودی، HTML، فراخوانی Edge | reviewed | E-037 | اجرای اسکریپت انجام نشد |
| gemopt | 6087bd6 | `docs/README.md` | راهنمای پوشه | reviewed | — | — |
| gemopt | 6087bd6 | `docs/_style.css` | وجود استایل | excluded-with-reason | — | روی رفتار اجرا اثر ندارد |
| gemopt | 6087bd6 | `docs/setup.pdf` | — | excluded-with-reason | — | PDF استخراج نشد و منبع حقیقت نیست |
| gemopt | 6087bd6 | `gemopt/README.md` | فهرست ناقص پوشه | reviewed | — | «۸ مورد دیگر» را خودش ارجاع می‌دهد |
| gemopt | 6087bd6 | `gemopt/__init__.py` | صادرات عمومی و نسخه | reviewed | E-002 | — |
| gemopt | 6087bd6 | `gemopt/__main__.py` | سوییچ `--gui` | reviewed | — | — |
| gemopt | 6087bd6 | `gemopt/app.py` | کنترل‌ها، Job، worker، خروجی | reviewed | E-005 E-014 E-020 E-022 تا E-026 E-033 | همه شاخه رسم canvas خط‌به‌خط تکرار نشده |
| gemopt | 6087bd6 | `gemopt/calibrate.py` | امضای توابع و نبود wiring | partial | E-047 | بدنه NNLS خط‌به‌خط در سند بازنویسی نشده |
| gemopt | 6087bd6 | `gemopt/cli.py` | parser و handlerها | reviewed | E-015 E-017 E-040 | — |
| gemopt | 6087bd6 | `gemopt/design.py` | transfer و render دوگانه | reviewed | E-025 | — |
| gemopt | 6087bd6 | `gemopt/diagram.py` | رسم و آزمون تقارن | partial | — | رنگ‌های ثابت UI نمودار در سند محصول نیامده |
| gemopt | 6087bd6 | `gemopt/evaluate.py` | EvalConfig و evaluate و make_reference | reviewed | E-017 E-019 | — |
| gemopt | 6087bd6 | `gemopt/fold.py` | detect و remap | reviewed | E-039 | — |
| gemopt | 6087bd6 | `gemopt/geometry.py` | CutParams، build_stone، facet_count | reviewed | E-007 E-008 E-011 E-012 E-029 E-048 | همه شاخه tier خط‌به‌خط در نثر نیامده؛ اثر آن در سند هست |
| gemopt | 6087bd6 | `gemopt/ies.py` | load_ies | reviewed | E-038 | — |
| gemopt | 6087bd6 | `gemopt/inverse.py` | InverseProblem و ماسک | reviewed | E-021 | `FixedInstrumentProblem` خوانده شد از نظر نقش؛ همه helperهای بار تصویر در نثر تکرار نشدند |
| gemopt | 6087bd6 | `gemopt/maxbridge.py` | gem/csv و کشف Max | reviewed | E-013 E-030 E-031 | parser OBJ کامل در سند نقل نشده |
| gemopt | 6087bd6 | `gemopt/metrics.py` | وزن، قطبی، هدف یکنواخت | reviewed | E-018 E-019 E-028 | — |
| gemopt | 6087bd6 | `gemopt/optics.py` | مواد، Fresnel، trace | reviewed | E-004 E-016 | حلقه داخلی chunk به‌صورت الگوریتم خلاصه شد نه شبه‌کد کامل |
| gemopt | 6087bd6 | `gemopt/optimize.py` | DE و Optuna | reviewed | E-023 | — |
| gemopt | 6087bd6 | `gemopt/params.py` | DEFAULT_SPACE و برگه | reviewed | E-009 | — |
| gemopt | 6087bd6 | `gemopt/pattern.py` | PatternLayout | partial | — | ثابت‌های 0.32 و 0.55 و نقش غیرنوری ثبت شد |
| gemopt | 6087bd6 | `gemopt/pattern_maxscript.py` | نوشتن ms از layout | partial | — | قالب از نمونه `gemstone_8_facets.ms` تطبیق شد |
| gemopt | 6087bd6 | `gemopt/precision.py` | DECIMALS | reviewed | E-013 | — |
| gemopt | 6087bd6 | `gemopt/report.py` | CSV و HTML | partial | — | CSS داخلی گزارش نقل نشده |
| gemopt | 6087bd6 | `gemopt/scope.py` | محیط‌ها و render | reviewed | E-027 | — |
| gemopt | 6087bd6 | `gemopt/tomax.py` | gem_to_max | reviewed | E-031 | — |
| gemopt | 6087bd6 | `gemopt/vessel.py` | پارامتر، پیش‌تنظیم، ساخت | reviewed | E-034 | هندسه حلقه داخلی خلاصه شد |
| gemopt | 6087bd6 | `gemstone_12_facets.ms` | نمونه الگوی ۱۲ | partial | — | سرآیند خانواده با فایل ۸ یکی فرض نشد؛ وجود فایل ثبت شد |
| gemopt | 6087bd6 | `gemstone_12_facets.png` | — | excluded-with-reason | — | تصویر |
| gemopt | 6087bd6 | `gemstone_16_facets.ms` | نمونه ۱۶ | partial | — | همان خانواده diagram |
| gemopt | 6087bd6 | `gemstone_16_facets.png` | — | excluded-with-reason | — | تصویر |
| gemopt | 6087bd6 | `gemstone_8_facets.ms` | سرآیند N=8 و sector 45 | reviewed | — | بدنه spline خلاصه شد |
| gemopt | 6087bd6 | `gemstone_8_facets.png` | — | excluded-with-reason | — | تصویر |
| gemopt | 6087bd6 | `maxscript/README.md` | راهنمای پوشه | reviewed | — | — |
| gemopt | 6087bd6 | `maxscript/export_stone.ms` | صادرات حدسی و CSV سه‌ستونه | reviewed | — | — |
| gemopt | 6087bd6 | `maxscript/import_stone.ms` | parser و ساخت poly و ماده | partial | E-032 | ادامه نسبت‌دهی material id بعد از خط ۸۰ دیده شد از نظر نقش، نه هر خط صحنه |
| gemopt | 6087bd6 | `optimise_diamond.py` | CLI موازی inverse الماس | reviewed | E-036 | اجرا نشد |
| gemopt | 6087bd6 | `optimise_target.py` | شکست initializer | reviewed | E-035 | عمداً اجرا نشد |
| gemopt | 6087bd6 | `pyproject.toml` | متادیتا و extra | reviewed | E-002 E-003 | — |
| gemopt | 6087bd6 | `requirements.txt` | قیدها | reviewed | E-003 | — |
| gemopt | 6087bd6 | `run-app.bat` | ورود GUI | reviewed | E-049 | — |
| gemopt | 6087bd6 | `tests/README.md` | فهرست تست | reviewed | E-046 | — |
| gemopt | 6087bd6 | `tests/test_app.py` | قرارداد UI و Job | partial | E-046 | نام تست‌ها جمع‌آوری شد؛ هر assertion جداگانه در سند نیامده |
| gemopt | 6087bd6 | `tests/test_both_views.py` | نمای دوگانه evaluate | partial | E-046 | — |
| gemopt | 6087bd6 | `tests/test_fold.py` | تشخیص و remap | partial | E-046 | — |
| gemopt | 6087bd6 | `tests/test_geometry.py` | بسته بودن، culet، ردیف | partial | E-046 | — |
| gemopt | 6087bd6 | `tests/test_maxscript_format.py` | roundtrip متنی gem | partial | E-046 | — |
| gemopt | 6087bd6 | `tests/test_metrics.py` | سقف تقارن | partial | E-046 | — |
| gemopt | 6087bd6 | `tests/test_optics.py` | Fresnel و انرژی | partial | E-046 | — |
| gemopt | 6087bd6 | `tests/test_params.py` | قفل و کمربند صاف | partial | E-046 | — |
| gemopt | 6087bd6 | `tests/test_pattern.py` | چیدمان N | partial | E-046 | — |
| gemopt | 6087bd6 | `tests/test_pipeline.py` | IES، جستجوی کوتاه، گزارش | partial | E-046 | — |
| gemopt | 6087bd6 | `tests/test_preserve_form.py` | worker حفظ فرم | partial | E-025 | — |
| gemopt | 6087bd6 | `tests/test_single_view.py` | گاما و پس‌زمینه | partial | E-046 | — |
| gemopt | 6087bd6 | `tests/test_tomax.py` | اسکریپت و stand-in | partial | E-031 | — |
| gemopt | 6087bd6 | `tests/test_vessel.py` | مش توخالی | partial | E-034 | — |
| gemopt | 6087bd6 | `راهنمای برنامه.pdf` | — | excluded-with-reason | — | PDF استخراج نشد |
| gemopt | 6087bd6 | `نمونه_تک_نما.png` | — | excluded-with-reason | — | تصویر |

جمع وضعیت از همین جدول: `reviewed` ۳۷، `partial` ۲۳، `excluded-with-reason` ۸. جمع ۶۸ و برابر `git ls-files` نسخه هدف است. هیچ مسیر trackedی بدون ردیف نیست.

تست‌ها `partial` هستند چون جمع‌آوری و نقش هر فایل ثبت شد و ادعای سند به نام تست به‌عنوان اثبات رفتار موکول به نتیجه اجرا در فصل ۱۲ است، نه به بازخوانی تک‌تک assertionها در نثر.
