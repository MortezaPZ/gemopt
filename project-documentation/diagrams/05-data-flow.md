# Data flow

محدوده: خروجی پنجره. ضریب مقیاس فقط در نوشتن فایل اعمال می‌شود. جستجو روی شعاع ۱ است.  
شواهد: `scale = diameter_mm / 2` در `_worker`، `write_gem`.

```mermaid
flowchart TD
  photo["فایل تصویر"]
  params["بردار SearchSpace"]
  mesh1["مش مبدأ شعاع ۱"]
  mesh2["مش مقصد پس از transfer_cut"]
  png["PNG طرح و نور"]
  gem["stone.gem ضربدر scale"]
  json["result.json"]

  photo --> params
  params --> mesh1
  mesh1 --> png
  mesh1 --> mesh2
  mesh2 --> gem
  mesh2 --> json
  png --> json
```
