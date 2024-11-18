# Steps to run ARMP

## 1. Create your project in ARMP/params/config.py

Set workflow flags and variables 

## 2. Prepare input data

Prepare input file-pointer(as .txt files) required to run ARMP in ARMP/data/ or user-defined $dir_in

a list of AR object/tag NetCDF files are specified in
"{}_tag_list.txt".format(model, ARDT)

for AR-related climate variable analysis e.g., precipitation, 
a list of climate data files need to be included in
"{}_{}_clim_list.txt".format(model, clim_var_name)

## 3. Run ARMP

ARMP is driven by the driver*.py scripts

`python driver_AR.py`

if climate analysis is desired and the processed AR tag netcdf files are already in place, 
run driver_clim.py directly

## 2.1 Create conda environment with dependencies
```
$ git clone https://github.com/PCMDI/ARMP
```