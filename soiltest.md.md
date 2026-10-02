Soil test values can be specified as payload parameter for service version 4.0:  

```json
{
    "name": "soiltest",
    "value": {
        "cokey": 26452138,
        "depth": [ 150,   300],
        "om":    [1.63,  0.46],
        "bd":    [  -1,  1.75],
        "sand":  [40.0,  30.0],
        "clay":  [20.1,  40.0],
        "silt":  [  -1,  30.0]
      }
 }
  ```

  - required: `"cokey"` and `"depth"` and one or both:  `"om"`, `"bd"`
  - `"depth"` is specified in mm. 
  - `"sand"` `"silt"` `"clay"' percentages are optional, -1 indicates missing
  - the `soiltest` will only applied for a run if the `soiltest` `cokey` matches the payload `cokey`
  - values are an array, one value of each depth, missing values as -1
  - if a row (e.g. `"bd"`) is missing, all values are assumed -1
  - if a value is -1, the `soils.sol` file values are used by the model. 