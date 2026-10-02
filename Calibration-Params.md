The tables below lost all parameters exposed through the `m/swatplus-cal/4.0` service with their default values. A parameter can be passed to the service as shown below:

```json
  ...
  {
    "name": "lat_time",
    "value": 0.1
  },
  ...
```


## hydrology.hyd

| Name | Default Value |
|------|---------------|
|`"lat_ttime"`| 0.0|
|`"lat_sed"`| 0.0|
|`"can_max"`| 1.0|
|`"esco"`| 0.95|
|`"epco"`| 1.0|
|`"orgn_enrich"`| 0.0|
|`"orgp_enrich"`| 0.0|
|`"cn3_swf"`| 0.0|
|`"bio_mix"`| 0.2|
|`"latq_co"`| 0.01|
|`"perco"`| 0.5|
|`"lat_orgn"`| 0.0|
|`"lat_orgp"`| 0.0|
|`"pet_co"`| 1.0|
|`"latq_co"`| 0.01|

## "topography.hyd"
| Name | Default Value |
|------|---------------|
|`"slp"`| 0.025|
|`"slp_len"`| 50.0|

## "plants.plt"
| Name | Default Value |
|------|---------------|
|`"alfa.days_mat"`| 0|
|`"alfa.lai_pot"`| 4|
|`"alfa.harv_idx"`| 0.9|
|`"alfa.tmp_base"`| 4|
|`"alfa.tmp_opt"`| 20|
|`"alfa.bm_e"`| 20|
|`"alfa.rt_dp_max"`| 3|
|`"corn.days_mat"`| 120|
|`"corn.lai_pot"`| 6|
|`"corn.harv_idx"`| 0.55|
|`"corn.tmp_base"`| 8|
|`"corn.tmp_opt"`| 25|
|`"corn.bm_e"`| 40|
|`"corn.rt_dp_max"`| 2|
|`"cotp.days_mat"`| 180|
|`"cotp.lai_pot"`| 4|
|`"cotp.harv_idx"`| 0.4|
|`"cotp.tmp_base"`| 15|
|`"cotp.tmp_opt"`| 30|
|`"cotp.bm_e"`| 15|
|`"cotp.rt_dp_max"`| 2.5|
|`"grsg.days_mat"`| 110|
|`"grsg.lai_pot"`| 3|
|`"grsg.harv_idx"`| 0.45|
|`"grsg.tmp_base"`| 11|
|`"grsg.tmp_opt"`| 30|
|`"grsg.bm_e"`| 33.5|
|`"grsg.rt_dp_max"`| 2|
|`"soyb.days_mat"`| 120|
|`"soyb.lai_pot"`| 5|
|`"soyb.harv_idx"`| 0.31|
|`"soyb.tmp_base"`| 10|
|`"soyb.tmp_opt"`| 25|
|`"soyb.bm_e"`| 25|
|`"soyb.rt_dp_max"`| 2|
|`"wwht.days_mat"`| 160|
|`"wwht.lai_pot"`| 4|
|`"wwht.harv_idx"`| 0.4|
|`"wwht.tmp_base"`| 0|
|`"wwht.tmp_opt"`| 18|
|`"wwht.bm_e"`| 30|
|`"wwht.rt_dp_max"`| 1.3|

## "tillage.til"
| Name | Default Value |
|------|---------------|
|`"mix_eff"`| 0.2|
|`"mix_dp"`| 50.0|
|`"tdmrg_eff"`| 0.6|
|`"tdmrg_dp"`| 75.0|
|`"fldc_eff"`| 0.3|
|`"fldc_dp"`| 100.0|
|`"dkc_eff"`| 0.55|
|`"dkc_dp"`| 150.0|
      
## "carb_coefs.cbn"
| Name | Default Value |
|------|---------------|
|`"hp_rate.0"`| 1.2e-05|
|`"hs_rate.0"`| 2.92e-04|
|`"microb_rate.0"`| 0.0164|
|`"meta_rate.0"`| 0.0405|
|`"str_rate.0"`| 0.0107|
|`"microb_top_rate.0"`| 0.0164|
|`"hs_hp.0"`| 0.05|
|`"a1co2.0"`| 0.60|
|`"asco2.0"`| 0.55|
|`"apco2.0"`| 0.55|
|`"abco2.0"`| 0.55|
|`"hp_rate.1"`| 1.2e-05|
|`"hs_rate.1"`| 1.81e-04|
|`"microb_rate.1"`| 0.02|
|`"meta_rate.1"`| 0.0507|
|`"str_rate.1"`| 0.0134|
|`"microb_top_rate.1"`| 0.02| 
|`"hs_hp.1"`| 0.05|
|`"a1co2.1"`| 0.55|
|`"asco2.1"`| 0.55|
|`"apco2.1"`| 0.55|
|`"abco2.1"`| 0.0|
|`"prmt_21"`| 1000.0|
|`"prmt_44"`| 0.5|
|`"till_eff_days"`| 30|
|`"rtof"`| 0.5|
|`"man_to_c"`| 0.42|
|`"meta_frac"`| 0.85|
|`"str_frac"`| 0.15|
|`"lig_frac"`| 0.12|
|`"tn"`| -0.5|
|`"top"`| 35.0|
|`"tx"`| 50.0|

## "parameters.bsn"
| Name | Default Value |
|------|---------------|
|`"lai_noevap"`| 3.0|
|`"evap_adj"`| 0.6|
|`"sw_init"`| 0.5|
|`"cn_froz"`| 0.0|
|`"plaps"`| 0.0|
|`"co2"`| 400.0|
|`"surq_lag"`| 4.0|
|`"surq_exp"`| 1.2|
|`"orgn_min"`| 0.0|
|`"n_uptake"`| 20.0|
|`"n_perc"`| 0.1|
|`"n_fix_max"`| 20.0|
|`"p_uptake"`| 20.0|
|`"p_perc"`| 10.0|
|`"p_soil"`| 175.0|
|`"p_avail"`| 0.4|
|`"denit_exp"`| 1.4|
|`"denit_frac"`| 1.3|
|`"rsd_decay"`| 0.01|
|`"rsd_cover"`| 0.3|
|`"rsd_decomp"`| 0.05|

## "snow.sno"
| Name | Default Value |
|------|---------------|
|`"fall_tmp"`| 1.0|
|`"melt_tmp"`| 0.5|
|`"melt_max"`| 4.5|
|`"melt_min"`| 4.5|
|`"snow_h2o"`| 1.0|
|`"cov50"`| 0.5|
