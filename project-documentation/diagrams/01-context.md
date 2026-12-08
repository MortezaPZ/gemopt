# Context

محدوده: `gemopt` نسخه هدف `6087bd6179bd90595bbec98040dcdf4155bf6fb9`.  
جهت پیکان: از کنشگر یا سیستم فراخواننده به مقصد.  
شواهد: `gemopt/app.py`، `gemopt/tomax.py`، نبود سوکت یا کلاینت HTTP در بسته.

```mermaid
flowchart LR
  operator["اپراتور"]
  gemopt["gemopt"]
  max["3ds Max اختیاری"]
  disk["دیسک محلی"]

  operator -->|ورودی فرم یا CLI| gemopt
  gemopt -->|png json gem obj ms| disk
  gemopt -->|اجرای اجرایی Max| max
  max -->|فایل max| disk
```
