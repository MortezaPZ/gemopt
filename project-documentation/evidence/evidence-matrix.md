# ماتریس شواهد

نسخه هدف برای همه ردیف‌ها: مخزن `MortezaPZ/gemopt`، SHA `6087bd6179bd90595bbec98040dcdf4155bf6fb9`.

لینک immutable وقتی خط در همین بررسی خوانده شده به شکل `https://github.com/MortezaPZ/gemopt/blob/6087bd6179bd90595bbec98040dcdf4155bf6fb9/<path>#L<a>-L<b>` قابل ساخت است. شماره خط‌ها از خواندن فایل محلی همین SHA است.

وضعیت‌ها: `SOURCE_CONFIRMED`، `RUNTIME_OBSERVED`، `TEST_PRESENT`، `TEST_PASSED`، `TEST_FAILED`، `PARTIAL`، `NOT_VERIFIED`، `NOT_APPLICABLE`. نتیجه pytest اگر در فصل ۱۲ ثبت شده باشد جدا از تأیید سورس است و این جدول را عوض نمی‌کند مگر جایی که خود اجرا موضوع ادعا باشد.

| ID | ادعا | مسیر | نماد / بازه خط | نوع | وضعیت |
| --- | --- | --- | --- | --- | --- |
| E-001 | HEAD هدف با `origin/master` پس از fetch یکی است | git | `6087bd6179bd90595bbec98040dcdf4155bf6fb9` | git | SOURCE_CONFIRMED |
| E-002 | نسخه بسته `0.1.0` و Python `>=3.10` | `pyproject.toml` | `[project]` خط ۶ تا ۱۰؛ `__version__` در `gemopt/__init__.py` | manifest | SOURCE_CONFIRMED |
| E-003 | وابستگی مستقیم metadata فقط numpy و pillow است و requirements شامل scipy است | `pyproject.toml`، `requirements.txt` | dependencies خط ۱۱؛ requirements خط ۱ تا ۳ | manifest | SOURCE_CONFIRMED |
| E-004 | مواد موتور: diamond 2.4175 / 0.044، glass 1.52 / 0.008، lead_crystal 1.545 / 0.013، cubic_zirconia 2.16 / 0.06 | `gemopt/optics.py` | `DIAMOND` تا `MATERIALS` خط ۸۵ تا ۹۰ | کد | SOURCE_CONFIRMED |
| E-005 | پنجره زیرکونیا را با نام `None` و IOR `2.20` می‌سازد و worker برای `material is None` ماده custom با dispersion `0.02` می‌سازد | `gemopt/app.py` | `MATERIALS_FA` خط ۱۰۷ تا ۱۱۳؛ `_prepare_job` خط ۲۵۵ تا ۲۵۶؛ `_start` خط ۱۰۹۱ تا ۱۱۲۸ | کد | SOURCE_CONFIRMED |
| E-006 | README ضریب‌ها را 1.52 و 1.54 و 2.20 و 2.42 نوشته است | `README.md` | بخش Features | مستند مخزن | SOURCE_CONFIRMED |
| E-007 | `culet` پیش‌فرض `0.0` و معنی pointed است | `gemopt/geometry.py` | فیلد `culet` خط ۱۱۲ تا ۱۱۳ | کد | SOURCE_CONFIRMED |
| E-008 | `culet>0` حلقه در شعاع `culet/cos_half` و فست `culet`؛ `culet==0` یک رأس | `gemopt/geometry.py` | بلوک culet خط ۶۲۱ تا ۶۳۷ و فست خط ۷۶۲ تا ۷۶۳ | کد | SOURCE_CONFIRMED |
| E-009 | پنجره پیش‌فرض `pointed_culet=True` و آن را با `lock("culet", 0)` اعمال می‌کند. برداشتن تیک `enable("culet")` است | `gemopt/app.py` | `Job` خط ۲۱۳؛ `_prepare_job` خط ۲۷۴ تا ۲۷۷؛ چک‌باکس خط ۸۴۶ | کد | SOURCE_CONFIRMED |
| E-010 | `CHANGES.md` می‌گوید culet تخت می‌ماند | `CHANGES.md` | بخش Culet خط ۷ تا ۹ | مستند مخزن | SOURCE_CONFIRMED |
| E-011 | برلیان استاندارد در این محیط معتبر، ۵۷ فست، ۷۳ چندضلعی، بسته، و `culet=0.04` دارای گروه culet و ۵۸ فست بود | اجرای محلی `build_stone` | همان SHA، ۸ دسامبر ۲۰۲۶ | اجرا | RUNTIME_OBSERVED |
| E-012 | `flat_girdle` پیش‌فرض True و هر دو لبه را هم‌ضخامت می‌کند | `gemopt/geometry.py` | فیلد خط ۱۴۵ تا ۱۵۳؛ اعمال خط ۵۵۷ تا ۵۵۹ | کد | SOURCE_CONFIRMED |
| E-013 | `DECIMALS = 5` و `.gem` با همان تعداد رقم نوشته می‌شود | `gemopt/precision.py`، `gemopt/maxbridge.py` | خط ۱۷؛ `write_gem` خط ۷۶ تا ۹۶ | کد | SOURCE_CONFIRMED |
| E-014 | مقیاس پنجره `diameter_mm / 2` با پیش‌فرض قطر ۶٫۵ | `gemopt/app.py` | `Job.diameter_mm` خط ۲۰۷؛ `_worker` خط ۴۵۳ تا ۴۵۶ | کد | SOURCE_CONFIRMED |
| E-015 | `optimise --scale` پیش‌فرض ۶٫۵ مستقیم به `write_gem` می‌رود و help آن را قطر می‌نامد. `export --diameter` نصف می‌شود | `gemopt/cli.py` | آرگومان خط ۴۱۳ تا ۴۱۴؛ نوشتن خط ۲۳۶؛ تبدیل قطر خط ۴۴۵ تا ۴۴۶ و ۴۷۳ تا ۴۷۶ | کد | SOURCE_CONFIRMED |
| E-016 | Fresnel غیرقطبیده و TIR در `_fresnel`؛ پیش‌فرض `trace` پرش ۲۴ و وزن `1e-3` | `gemopt/optics.py` | خط ۲۹۰ تا ۳۰۶ و ۳۰۹ تا ۳۱۷ | کد | SOURCE_CONFIRMED |
| E-017 | `EvalConfig` پیش‌فرض نمای pavilion و ۱۴ پرش و شیشه؛ CLI `--view` پیش‌فرض crown | `gemopt/evaluate.py`، `gemopt/cli.py` | `EvalConfig` خط ۵۱ تا ۷۳؛ `_add_common` خط ۳۲۲ تا ۳۲۳ | کد | SOURCE_CONFIRMED |
| E-018 | وزن‌های `ScoreWeights` و دروازه کنتراست | `gemopt/metrics.py` | کلاس خط ۲۸۳ تا ۳۳۳ | کد | SOURCE_CONFIRMED |
| E-019 | هدف یکنواخت جمله الگو را به بازگشت نور تبدیل می‌کند و `mirror_target` همان `uniform_target` است | `gemopt/evaluate.py`، `gemopt/metrics.py` | evaluate خط ۱۹۱ تا ۱۹۵؛ metrics خط ۳۷۸ تا ۴۰۴ | کد | SOURCE_CONFIRMED |
| E-020 | GUI مقدار `target_kind` را در Job می‌گذارد و `_prepare_job` آن را نمی‌خواند | `gemopt/app.py` | فیلد خط ۱۹۴؛ ساخت Job خط ۱۱۲۹؛ آماده‌سازی خط ۲۴۲ تا ۲۷۸ | کد | SOURCE_CONFIRMED |
| E-021 | امتیاز inverse: صفر برای هندسه بد، PSF 2.5، min_return 0.55، return_weight 0.45، جریمه تقارن 0.35 | `gemopt/inverse.py` | `InverseProblem` خط ۲۵۰ تا ۳۳۸ | کد | SOURCE_CONFIRMED |
| E-022 | پنجره `max_bounces=10` و `psf_sigma=2.5` می‌گذارد | `gemopt/app.py` | `_prepare_job` خط ۲۶۵ تا ۲۶۶ | کد | SOURCE_CONFIRMED |
| E-023 | DE پنجره SciPy است و پرداخت Nelder–Mead تا ۶۰۰ ارزیابی است. DE داخلی CLI در `optimize.py` با f=0.7 و cr=0.9 و بودجه ارزیابی است. `auto` به `de` می‌رود | `gemopt/app.py`، `gemopt/optimize.py` | app خط ۳۷۳ تا ۴۰۴؛ optimize خط ۱۱۱ تا ۱۱۴ و ۱۲۲ تا ۱۷۶ | کد | SOURCE_CONFIRMED |
| E-024 | `EFFORT` برابر fast 8×8، normal 16×10، deep 26×14 است و دقیقه‌ها فقط متن UI هستند | `gemopt/app.py` | خط ۵۹ تا ۶۳ و ۱۱۵ تا ۱۱۹ | کد | SOURCE_CONFIRMED |
| E-025 | جستجو روی source fold است و `transfer_cut` فقط `n_base` را عوض می‌کند. رندر طرح و نور در `render_design` جدا می‌شوند | `gemopt/app.py`، `gemopt/design.py` | worker خط ۴۲۰ تا ۴۴۱؛ design خط ۲۰ تا ۲۲ و ۴۹ تا ۷۶ | کد | SOURCE_CONFIRMED |
| E-026 | `result.json` حالت `preserve_form` و انواع preview/optics را می‌نویسد | `gemopt/app.py` | دیکشنری summary خط ۴۷۳ تا ۴۹۳ | کد | SOURCE_CONFIRMED |
| E-027 | باندهای scope قلب و پیکان و idealscope | `gemopt/scope.py` | خط ۱۴۹ تا ۱۸۰ | کد | SOURCE_CONFIRMED |
| E-028 | قطبی ۶۴ در ۲۵۶ | `gemopt/metrics.py` | `POLAR_R` و `POLAR_THETA` خط ۴۲ تا ۴۳ | کد | SOURCE_CONFIRMED |
| E-029 | فرمول شمارش فست و کنار گذاشتن کمربند از شمارش صیقلی | `gemopt/geometry.py` | `facet_count` خط ۲۷۱ تا ۳۰۰ | کد | SOURCE_CONFIRMED |
| E-030 | قالب `.gem` نسخه ۱ و sidecar JSON | `gemopt/maxbridge.py` | `GEM_VERSION` خط ۴۵؛ `write_gem` خط ۵۸ تا ۱۱۰ | کد | SOURCE_CONFIRMED |
| E-031 | کشف Max با `GEMOPT_MAX_EXE` و اجرای subprocess بدون shell و timeout ۴۲۰ | `gemopt/maxbridge.py`، `gemopt/tomax.py` | env خط ۲۲۵ تا ۲۳۹؛ `gem_to_max` خط ۹۶ تا ۱۷۰ | کد | SOURCE_CONFIRMED |
| E-032 | importer خط `v` و `f` و `ior` را می‌خواند و بقیه کلیدها را نادیده می‌گیرد | `maxscript/import_stone.ms` | `gemReadFile` خط ۲۸ تا ۶۸ | کد | SOURCE_CONFIRMED |
| E-033 | بات ساخت Max پیش‌فرض `results\app\stone.gem` دارد و پنجره زیرپوشه زمان می‌سازد | `build-max-file.bat`، `gemopt/app.py` | بات خط ۷؛ `outdir` خط ۱۱۲۴ | کد | SOURCE_CONFIRMED |
| E-034 | `vessel` زیرفرمان و ویجت ندارد. برچسب `shape_vessel` استفاده نشده است | `gemopt/vessel.py`، `gemopt/cli.py`، `gemopt/app.py` | پیش‌تنظیم‌ها خط ۱۳۱ تا ۱۴۷؛ نبود parser؛ `FA` خط ۵۳ | کد | SOURCE_CONFIRMED |
| E-035 | `optimise_target.py` در `_init` به `CutParams` و `n_base` و `girdle_multiple` بدون تعریف اشاره می‌کند | `optimise_target.py` | import خط ۳۰ تا ۳۲؛ `_init` خط ۴۴ تا ۵۹ | کد | SOURCE_CONFIRMED |
| E-036 | `optimise_diamond.py` آرگومان‌های `_init` را از جمله facets پاس می‌دهد | `optimise_diamond.py` | `_init` خط ۳۸ تا ۴۶؛ `init_args` خط ۷۶ تا ۷۷ | کد | SOURCE_CONFIRMED |
| E-037 | `compare_options.py` Edge را از مسیر ثابت WSL بدون بررسی وجود فایل اجرا می‌کند | `compare_options.py` | `EDGE` خط ۳۴؛ `subprocess.run` خط ۲۹۳ تا ۲۹۷ | کد | SOURCE_CONFIRMED |
| E-038 | `load_ies` غیر از `TILT=NONE` را قبول نمی‌کند | `gemopt/ies.py` | `load_ies` خط ۸۲ تا ۸۷ | کد | SOURCE_CONFIRMED |
| E-039 | `detect_fold` روی بازه ۳ تا ۲۴ و در تصویر بی‌ویژگی به ۸ برمی‌گردد | `gemopt/fold.py` | خط ۱۴ تا ۴۴ | کد | SOURCE_CONFIRMED |
| E-040 | زیرفرمان‌های CLI همان هشت نام ثبت‌شده در `build_parser` هستند | `gemopt/cli.py` | خط ۳۸۱ تا ۴۵۶ | کد | SOURCE_CONFIRMED |
| E-041 | پایگاه داده و endpoint HTTP در درخت هدف نیستند | درخت و جست‌وجوی import | نبود ماژول شبکه | کد | SOURCE_CONFIRMED |
| E-042 | شاخه `stone-pattern-map` از master واگرا است و ماژول‌های drape/origami در master نیستند | git | merge-base `b94c98df`؛ نوک `a77bf94` | git | SOURCE_CONFIRMED |
| E-043 | suite در جمع‌آوری ۲۲۳ مورد از ۱۶۴ تابع تست است | `pytest --collect-only` | ۸ دسامبر ۲۰۲۶ روی همین SHA | اجرا | RUNTIME_OBSERVED |
| E-044 | زمان‌های دقیقه‌ای UI در این بررسی اندازه‌گیری نشده‌اند | `gemopt/app.py` | فقط رشته خط ۶۱ تا ۶۳ | نبود اندازه‌گیری | NOT_VERIFIED |
| E-045 | اجرای `import_stone.ms` داخل 3ds Max در این بررسی انجام نشده است | محیط | Max نصب نیست | اجرا | NOT_VERIFIED |
| E-046 | تست‌های هندسه، نور، قالب gem، و worker در درخت هستند | `tests/` | ۱۴ فایل | تست | TEST_PRESENT |
| E-047 | `calibrate.py` از CLI و GUI فراخوانی نمی‌شود | `gemopt/calibrate.py` | تابع‌ها از خط ۵۵؛ نبود import در `cli.py` و `app.py` | کد | SOURCE_CONFIRMED |
| E-048 | گروه‌های فست شامل table، bezel، girdle، pavilion_main و culet هستند وقتی شاخه مربوط روشن باشد | `gemopt/geometry.py` | `build_stone` از خط ۶۳۹ | کد | SOURCE_CONFIRMED |
| E-049 | `run-app.bat` ماژول `gemopt.app` را اجرا می‌کند | `run-app.bat` | خط ۵ | اسکریپت | SOURCE_CONFIRMED |
| E-050 | workflow تست داخل درخت مخزن نیست | درخت | نبود `.github/` | مخزن | SOURCE_CONFIRMED |

ردیف نتیجه pytest در [`12-testing-validation.md`](../12-testing-validation.md) با شناسه جدا ثبت می‌شود تا وضعیت «تست موجود است» با «تست در این محیط پاس شد» قاطی نشود.
