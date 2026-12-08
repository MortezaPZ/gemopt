# GUI search sequence

محدوده: یک کلیک «شروع بهینه‌سازی» وقتی عکس انتخاب شده است.  
شواهد: `_start`، `_prepare_job`، `_worker` در `gemopt/app.py` و `InverseProblem.score` در `gemopt/inverse.py`.

```mermaid
sequenceDiagram
  participant UI as App
  participant W as _worker
  participant S as InverseProblem
  participant G as build_stone
  participant M as gem_to_max

  UI->>W: Job
  W->>W: load_reference و bind_symmetry روی source_n
  loop هر نسل DE
    W->>S: score(CutParams مبدأ)
    S->>G: build_stone
    S-->>W: امتیاز ترکیبی
  end
  W->>W: transfer_cut به n_base خروجی
  W->>W: render_design طرح و نور
  W->>M: stone.gem
  M-->>W: MaxResult
  W-->>UI: done و result.json
```
