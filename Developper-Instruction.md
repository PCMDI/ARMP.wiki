### Create conda environment for development

```
$ conda env create -n armp_dev -f installation/environment.yml 
```

### Activate the environment

```
$ conda activate armp_dev
```

### Install package

#### 1. clone the [ARMP GitHub repository](https://github.com/PCMDI/ARMP)
```
$ git clone https://github.com/PCMDI/ARMP
```
or 
```
$ git clone git@github.com:PCMDI/ARMP.git
```

#### 2. Install the package locally
```
$ cd ARMP
$ pip install .
```