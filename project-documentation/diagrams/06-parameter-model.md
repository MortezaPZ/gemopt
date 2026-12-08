# Parameter model

رابطه منطقی پارامترها. پایگاه داده وجود ندارد.  
شواهد: dataclass `CutParams` و `DEFAULT_SPACE`.

```mermaid
flowchart TB
  cut["CutParams"]
  cut --> sym["n_base, girdle_multiple, crown_twist"]
  cut --> crown["table, crown_angle, star_length, upper_girdle_length, extra_crown_rows, crown_outer_angle, star_row, upper_girdle_row"]
  cut --> pav["pavilion_angle, lower_girdle_length, extra_pavilion_rows, pavilion_outer_angle, lower_girdle_row, culet"]
  cut --> girdle["flat_girdle, girdle_thick_main, girdle_thick_half"]
  cut --> mesh["Mesh vertices + polygons + facet_group"]
```
