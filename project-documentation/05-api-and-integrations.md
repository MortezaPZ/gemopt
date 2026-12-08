# قراردادها و یکپارچه‌سازی

نسخه هدف endpoint شبکه‌ای، OpenAPI، AsyncAPI، webhook و SDK جدا ندارد. قراردادهای قابل اتکا همین‌ها هستند: زیرفرمان CLI، فایل `.gem` نسخه ۱، sidecar JSON، OBJ، CSV، و MaxScript.

## CLI

برنامه: `gemopt` یا `python -m gemopt`. زیرفرمان اجباری است. پیام‌های فارسی با تلاش برای `reconfigure(encoding="utf-8")` روی stdout نوشته می‌شوند.

### آرگومان‌های مشترک `_add_common`

روی `render`، `optimise` و `score`.

| آرگومان | پیش‌فرض | معنی |
| --- | --- | --- |
| `--material` | `glass` | یکی از `glass`، `lead_crystal`، `diamond`، `cubic_zirconia`، یا یک عدد به‌عنوان `n_d` سفارشی با پاشندگی ۰ مگر اینکه ماده شناخته‌شده باشد |
| `--ior` | تهی | جایگزینی `n_d` |
| `--dispersion` | تهی | جایگزینی پاشندگی |
| `--view` | `crown` | `crown` یا `pavilion` |
| `--scope` | `hearts` | `hearts` یا `idealscope` |
| `--ies` | تهی | مسیر فایل LM-63 به‌جای scope نواری |
| `--resolution` | 192 | ضلع تصویر |
| `--samples` | 1 | نمونه در پیکسل |

### `template`

`-o/--output` پیش‌فرض `parameters.xlsx`. برگه را می‌نویسد و مسیر نهایی را چاپ می‌کند.

### `render`

| آرگومان | پیش‌فرض |
| --- | --- |
| `--params` | تهی، یعنی `STANDARD_BRILLIANT` |
| `--facets` | تهی |
| `--dispersion-render` | خاموش |
| `-o/--output` | `stone.png` |

اگر `validate` خطا بدهد وضعیت ۱ و هیچ تصویری نیست. در موفقیت، درصد بازگشت نور و نشت و عددهای `derived()` چاپ می‌شوند.

### `optimise` / `optimize`

| آرگومان | پیش‌فرض | اثر |
| --- | --- | --- |
| `--both-views` | خاموش | `view=both` |
| `--space` | تهی | برگه پارامتر |
| `--target` | تهی | عکس. بدون آن هدف، رندر الماس استاندارد است |
| `--evaluations` | 400 | سقف ارزیابی هر جستجو |
| `--facets` | 8 | `n_base` |
| `--facet-sweep` | تهی | یک جستجوی جدا برای هر N، و انتخاب بهترین امتیاز |
| `--seed` | 0 | |
| `--backend` | `auto` | `auto` همیشه به `de` حل می‌شود. `optuna` نیاز به بسته اختیاری دارد |
| `--scale` | 6.5 | ضریب ضرب مختصات، نه قطر |
| `--weight-pattern` | تهی | |
| `--weight-return` | تهی | |
| `--weight-leakage` | تهی | |
| `-o/--outdir` | `results` | |

فایل‌ها: `trials.csv`، در حالت sweep همچنین `trials_<N>fold.csv`، `best.png` یا `best_<view>.png`، `baseline*.png`، `target*.png` اگر پیش‌نمایش هدف باشد، `best.gem`، `best.obj`، `best_vertices.csv`، `best.json`، `report.html`.

اثر جانبی: ساخت پوشه خروجی و نوشتن همین فایل‌ها. Max اجرا نمی‌شود.

اگر `--target` با `--both-views` همراه شود، برنامه هشدار می‌دهد که هر دو نما با همان یک عکس مقایسه می‌شوند و متوقف نمی‌شود.

### `export`

| آرگومان | پیش‌فرض |
| --- | --- |
| `--params` | تهی |
| `--facets` | تهی |
| `--scale` | 6.5 به‌عنوان ضریب شعاع |
| `--diameter` | تهی. اگر باشد `scale = diameter / 2` و `--scale` را نادیده می‌گیرد |
| `-o/--outdir` | `export` |

خروجی: `stone.gem`، `stone.obj`، `stone_vertices.csv`، و `stone.json` وقتی پارامتر به `write_gem` داده شده باشد.

### `score`

موضعی `stone` مسیر `.gem` یا `.obj`. `-o` پیش‌فرض `scored.png`. مش با بیشینه شعاع افقی به واحد نرمال می‌شود.

### `diagram`

`--facets` پیش‌فرض ۸، `-o` پیش‌فرض `gemstone_facets.png`، `--size` پیش‌فرض ۹۰۰، `--limit` پیش‌فرض ۰٫۰۴. اگر تقارن از حد بدتر باشد فرمان شکست می‌خورد. کنار PNG یک MaxScript هم‌نام نوشته می‌شود.

### `tomax`

موضعی `gem`. `-o` اختیاری. `--material` یکی از `vray` (پیش‌فرض)، `physical`، `none`. `--ies` اختیاری. `--batch-exe` مسیر اجرایی. وضعیت خروج ۱ اگر `MaxResult.ok` نباشد. اسکریپت build حتی در شکست هم ممکن است ساخته شده باشد و مسیرش چاپ می‌شود.

### `maxcheck`

`--batch-exe` اختیاری. موفقیت بدون کد خطا اگر batch یا `3dsmax.exe` پیدا شود. در غیر این صورت خروج ۱.

## قالب `.gem` نسخه ۱

نوشته `write_gem`. کدگذاری UTF-8.

```text
# gemopt stone v1
# coordinates in scene units, 5 decimals
scale <scale>
facets <تعداد چندضلعی>
verts <تعداد رأس>
ior <n>
rows <crown_rows> <pavilion_rows>
columns <n_base>
v <x> <y> <z>
f <group> <i1> <i2> ...
```

- ایندکس وجه از ۱ است.
- `ior` فقط اگر آرگومان داده شود.
- `rows` و `columns` فقط اگر `CutParams` داده شود. عدد تاج برابر `3 + extra_crown_rows` و پاویون برابر `2 + extra_pavilion_rows` است.
- `scale` در فایل ثبت می‌شود و مختصات از قبل ضرب شده‌اند.
- importer Max کلید `scale` را برای تغییر دوباره مختصات به کار نمی‌برد.

Sidecar هم‌نام با پسوند `.json`:

```json
{
  "parameters": {},
  "derived": {},
  "scale": 0.0,
  "metrics": {}
}
```

`metrics` فقط وقتی دیکشنری امتیاز به `write_gem` داده شود هست. CLI بهینه‌سازی این کار را می‌کند. پنجره sidecar را با پارامتر و `derived` و `scale` می‌سازد و امتیازها را در `result.json` جدا می‌نویسد.

## `result.json` پنجره

کلیدهای نوشته‌شده در `_worker`: `params`، `derived`، `score`، `of_achievable`، `stats`، `source_params`، `source_score`، `optical_match`، `mode`، `preview_kind`، `optics_kind`، `views`، `outdir`، `material`، `ior`، `diameter_mm`، `scale`، `decimals`، `flat_girdle`، `pointed_culet`، `table_locked`، `n_fold`، `source_fold`، `max_file`، `max_script`، `max_message`.

عددهای اعشاری با `round_floats` تا ۵ رقم گرد می‌شوند. `mode` برابر `preserve_form` است. `preview_kind` وقتی تعداد مبدأ و مقصد یکی باشد `optical_render` و در غیر این صورت `source_render_angular_remap` است. `optics_kind` برابر `destination_mesh_raytrace` است.

## OBJ و CSV

OBJ از `Mesh.to_obj` بعد از `scale`. CSV پنجره و CLI پایتون ستون‌های `vertex,x,y,z,rows` دارند و `utf-8-sig` هستند. CSV صادرشده از `export_stone.ms` ستون `rows` ندارد.

## یکپارچه‌سازی 3ds Max

قرارداد راه‌اندازی خودکار، globalهای داخل `*_build.ms` است:

- `gemFile`، `gemSaveMax`، `gemMaterial`، `gemName`، و در صورت وجود `gemIES`.
- سپس `fileIn` روی `maxscript/import_stone.ms`.

اگر اجرایی، batch نباشد، یک `*_auto.ms` موقت ساخته می‌شود که build را `fileIn` می‌کند و `quitMax #noPrompt` می‌زند. آرگومان‌ها: `-U MAXScript <runner> -q -silent`. فایل موقت در `finally` پاک می‌شود. `*_build.ms` می‌ماند.

کامنت بالای `import_stone.ms` هنوز شکل `-mxsString gemFile:"..."` را نشان می‌دهد. مسیر Python محصول از آن شکل استفاده نمی‌کند، چون کامنت `tomax.py` می‌گوید گیومه در اجرای بدون shell خراب می‌شود.

کد خروج Max اگر فایل مقصد وجود داشته باشد موفقیت حساب می‌شود. اگر Max برگردد و فایل نباشد، پیام شکست با دم log است.

## IES

`load_ies` بلوک کلیدواژه را تا خط `TILT=` می‌خواند. هر چیزی جز `TILT=NONE` با `NotImplementedError` رد می‌شود. جدول کاندلا روی صفحات افقی میانگین گرفته می‌شود تا نور دورانی‌متقارن شود. این میانگین برای چراغ نامتقارن اطلاعات افقی را حذف می‌کند.

## رویداد و صف

صف فقط بین فرایند UI و worker است و schema بیرونی ندارد. پیام‌ها تاپل هستند: `generation`، `polish`، `degraded`، `stopped`، `failed`، `source`، `status`، `done`.

## سازگاری

تغییر نام گروه فست در `geometry.py` material id را در Max عوض می‌کند، چون importer نام رشته‌ای را کلید می‌کند. تغییر تعداد رقم در `DECIMALS` همه نویسنده‌هایی را که از `fmt` و قالب `DECIMALS` استفاده می‌کنند با هم عوض می‌کند. چاپ `.2f` در CLI از این ثابت پیروی نمی‌کند.

شاخه `stone-pattern-map` قرارداد importer را گسترش داده است. آن گسترش در SHA هدف نیست و فایل `.gem` نسخه ۱ این سند را نباید با اسکریپت آن شاخه یکی فرض کرد، و برعکس.
