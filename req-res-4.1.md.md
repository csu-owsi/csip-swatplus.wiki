# SWAT+ CSIP Model Service JSON Request/Response

Olaf David, Jack Carlson, Frank Geter

Colorado State University

This document describes the JSON request/response for the SWAT+ model service, which converts/ translates as necessary to provision data to input files required by the SWAT+ model and returns selected outputs. The JSON request contains:

(1) the field boundary of the farm field to be assessed,

(2) the simulation time,

(3) a management operation sequence object containing one or more management objects representing a 16+ year cropping sequence from calendar year 2008 to the latest crop year having USDA-mNASS Crop Data Layer coverage.

The management operation object contains a series of events representing the farming operations during the cropping sequence. Operation and crop identifiers, as well as name and other associated data, come from the NRCS Conservation Resources Land Management Operations Database (CR\_LMOD). This database, actively maintained by NRCS state and regional agronomists, contains 160+ crops, 450+ farming operations, and 25,000+ management templates across 75 crop management zones. The Fieldprint Platform already uses CR\_LMOD data as inputs to the WEPP (water) and WEPS (wind) soil erosion model services, and other services supporting various FtM sustainability metrics.

## Contents

- [General Service Workflow and Resources](#general-service-workflow-and-resources)
  - [Resources](#resources)
  - [Internal Services used:](#internal-services-used)
- [FPP SWAT+ Service 4.1](#fpp-swat-service-41)
  - [JSON Request Structure](#json-request-structure)
    - [Input Parameter](#input-parameter)
    - [Parameter “boundary”](#parameter-boundary)
    - [Parameter “simdates”](#parameter-simdates)
    - [Parameter “soil\_test” (optional)](#parameter-soil_test-optional)
    - [Parameter “depth” (optional)](#parameter-depth-optional)
    - [Parameter “tiledrain” (optional)](#parameter-tiledrain-optional)
    - [Parameter “management”](#parameter-management)
  - [JSON Response](#json-response)
    - [General Response Structure](#general-response-structure)
  - [Complete Request/Response Example](#complete-requestresponse-example)
- [D\_swatplus Domain Database (MSSQL)](#d_swatplus-domain-database-mssql)
  - [d\_cr2sp\_crops Domain Table](#d_cr2sp_crops-domain-table)
  - [d\_cr2sp\_ops Domain Table](#d_cr2sp_ops-domain-table)

## General Service Workflow and Resources

The main FPP SWAT+ services within the workflow is version 4.1. It internally utilizes version 4.0 as a point service. Furthermore, other CSIP services are used for soils, climate, and management data access. Databases that are integrated into the workflow are SDM 2024 (soils), CR\_LMOD 5.0 (managements and operations), Gridmet, and custom databases for representing LRR/MLRA geometries.

<img width="1200" height="659" alt="image3" src="https://github.com/user-attachments/assets/fd6a140d-b5e6-4cad-a1b7-54ae92cfa32d" />

*‘csip-swatplus’ services  4.1 and 4.0 workflow*

1. The FPP sends a JSON Request as explained in this document with the (1) field boundary, (2) the time to simulate, (3) and the management to the csip-swatplus 4.1 service.
1. The 4.1 service extracts the inputs, then computes the centroid, selects the (calibrated) parameter set to select for this location.
1. Next, it calls the csip-soils service to find all major soil components within the field.
1. The service now runs the csip-swatplus 4.0 service for each soil component in parallel, it:
   1. extracts the parameter (location, soil cokey, etc.),
   1. fetches the (calibrated) parameter set to select for this location,
   1. creates location and temporal specific model inputs:
      1. Soils parameter inputs for the location, from SDM 2024 soil service
      1. Climate inputs from Gridmet climate service for the location and simulation time
      1. Management operation sequence for the simulation time from CR\_LMOD domain table and SWAT+ mapping
   1. populates model parameter and files
   1. executes the SWAT+ model
      1. fetch the release from GitHub by release tag
      1. Unpack and run in workspace
   1. Check for valid outputs and extract the model results
   1. Normalize the output to the reporting depth
   1. Return the model results
1. The 4.1 service will compute a weighted average for all 4.0 outputs based on each soil component’s size within the field
1. It will report the results in the JSON payload to FPP.

The SWAT+ model executable is hosted on a public repository on GitHub and is embedded into the service.

### Resources

- SWAT+ Service URL: [http://csip.engr.colostate.edu:8088/csip-swatplus/m/swatplus/4.1](http://csip.engr.colostate.edu:8088/csip-swatplus/m/swatplus/4.1)
- GitHub SWAT+ Repository: [https://github.com/swat-model/swatplus](https://github.com/swat-model/swatplus)
- SWAT+ CSIP service  repository: [https://alm.engr.colostate.edu/cb/hg/csip-swatplus](https://alm.engr.colostate.edu/cb/hg/csip-swatplus)
- Gridmet ..
- SDM ..
- CR\_LMOD ...

### Internal Services used:

Fppsoilparam

Climate

Soils

DEM slope/steepness

## FPP SWAT+ Service 4.1

The FPP SWAT+ service call is deployed as a CSIP service at CSU. An example payload can be obtained using a HTTP/GET call against the service endpoint.

The service endpoint is:

```
http://csip.engr.colostate.edu:8088/csip-swatplus/m/swatplus/4.1
```

The following sections describe the input parameter structure and the result output of this service.

### JSON Request Structure

#### Input Parameter

All parameters have to be provided in JSON with `name` and `value` as shown below. Each parameter is a JSON object within the `parameter` array of the request. This follows the CSIP convention.

```json
"parameter" : [
   {
      "name": "<Name_1>",
      "value": <Value_1>
   },
   {
      "name": "<Name_2>",
      "value": <Value_2>
   },
    ...
]
```

The following sections describe the SWAT+ FTM request parameter in detail.

#### Parameter `boundary`

- **Name:** `boundary`
- **Description:** The field boundary to simulate.
- **Type:** A GeoJSON Polygon or MultiPolygon geometry
- **Unit:**
- **Range:** Only a GeoJSON type `Polygon` or `MultiPolygon` is allowed, no other types. The centroid of the field must be in CONUS.
- **Required:** yes
- **Default:**
- **Example:**

  ```json
  {
     "name": "boundary",
     "value": {
       "type": "Polygon",
       "coordinates": [
         [
           [
             -93.7814400674011,
             42.0112929973334
           ],
           [
             -93.77674083721,
             42.01133285564
           ],
           [
             -93.77674083721,
             42.0090449483996
           ],
           [
             -93.7814400674011,
             42.0090608922885
           ],
           [
             -93.7814400674011,
             42.0112929973334
           ]
         ]
       ]
     }
   }
  ```

- **Note:**

  - The parameter value is the `geometry` part of a GeoJSON feature, containing the `type` and `coordinates` fields.
  - All coordinates use longitude and latitude in the WGS84 projection. The coordinates are in “x,y” order, which is “longitude, latitude”.
  - If the `boundary` parameter is missing the service will error out.

#### Parameter `simdates`

- **Name:** `simdates`
- **Description:** The period of the simulation with start and end date.
- **Type:** string array of two dates in ISO 8601 format as “YYYY-MM-DD”.
- **Unit:**
- **Range:** “1979-01-01”  …  “2026-12-31”
- **Required:** yes
- **Default:** -
- **Example:**

  ```json
  {
    "name": "simdates",
    "value": ["1985-10-01", "2024-07-15"]
  }
  ```

- **Notes:**

  - The service uses Gridmet 4K Conus data for weather forcings.
  - Gridmet data is always current until two days ago. Beyond that date, the climate data is projected until the end of 2025 as a max.
  - The service will create a complete management sequence  from start until end date as model input
  - The model will run from start date until end date in daily mode and produce output in that period.
  - The service will error out if the provided date values are not in range, are invalid, or specify an invalid period.

#### Parameter `soil_test` (optional)

- **Name:** `soiltest`
- **Description:** Soil test information overwriting SDM derived values.
- **Type:** JSON
- **Unit:** -
- **Range:** -
- **Required:** no
- **Default:** -
- **Example:**

  ```json
  {
    "name": "soiltest",
    "value: [{
      "cokey": 26452138,
      "depth": [150, 300],
      "om":    [1.6, 0.4],
      "bd":    [-1,  1.6],
      "sand":  [40,  30.0],
      "clay":  [20,  40.0],
      "silt":  [-1,  30.0]
     }]
  }
  ```

- **Opt and Req Fields:**
  - `cokey`: Soil component key (number, required)
  - `depth`: Sample depth in \[mm\] (number array, required)
  - `om`: Organic matter (number array, om or bd are required)
  - `bd`: Bulk density (number array, om or bd are required)
  - `sand`: % sand  (number array, optional)
  - `clay`: % clay (number array, optional)
  - `silt`: % silt (number array, optional)
- **Notes:**

  - The `soiltest` element contains an array of individual soil tests for different soil components. Elements of this array must have different cokey values.
  - The soil test may contain values for organic matter (`om`), bulk density (`bd`), sand percentage (`sand`), clay percentage (`clay`), and/or silt percentage (`silt`). Each of those is an array, the index being associated with the `depth`.
  - A single soil test is associated with a soil component key.   If testing involves more than one sample per soil component in the field, we also assume the caller resolves multiple samples to one soil test input per soil component.
  - The soil test may contain samples for more than one `depth`. In the example above, values are provided for 0 mm - 150 mm and 150 mm  - 300 mm.
  - A value of `-1` means no data.  If any `om` or `bd` value is `-1`, the SDM value will be used.
  - For `sand`, `silt`, `clay` a percentage for 2 out of 3 sample values must be specified, the 3rd value may get computed. SDM values are used if data is missing in `soil_test`. Either test values are used or SDM values from the `soils.sol` file.
  - The service expects the `soiltest` JSON to have `om` values and not SOC values. SOC values are derived as 58% of `om` values.

#### Parameter `depth` (optional)

- **Name:** `depth`
- **Description:** The depth parameter specifies the soil depth in mm at which the SOC values are being reported.
- **Type:** number
- **Unit:** mm
- **Range:** 0 … maximum soil depth
- **Required:** no
- **Default:** 300, if not provided
- **Example:**

  ```json
  {
    "name": "depth",
    "value": 350
  }
  ```

- **Note:**

  - The service will error out if the provided value is not in range.
  - The depth value is constrained by the depth of the last layer. The effective depth will be the bigger of the two, the passed depth value or the last layer’s depth.

#### Parameter `tiledrain` (optional)

- **Name:** `tiledrain`
- **Description:** The tile drainage parameter set name if tile drainage is used in the field.
- **Type:** string
- **Unit:** -
- **Range:**

  - `null`
  - `"mw24_1000"`

- **Required:** no
- **Default:** “null”
- **Example:**

  ```json
  {
    "name": "tiledrain",
    "value": "mw24_1000"
  }
  ```

- **Note:**

  - The service will error out if the provided value is not a valid name for a tile drainage parameter set.

#### Parameter `management`

- **Name:** `management`
- **Description:** The sequence of management or a single management.
- **Type:** JSON
- **Required:** yes
- **Example:**

  ```json
  {
    "name": "management",
    "value": [
         // list of single managements
     ]
  }
  ```

- **Or:**

  ```json
  {
    "name": "management",
    "value": {
         // single management
     }
  }
  ```

- **Notes:**

  - “management” can be an json array or a single object (if just one sequence)
  - The service will error out if the provided date values are not in range, are invalid, or specify an invalid period.

##### Management structure

- **Description:** The sequence of operation events for a single management
- **Type:** JSON
- **Opt and Req Fields:**
  - `name`: The management name as string. (optional)
  - `until_end_of`: The year that this management applies until, starting at the beginning of the simulation. If specified, the year must be within the simulation dates. (optional)
  - `events`: The array of events of this management, See next section for detailed description of the events. (required)
- **Example:**

  ```json
  {
    "name": "Corn CT",
    "until_end_of": 2007,
    "events": [
         // event list
    ]
  }
  ```

- **Notes:**

  - The service will error out if the provided date values are not in range, are invalid, or specify an invalid period.

##### Management `events`

All management events follow a defined structure and have required fields as shown in the table below.

- **Description:** Common operation event information
- **Req. Fields:** Those fields are required for all operation events.
  - `date`: The date (ISO 8601 date format) of the event, with the year being absolute or a relative offset to the simulation start year in `simdates` (see below for more information)
  - `type`: The operation type, string, starting with `op-`, e.g. `op-tillage`<br>The operation type should be lowercase, the type can have the `-` or an `_` in its name as a separator. Therefore, `op-tillage` and `op_tillage` are both valid operation types.
  - `name`: The operation name/description, string
  - `op_id`: The operation id in CR\_LMOD, decimal number
- **Example:**

  ```json
  {
    "date": "0000-05-05",
    "name": "Planter, double disk opnr",
    "type": "op-plant",
    "op_id": 22922,
     ...
  }

  - or -

  {
    "date": "2020-04-15",
    "name": "Planter, double disk opnr",
    "type": "op-plant",
    "op_id": 22922,
     ...
  }
  ```

- **Notes:**

  - The service will error out if the provided event values are not in range, are invalid, or specify an invalid period.
  - Specific events must always have the 4 fields, other fields might be required based on the operation type

Event dates (`"date"`) can be provided with **absolute** or **relative years** for a given management. They cannot be mixed within a single management, but multiple managements in a payload can have different year representation. The first event in a management defines if the entire event sequence is either absolute or relative.

**Absolute**

The year specified in a date is a valid year that can be directly used. An example is `"2016-05-01"`. The absolute date **must** be within the simulation dates `'simdates'`.

**Relative**

The year specified in a date is relative to the simulation start date. An example is `"0000-05-01"`. Here, the year `"0000"` is not a valid year on its own. With a start year of 2012 provided in `simdates` (e.g. `["2012-01-01", "2023-12-31"]`), the service will adjust the event date internally to  `"2012-05-01"`. Therefore the relative year can be seen as a year offset. It should start with `"0000"` for the first event in the first year.

Relative years in dates can be used for specifying management rotations over the period of the simulation or until a certain year (`until_end_of`) within that simulation period.

For example, if a management has 10 relative events for a 2 year rotation specified at `"0000-04-01", "0000-05-15", "0000-05-16", "0000-10-15", "0001-04-01", "0001-04-15", "0001-05-15", "0001-05-16", "0001-10-15", "0001-12-01",` and the simulation period (simdates) starts in year 2005, those events will be adjusted to  `"2005-04-01", "2005-05-15", "2005-05-16", "2005-10-15", "2006-04-01", "2006-04-15", "2006-05-15", "2006-05-16", "2006-10-15", "2006-12-01".` Furthermore, if the management contains an `until_end_of` year, the two year rotation will be repeated until that year with the dates adjusted accordingly.  If `until_end_of` is not present, the end of the simulation period as provided in `simdates` is used.

##### Event `op-plant`

- **Event Type Name:** `op-plant`
- **Description:** Describes a planting operation.
- **Add. Fields:**
  - `crop_id`: The crop to plant (CR\_LMOD id), (required)
  - `crop_name`: The crop name, (optional)
  - `irr`: Indicator if the crop gets irrigated, must be  `true` or `false`, (optional, defaults to `false` if missing). It will draw from the annual available water for irrigation as specified in `op-irrigation-allocation` operation. If present, the model will start irrigating at planting date and will stop irrigating 14 days before harvest. It will use ‘sprinkler\_med’ irrigation with 1.5 inches applied at each irrigation. The total annual irrigation amount will be capped by the value in `op-irrigation-allocation`.
- **Example:**

  ```json
  {
    "date": "0000-05-05",
    "name": "Planter, double disk opnr",
    "type": "op-plant",
    "op_id": 22922,
    "crop_id": 763,
    "crop_name": "Corn, grain, seed"
  }
  ```

- **Notes:**

  - The service will error out if the provided date values are not in range, are invalid, or specify an invalid period.
  - If the operation has the `irr` field set to `true` but there is no `op-irrigation-allocation` event for the same year, the service will fail with an error.

##### Event `op-harvest`

- **Event Type Name:** `op-harvest`
- **Description:** Describes a harvesting operation. The CR\_LMOD operation record might lead to the generate of a subsequent kill operation
- **Add. Fields:**
  - `crop_id`: The crop to harvest (CR\_LMOD id), (required)
  - `crop_name`: The crop name. (optional)
- **Example:**

  ```json
  {
     "date": "0000-10-07",
     "name": "Harvest, killing crop 50pct standing..",
     "type": "op-harvest",
     "op_id": 22822,
     "crop_id": 763
  }
  ```

- **Notes:**

  - The service will error out if the provided date values are not in range, are invalid, or specify an invalid period.

##### Event `op-amendment-fertilizer`

- **Event Type Name:** `op-amendment-fertilizer`
- **Description:** Describes a fertilizer application operation.
- **Add. Fields:**
  - `min_n_lbs_ac`: Mineralized nitrogen amount applied in lbs/ac
  - `min_p_lbs_ac`: Mineralized phosphorus amount applied in lbs/ac
- **Synthetic Fertilizer Example:**

  ```json
  {
    "date": "0000-06-02",
    "name": "Fert applic. surface broadcast",
    "type": "op-amendment-fertilizer",
    "op_id": 22693,
    "min_n_lbs_ac": 125,
    "min_p_lbs_ac": 0,
    "nh4_fraction": 1.0
  }
  ```

- **Notes:**

  - The service will error out if the provided date values are not in range, are invalid, or specify an invalid period

##### Event `op-amendment-orgmatter`

- **Event Type Name:** `op-amendment-orgmatter`
- **Description:** Describes an application operation of organic matter (e.g. manure).
- **Add. Fields:**
  - `om_name`: Organic matter applied; currently constrained to FtM manures. Valid inputs values for `om_name` are the FtM short names below:
    - `mw_bf_lq` - Midwest\_Beef\_Liquid
    - `mw_bf_sl` - Midwest\_Beef\_Slurry
    - `mw_bf_ss` - Midwest\_Beef\_Semi-Solid
    - `mw_bf_sd` - Midwest\_Beef\_Solid
    - `mw_da_lq` - Midwest\_Dairy\_Liquid
    - `mw_da_sl` - Midwest\_Dairy\_Slurry
    - `mw_da_ss` - Midwest\_Dairy\_Semi-Solid
    - `mw_da_sd` - Midwest\_Dairy\_Solid
    - `mw_po_lq` - Midwest\_Poultry\_Liquid
    - `mw_po_sl` - Midwest\_Poultry\_Slurry
    - `mw_po_ss` - Midwest\_Poultry\_Semi-Solid
    - `mw_po_sd` - Midwest\_Poultry\_Solid
    - `mw_sw_lq` - Midwest\_Swine\_Liquid
    - `mw_sw_sl` - Midwest\_Swine\_Slurry
    - `mw_sw_ss` - Midwest\_Swine\_Semi-Solid
    - `mw_sw_sd` - Midwest\_Swine\_Solid
    - `ne_bf_lq` - Northeast\_Beef\_Liquid
    - `ne_bf_sl` - Northeast\_Beef\_Slurry
    - `ne_bf_ss` - Northeast\_Beef\_Semi-Solid
    - `ne_bf_sd` - Northeast\_Beef\_Solid
    - `ne_da_lq` - Northeast\_Dairy\_Liquid
    - `ne_da_sl` - Northeast\_Dairy\_Slurry
    - `ne_da_ss` - Northeast\_Dairy\_Semi-Solid
    - `ne_da_sd` - Northeast\_Dairy\_Solid
    - `ne_po_lq` - Northeast\_Poultry\_Liquid
    - `ne_po_sl` - Northeast\_Poultry\_Slurry
    - `ne_po_ss` - Northeast\_Poultry\_Semi-Solid
    - `ne_po_sd` - Northeast\_Poultry\_Solid
    - `ne_sw_lq` - Northeast\_Swine\_Liquid
    - `ne_sw_sl` - Northeast\_Swine\_Slurry
    - `ne_sw_ss` - Northeast\_Swine\_Semi-Solid
    - `ne_sw_sd` - Northeast\_Swine\_Solid
    - `np_bf_lq` - Northern Plains\_Beef\_Liquid
    - `np_bf_sl` - Northern Plains\_Beef\_Slurry
    - `np_bf_ss` - Northern Plains\_Beef\_Semi-Solid
    - `np_bf_sd` - Northern Plains\_Beef\_Solid
    - `np_da_lq` - Northern Plains\_Dairy\_Liquid
    - `np_da_sl` - Northern Plains\_Dairy\_Slurry
    - `np_da_ss` - Northern Plains\_Dairy\_Semi-Solid
    - `np_da_sd` - Northern Plains\_Dairy\_Solid
    - `np_po_lq` - Northern Plains\_Poultry\_Liquid
    - `np_po_sl` - Northern Plains\_Poultry\_Slurry
    - `np_po_ss` - Northern Plains\_Poultry\_Semi-Solid
    - `np_po_sd` - Northern Plains\_Poultry\_Solid
    - `np_sw_lq` - Northern Plains\_Swine\_Liquid
    - `np_sw_sl` - Northern Plains\_Swine\_Slurry
    - `np_sw_ss` - Northern Plains\_Swine\_Semi-Solid
    - `np_sw_sd` - Northern Plains\_Swine\_Solid
    - `nw_bf_lq` - Pacific Northwest\_Beef\_Liquid
    - `nw_bf_sl` - Pacific Northwest\_Beef\_Slurry
    - `nw_bf_ss` - Pacific Northwest\_Beef\_Semi-Solid
    - `nw_bf_sd` - Pacific Northwest\_Beef\_Solid
    - `nw_da_lq` - Pacific Northwest\_Dairy\_Liquid
    - `nw_da_sl` - Pacific Northwest\_Dairy\_Slurry
    - `nw_da_ss` - Pacific Northwest\_Dairy\_Semi-Solid
    - `nw_da_sd` - Pacific Northwest\_Dairy\_Solid
    - `nw_po_lq` - Pacific Northwest\_Poultry\_Liquid
    - `nw_po_sl` - Pacific Northwest\_Poultry\_Slurry
    - `nw_po_ss` - Pacific Northwest\_Poultry\_Semi-Solid
    - `nw_po_sd` - Pacific Northwest\_Poultry\_Solid
    - `nw_sw_lq` - Pacific Northwest\_Swine\_Liquid
    - `nw_sw_sl` - Pacific Northwest\_Swine\_Slurry
    - `nw_sw_ss` - Pacific Northwest\_Swine\_Semi-Solid
    - `nw_sw_sd` - Pacific Northwest\_Swine\_Solid
    - `se_bf_lq` - Southeast\_Beef\_Liquid
    - `se_bf_sl` - Southeast\_Beef\_Slurry
    - `se_bf_ss` - Southeast\_Beef\_Semi-Solid
    - `se_bf_sd` - Southeast\_Beef\_Solid
    - `se_da_lq` - Southeast\_Dairy\_Liquid
    - `se_da_sl` - Southeast\_Dairy\_Slurry
    - `se_da_ss` - Southeast\_Dairy\_Semi-Solid
    - `se_da_sd` - Southeast\_Dairy\_Solid
    - `se_po_lq` - Southeast\_Poultry\_Liquid
    - `se_po_sl` - Southeast\_Poultry\_Slurry
    - `se_po_ss` - Southeast\_Poultry\_Semi-Solid
    - `se_po_sd` - Southeast\_Poultry\_Solid
    - `se_sw_lq` - Southeast\_Swine\_Liquid
    - `se_sw_sl` - Southeast\_Swine\_Slurry
    - `se_sw_ss` - Southeast\_Swine\_Semi-Solid
    - `se_sw_sd` - Southeast\_Swine\_Solid
    - `sp_bf_lq` - Southern Plains\_Beef\_Liquid
    - `sp_bf_sl` - Southern Plains\_Beef\_Slurry
    - `sp_bf_ss` - Southern Plains\_Beef\_Semi-Solid
    - `sp_bf_sd` - Southern Plains\_Beef\_Solid
    - `sp_da_lq` - Southern Plains\_Dairy\_Liquid
    - `sp_da_sl` - Southern Plains\_Dairy\_Slurry
    - `sp_da_ss` - Southern Plains\_Dairy\_Semi-Solid
    - `sp_da_sd` - Southern Plains\_Dairy\_Solid
    - `sp_po_lq` - Southern Plains\_Poultry\_Liquid
    - `sp_po_sl` - Southern Plains\_Poultry\_Slurry
    - `sp_po_ss` - Southern Plains\_Poultry\_Semi-Solid
    - `sp_po_sd` - Southern Plains\_Poultry\_Solid
    - `sp_sw_lq` - Southern Plains\_Swine\_Liquid
    - `sp_sw_sl` - Southern Plains\_Swine\_Slurry
    - `sp_sw_ss` - Southern Plains\_Swine\_Semi-Solid
    - `sp_sw_sd` - Southern Plains\_Swine\_Solid
    - `sw_bf_lq` - Southwest\_Beef\_Liquid
    - `sw_bf_sl` - Southwest\_Beef\_Slurry
    - `sw_bf_ss` - Southwest\_Beef\_Semi-Solid
    - `sw_bf_sd` - Southwest\_Beef\_Solid
    - `sw_da_lq` - Southwest\_Dairy\_Liquid
    - `sw_da_sl` - Southwest\_Dairy\_Slurry
    - `sw_da_ss` - Southwest\_Dairy\_Semi-Solid
    - `sw_da_sd` - Southwest\_Dairy\_Solid
    - `sw_po_lq` - Southwest\_Poultry\_Liquid
    - `sw_po_sl` - Southwest\_Poultry\_Slurry
    - `sw_po_ss` - Southwest\_Poultry\_Semi-Solid
    - `sw_po_sd` - Southwest\_Poultry\_Solid
    - `sw_sw_lq` - Southwest\_Swine\_Liquid
    - `sw_sw_sl` - Southwest\_Swine\_Slurry
    - `sw_sw_ss` - Southwest\_Swine\_Semi-Solid
    - `sw_sw_sd` - Southwest\_Swine\_Solid
  - `om_amt_ac`: Amount of fertilizer product applied per acre, the amount is in
    - gallons/acre if liquid (`*_lq`) or slurry manure (`*_sl`), or
    - pounds/acre if semi-solid (`*_ss`) or solid manure (`*_sd`)
- **Synthetic Fertilizer Examples:**

  ```json
  {
    "date": "0000-06-02",
    "name": "Manure spreader, slurry",
    "type": "op-amendment-orgmatter",
    "op_id": 22711,
    "om_name": "sw_da_sl",
    "om_amt_ac": 8500
  }

  {
    "date": "0001-06-08",
    "name": "Manure spreader, solid and semi-solid",
    "type": "op-amendment-orgmatter",
    "op_id": 22712,
    "om_name": "sw_da_sd",
    "om_amt_ac": 10360
  }
  ```

- **Notes:**

  - The service will error out if the provided date values are not in range, are invalid, or specify an invalid period

##### Event `op-amendment-pesticide`

- **Event Type:** `op-amendment-pesticide`
- **Description:** Describes pesticide application.
- **Add Fields:**
  - `crop_id`: The crop being killed after pesticide application (optional)
  - `crop_name`: The crop name (optional)
- **Example:**

  ```json
  {
    "date": "0000-05-03",
    "name": "Sprayer, kill cover in growing crop",
    "type": "op-amendment-pesticide",
    "op_id": 22719,
    "crop_id": 768,
    "crop_name": "Cover crop, annual, legume"
  }
  ```

- **Notes:**

  - If the domain table indicates that the op kills the crop. The a kill event is generated for the crop specified with `crop_id`
  - The service will error out if the provided date values are not in range, are invalid, or specify an invalid period.

##### Event `op-tillage`

- **Event Type:** `op-tillage`
- **Description:** Describes a tillage operation.
- **Add Fields:**
  - `crop_id`: The crop being killed after tilling, required if the operation’s ‘kill\_crop’ flag is set to true. Otherwise it is ignored.
  - `crop_name`: The crop name. (optional)
- **Example:**

  ```json
  {
    "date": "0000-05-03",
    "name": "Cultivator, field 6-12 in sweeps",
    "type": "op-tillage",
    "op_id": 22959,
    "crop_id": 763
  }
  ```

- **Notes:**

  - The service will error out if the provided date values are not in range, are invalid, or specify an invalid period.

##### Event `op-burn`

- **Event Type:** `op-burn`
- **Description:** Describes a burning operation.
- **Add Fields:**
  - `crop_id`: The crop being burned
  - `crop_name`: The crop name. (optional)
- **Example:**

  ```json
  {
    "date": "0000-05-03",
    "name": "Burn residue, high intensity",
    "type": "op-burn",
    "op_id": 22848,
    "crop_id": 763
  }
  ```

- **Notes:**

  - The service will error out if the provided date values are not in range, are invalid, or specify an invalid period.

##### Event `op-graze`

- **Event Type:** `op-graze`
- **Description:** Describes a grazing operation.
- **Add. Fields:**
  - `date`: Single date or date interval. If a date interval is provided (`<start>/<end>`), absolute or relative years can be specified but not mixed.
- **Example:**

  ```json
  {
    "date": "0000-05-03",
    "name": "Graze, stubble or residue 25 pct",
    "op_id": 22779,
    "type": "op-graze"
  }

  – or –

  {
    "date": "0000-05-03/0000-05-25",
    "name": "Graze, stubble or residue 25 pct",
    "type": "op-graze",
    "op_id": 22779
  }
  ```

- **Notes:**

  - The service will error out if the provided date values are not in range, are invalid, or specify an invalid period.
  - The examples above

##### Event `op-irrigation-allocation`

- **Event Type:** `op-irrigation-allocation`
- **Description:** Describes total annual water allocation available for irrigation.
- **Add. Fields:**
  - `irr_amt_year_in`: Total irrigation amount in inches for that year (required)
- **Example:**

  ```json
  {
     "date": "2022-01-01",
     "type": "op-irrigation-allocation",
     "irr_amt_year_in": 50,
     "name": "Annual water allocation"
  }
  ```

- **Notes:**

  - This is the available irrigation water for the year in inches
  - Only the date’s year is relevant.
  - The service will error out if the provided date values are not in range or invalid.

The `op-irrigation-allocation` event is needed once a year to describe the allocated amount of water available for irrigation for the entire year. Multiple `op-irrigation-allocation` events per year are not allowed. An `op-irrigation-allocation` event is required if a crop is irrigated. Here, the `op-irrigation-allocation` event must be present in the same year as the  `op-plant` when `irr` is `true`. If the crop is a winter crop or a perennial, there needs to be an  `op-irrigation-allocation` event for **each** calendar year during the cropping period until `op-harvest`. If no water allocation is provided, but the crop is irrigated, the service will fail with an error.

Example 1: Irrigated summer crop

```json
{
   "date": "2022-01-01",
   "type": "op-irrigation-allocation",
   "irr_amt_year_in": 50,
},
{
   "date": "2022-04-15",
   "type": "op-plant",
   "irr": true,
   ...
},
{
   "date": "2022-10-01",
   "type": "op-harvest",
   ...
},
```

- The crop is planted in April 2022 and harvested in October the same year.
- The water allocation for 2022 is 50 inches
- The planting operation specifies that the crop gets irrigated.

Example 2: Irrigated winter crop

```json
...
},
{
   "date": "2022-01-01",
   "type": "op-irrigation-allocation",
   "irr_amt_year_in": 30,
},
{
   "date": "2022-10-15",
   "type": "op-plant",
   "irr": true,
   ...
},
{
   "date": "2023-01-01",
   "type": "op-irrigation-allocation",
   "irr_amt_year_in": 20,
},
{
   "date": "2023-05-20",
   "type": "op-harvest",
   ...
},
```

- The crop gets planted in October 2022 and harvested in May 2023. It is a Winter crop.
- The October planting operation indicates that the crop is irrigated.
- Therefore, water allocation has to be specified for 2022 (30 inches) and 2023 (20 inches).

### JSON Response

The versions of the SWAT+ model service will return a result containing the farm field acreage modeled and simulated soil carbon stock (Mg/ac) at the end of the calendar year for each year in the assessment period (e.g. 2008-2023).

These versions will not return netCO2e values involving N2O emission offset and subtracting a blended baseline SOC from actual SOC for each practice change year in the assessment period.

#### General Response Structure

```json
{
  "parameter" : [
       ...
   ]

  "results" : [
      ...
  ]
}
```

##### Result `area`

- **Name:** `area`
- **Description:** The area of the field described by the `boundary` parameter
- **Type:** Number
- **Unit:** acres
- **Range:** 0 .. n
- **Example:**

  ```json
  {
    "name": "area",
    "value": 24.147,
    "unit": "ac",
    "description": "total field area."
  }
  ```

- **Notes:**

##### Result `years`

- **Name:** `years`
- **Description:** Output start and end year for
- **Type:** Array of 2  numbers.
- **Unit:** -
- **Range:** Valid years
- **Example:**

  ```json
  {
    [2000, 2024]
  }
  ```

- **Notes:**

##### Result `seq_c`

- **Name:** `seq_c`
- **Description:** Sequestered carbon at depth per year for all soil components. This is the area weighted average for each soil component.
- **Type:** Array of numbers.
- **Unit:** Mg/ha
- **Range:** 0 .. ?
- **Example:**

  ```json
  {
        "name": "seq_c",
        "value": [
          104.28558,
          100.27509,
          96.5914,
          92.76932,
          90.10707,
          87.60454,
          85.37104,
          82.30952,
          81.08245,
          79.82291,
          78.68022,
          78.14793,
          77.57133,
          76.26808,
          74.75298,
          73.72961,
          72.94495,
          72.19116,
          70.88999
        ],
        "unit": "Mg/ha",
        "description": "Sequestered carbon at depth per year for all soil components."
      }
  ```

- **Notes:**

##### Result `tot_c`

- **Name:** `tot_c`
- **Description:** Total carbon at depth per year for all soil components. This is the area weighted average for each soil component.
- **Type:** Array of numbers.
- **Unit:** Mg/ha
- **Range:** 0 .. ?
- **Example:**

  ```json
  {
        "name": "tot_c",
        "value": [
          108.94573,
          106.8586,
          103.13473,
          99.60537,
          97.24378,
          94.45443,
          92.63642,
          89.03573,
          89.45307,
          90.20882,
          89.32499,
          90.17454,
          90.86728,
          90.47399,
          89.6808,
          90.27235,
          89.8023,
          90.17127,
          88.57375
        ],
        "unit": "Mg/ha",
        "description": "Total carbon at depth per year for all soil components."
      },
  ```

- **Notes:**

##### Result `tot_perc_n`

- **Name:** `tot_perc_n`
- **Description:** Total nitrate leached from bottom of soil profile per year  for all soil components. This is the area weighted average for each soil component.
- **Type:** Array of numbers.
- **Unit:** kg/ha
- **Range:** positive
- **Example:**

  ```json
  {
    "name": "tot_perc_n",
    "value": [
      0,
      0,
      0,
      0,
      0,
      0,
      0,
      0,
      747.09785,
      535.58014,
      1451.85432,
      553.81639,
      0,
      0,
      0,
      1181.22796,
      3168.09643,
      325.37928,
      484.30777
     ],
    "unit": "kg/ha",
    "description": "Total nitrate leached from bottom of soil profile per year for all soil components."
  }
  ```

- **Notes:**

##### Result `av_perc_n`

- **Name:** `av_perc_n`
- **Description:** Average nitrate leached from bottom of soil profile per year for all soil components. This is the area weighted average for each soil component.
- **Type:** Array of numbers.
- **Unit:** kg/ha
- **Range:** Positive value
- **Example:**

  ```json
  {
    "name": "av_perc_n",
    "value": [
      0,
      0,
      0,
      0,
      0,
      0,
      0,
      0,
      2.04125,
      1.46734,
      3.97768,
      1.5173,
      0,
      0,
      0,
      3.23624,
      8.656,
      0.89145,
      1.32687
    ],
    "unit": "kg/ha",
    "description": "Average nitrate leached from bottom of soil profile per year for all soil components."
   }
  ```

- **Notes:**

##### Result `soilcomp`

- **Name:** `soilcomp`
- **Description:** All major soil components for the field as described by the boundary.
- **Type:** String array
- **Unit:**
- **Range:**
- **Example:**

  ```json
  {
    "name": "soilcomp",
    "value": [
      "[Nicollet,25230990,8.825]",
      "[Canisteo,25231094,5.185]",
      "[Webster,25231021,4.091]",
      "[Clarion,25230826,2.651]"
     ],
     "description": "soil components, [name, cokey, area in ac]"
  }
  ```

- **Notes:**

  - The soil components are listed ordered by acreage.
  - For each soil component it shows the name, the cokey, and the size in acres within the field.
  - The acreage sum of all soil components is **not** equal to the size of the field.

### Complete Request/Response Example

**Request:**

```json
{
  "metainfo": {
    "name": "SWAT+ model, edge of field, FTM API version, field boundary"
  },
  "parameter": [
    {
      "name": "boundary",
      "value": {
        "type": "Polygon",
        "coordinates": [
          [
            [
              -93.7814400674011,
              42.0112929973334
            ],
            [
              -93.77674083721,
              42.01133285564
            ],
            [
              -93.77674083721,
              42.0090449483996
            ],
            [
              -93.7814400674011,
              42.0090608922885
            ],
            [
              -93.7814400674011,
              42.0112929973334
            ]
          ]
        ]
      },
      "description": "field boundary,geojson 'Polygon' geometry, required."
    },
    {
      "name": "simdates",
      "value": ["2000-01-01", "2018-12-31"],
      "description": "Start/End date of the simulation, isodate, required."
    },
    {
      "name": "depth",
      "value": 300,
      "description": "requested SOC at depth in mm, optional, def=300"
    },
    {
      "name": "management",
      "description": "Universal JSON management, required.",
      "value": [
        {
          "name": "Corn CT",
          "until_end_of": 2007,
          "events": [
            {
              "date": "0000-05-01",
              "name": "Disk, tandem secondary",
              "type": "op-tillage",
              "op_id": 22975
            },
            {
              "date": "0000-05-03",
              "name": "Cultivator, field 6-12 in sweeps",
              "type": "op-tillage",
              "op_id": 22959
            },
            {
              "date": "0000-05-03",
              "name": "Fert applic. shank low disturb, 15 in spacing",
              "type": "op-amendment-fertilizer",
              "op_id": 22691,
              "min_n_lbs_ac": 70,
              "min_p_lbs_ac": 30
            },
            {
              "date": "0000-05-05",
              "name": "Planter, double disk opnr",
              "type": "op-plant",
              "op_id": 22922,
              "crop_id": 763,
              "crop_name": "Corn, grain, seed"
            },
            {
              "date": "0000-06-02",
              "name": "Fert applic. surface broadcast",
              "type": "op-amendment-fertilizer",
              "op_id": 22693,
              "min_n_lbs_ac": 125,
              "min_p_lbs_ac": 0
            },
            {
              "date": "0000-10-07",
              "name": "Harvest, killing crop 50pct standing stubble",
              "type": "op-harvest",
              "op_id": 22822,
              "crop_id": 763
            },
            {
              "date": "0000-10-09",
              "name": "Chisel, st. pt",
              "type": "op-tillage",
              "op_id": 23059
            }
          ]
        },
        {
          "name": "Corn NoTill",
          "events": [
            {
              "date": "0000-05-03",
              "name": "Fert applic. shank low disturb, 15 in spacing",
              "type": "op-amendment-fertilizer",
              "op_id": 22691,
              "min_n_lbs_ac": 70,
              "min_p_lbs_ac": 30
            },
            {
              "date": "0000-05-05",
              "name": "Planter, double disk opnr",
              "type": "op-plant",
              "op_id": 22922,
              "crop_id": 763,
              "crop_name": "Corn, grain, seed"
            },
            {
              "date": "0000-06-02",
              "name": "Fert applic. surface broadcast",
              "type": "op-amendment-fertilizer",
              "op_id": 22693,
              "min_n_lbs_ac": 125,
              "min_p_lbs_ac": 0
            },
            {
              "date": "0000-10-07",
              "name": "Harvest, killing crop 50pct standing stubble",
              "type": "op-harvest",
              "op_id": 22822,
              "crop_id": 763,
              "crop_name": "Corn, grain, seed"
            }
          ]
        }
      ]
    }
  ]
}
```

## D\_swatplus Domain Database (MSSQL)

The D\_swatplus domain database currently contains two tables as shown below, one to map crops in the FtM FPP JSON request to crops and associated inputs recognized by the SWAT+ model.  And the other to map operations in the FtM FPP JSON request to operations and associated references and data recognized by the SWAT+ model.  FtM FPP uses the NRCS CR\_LMOD JSON management object format and CR\_LMOD crop and operation data, thus it must be mapped and translated to identifiers and formats used by the SWAT+ model.

### d\_cr2sp\_crops Domain Table

Six record example data:

<img width="665" height="113" alt="image2" src="https://github.com/user-attachments/assets/2cca52d4-e753-4902-b226-7291be2c2bd4" />

Column definitions:

- `crop_id`: CR\_LMOD crop identifier

- `crop_name`: CR\_LMOD crop name

- `crop_yield_unit`: CR\_LMOD crop yield units (units in request payload to swatplus service)

- `sp_crop_id`: SWAT+ crop identifier, reference to crop identifier (name) in plants.plt input parameter file

- `sp_harv_typ`: reference to SWAT+ harvest type in harv.ops input parameter set file

- `sp_lai_init`: initial leaf area index value if crop live at start of calendar year (perennial crop or fall planted annual crop), for populating plant.ini input file.

- `sp_bm_init`: initial dry weight live biomass value if crop live at start of calendar year (perennial crop or fall planted annual crop) in kg/ha, for populating plant.ini input file.

- `sp_phu_init`: initial accumulated heat unit fraction if crop live at start of calendar year (perennial crop or fall planted annual crop), for populating plant.ini input file.

  Note: In example above, the annual legume cover crop (e.g. hairy vetch, crimson clover, etc) assumed to be winter annual, therefore should have an initial accumulated heat unit value at the start of the calendar year.  This also raises the issue whether initial values should be region specific, for example, hairy vetch in the southeastern U.S. may have more accumulated heat units on January 1st compared to a hairy vetch cover crop surviving the winter further north.  (Unless we are not understanding this correctly).

- `sp_rsd_init`: initial dry weight dead surface residue value from prior crop at start of calendar year in kg/ha, for populating plant.ini input file.

  Note: If a corn crop harvested during the year prior to the first simulation year, the sp\_rsd\_init value represents the surface residue from this crop left on the ground at the start of the first simulation year.  If winter wheat planted the fall prior to the first simulation year, the surface residue value represents residue following harvest of the crop prior to winter wheat.  If a mature stand of alfalfa grew and was harvested the year prior to the first simulation year, the surface residue value represents the surface residue on the ground following hay harvest, even though most alfalfa biomass leaves the field as baled hay.  We keep the default sp\_rsd\_init values at modest amounts due to this variation in use cases and not knowing identity of a prior annual crop.

### d\_cr2sp\_ops Domain Table

Six record example data:

<img width="644" height="111" alt="image1" src="https://github.com/user-attachments/assets/25640451-95d1-43b3-9c4e-26558476aacd" />

Column definitions:

- `cr_op_id`: CR\_LMOD operation identifier

- `cr_op_name`: CR\_LMOD operation name

- `op_op_typ`: SWAT+ operation type referenced in the op\_typ column of the management.sch input file

  Note: A CR\_LMOD operation maps to a corresponding SWAT+ op\_typ providing a value to populate in the op\_typ column when that operation occurs in the cropping sequence

- `sp_op_data1`: value for populating the op\_data1 column when that operation occurs in the cropping sequence

  Note: for the burn operation in the example, res\_med is a reference to a record in the SWAT+ burn.ops input parameter set file.

- `sp_op_data2`: value for populating the op\_data2 column when that operation occurs in the cropping sequence

  Note: for the broadcast fertilization operation in the example, broadcast is a reference to a record in the SWAT+ chem\_app.ops input parameter set file.

- `sp_op_data3`: value for populating the op\_data3 column when that operation occurs in the cropping sequence

  Note: currently no CR\_LMOD operation has a non-null sp\_op\_data3 value

- `op_kill_crop`: indicator whether operation kills crop or vegetation (1 - yes, 0 - no);  corresponds to indicator in CR\_LMOD.

Notes:

**Management Event Types that are Currently Active**

- Apply Pesticide (Herbicide): `op-amendment-pesticide`

  Note: if the herbicide application operation has op\_kill\_crop 1 and one or more crops (including cover crop) are growing, the event must specify the crop(s) terminated.  If no crops (including cover crop) are growing, the event should not have a crop\_id parameter.

- Terminate Crop: `op-kill`

  Note: Only the Kill crop operation event has type op-kill.  This operation should be reserved for occasions when a crop (or cover crop) dies from freezing, drought, hail, insects, or other phenomena.  The event tells the model to stop growing the crop.  If one or more crops (including cover crop) are growing, the event must specify the crop(s) terminated.  If no crops (including cover crop) are growing, the event should not have a crop\_id parameter.

- Till Soil: `op-tillage`

  Note: if tillage application operation has op\_kill\_crop 1 and one or more crops are growing, the event must specify the crop(s) terminated.  If no crops (including cover crops) are growing, the event should not have a crop\_id parameter.

**Not Active**

- Apply Manure: TBD (perhaps `op-amendment-manure`)

  Note: use op-amendment-fertilizer for now until determination whether to have separate type

- Apply Compost: TBD (perhaps `op-amendment-compost`)

  Note: use op-amendment-fertilizer for now until determination whether to have separate type



