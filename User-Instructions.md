# Steps to run ARMP

## 1. Create your project in ARMP/params/config.in

Set ARMP workflow flags and variables 

## 2. Prepare input data

Prepare input file-pointer(as .in files) required to run ARMP in ARMP/data/ or user-defined `dir_in`

A list of AR object/tag NetCDF files are specified in
"{}_tag_list.in".format(model, ARDT)

Optionally, for AR-related climate variable analysis e.g., precipitation, 
A list of climate data files need to be included in
"{}_{}_clim_list.in".format(model, clim_var_name)

## 3. Run ARMP

ARMP is driven by the driver*.py scripts

```
$ python driver_AR.py
```

If more climate data analysis is desired and the processed AR tag files are already in `dir_out`, 

set `restart = True` and `include_clim = True`

and

run driver_clim.py directly

```
$ python driver_clim.py
```


## 2.1 Create conda environment with dependencies
```
$ git clone https://github.com/PCMDI/ARMP
```