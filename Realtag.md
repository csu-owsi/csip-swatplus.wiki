The SWAT+ services are configured to use a specific version of the executable that has been tested. However, you can switch to a different version of executable to be used by providing the `"reltag"` (release tag) parameter.  

Example:

```json
  ...
  {
      "name": "reltag",
      "value": "61.0.2.60-odav"
  },
  ...
```

All available releases can be found at: https://github.com/odav/swatplus/releases

> __Use it at your own risk, the service may break because of potential changes in input and output files among different SWAT+ model version.__
