# Two scoring paths

دو تابع هدف هم‌زمان در محصول فعال‌اند و به هم وصل نیستند.  
شواهد: `_worker` به `InverseProblem`، `cmd_optimise` به `optimise` → `evaluate`.

```mermaid
flowchart TB
  gui["پنجره"]
  cli["gemopt optimise"]
  inv["InverseProblem<br/>پروفایل NNLS و PSF و بازگشت نور"]
  ev["evaluate<br/>ScoreWeights روی scope"]
  gui --> inv
  cli --> ev
```
