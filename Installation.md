# 1. Clone repository
Clone the [ARMP GitHub repository](https://github.com/PCMDI/ARMP)
```
$ git clone https://github.com/PCMDI/ARMP
```

# 2. Enable environment

## 2.1 Create conda environment with dependencies

```
$ conda env create -n ARMP_env -f installation/environment.yml 
```

## 2.2 Activate the environment

```
$ conda activate ARMP_env
```

# 4. Install the package

Install the package locally
```
$ cd ARMP
```
```
$ python installation/install.py
```
or
```
$ pip install .
```