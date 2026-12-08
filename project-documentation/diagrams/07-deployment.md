# Deployment

محیط توسعه و محیط کارگاه در کد جدا نشده‌اند. تفاوت عملی فقط حضور 3ds Max و سیستم‌عامل است. `run-app.bat` مخصوص Windows است. خود Python روی سیستم‌های دیگر هم import می‌شود. کشف رجیستری Max فقط روی Windows معنی دارد.

```mermaid
flowchart TB
  subgraph win["Windows کارگاه"]
    bat["run-app.bat"]
    py["Python 3.10+ و requirements.txt"]
    max["3ds Max اختیاری"]
    bat --> py
    py --> max
  end
  subgraph dev["محیط توسعه"]
    pytest["python -m pytest tests"]
  end
```
