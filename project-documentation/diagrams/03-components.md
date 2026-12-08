# Components

وابستگی از چپ به راست، فراخوانی. شواهد: importهای `app.py`، `cli.py`، `inverse.py`، `evaluate.py`.

```mermaid
flowchart LR
  app["app.py"]
  cli["cli.py"]
  inv["inverse.py"]
  design["design.py"]
  fold["fold.py"]
  geom["geometry.py"]
  opt["optics.py"]
  scope["scope.py"]
  ev["evaluate.py"]
  met["metrics.py"]
  search["optimize.py"]
  bridge["maxbridge.py / tomax.py"]

  app --> inv
  app --> design
  app --> bridge
  design --> fold
  design --> inv
  inv --> opt
  inv --> geom
  inv --> met
  cli --> search
  cli --> ev
  search --> ev
  ev --> scope
  ev --> met
  scope --> opt
  opt --> geom
```
