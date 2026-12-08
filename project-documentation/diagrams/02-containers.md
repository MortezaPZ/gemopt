# Containers

محدوده: یک رایانه. شواهد: `mp.get_context("spawn")` در `_start`، `ProcessPoolExecutor` در `_worker`، `subprocess.run` در `gem_to_max`.

```mermaid
flowchart TB
  ui["UI tkinter"]
  worker["_worker"]
  pool["ProcessPoolExecutor"]
  max["3ds Max"]

  ui -->|Queue و Event| worker
  worker -->|map _eval_one| pool
  worker -->|argv بدون shell| max
```
