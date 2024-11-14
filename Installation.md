# Create conda environment with dependencies

```
$ python installation/install.py

or manually install using
$ conda env create -n armp_dev -f installation/environment.yml 
```

# Activate the environment

```
$ conda activate armp_dev
```

# Install the package

## 1. Clone repository
clone the [ARMP GitHub repository](https://github.com/PCMDI/ARMP)
```
$ git clone https://github.com/PCMDI/ARMP
```

## 2. Local installation
Install the package locally
```
$ cd ARMP
$ pip install .
```