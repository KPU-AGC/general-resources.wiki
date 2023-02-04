## Objective: 
Prepare a Conda environment to run a bioinformatics pipeline

## Background
Managing dependencies for bioinformatics pipeline is essential to prevent unforeseen issues that may arise with using inconsistent versions of software. Some pipelines that are used in the lab require software that are not based in Python. For example, the automation of sequence alignment in many of our protocols requires the usage of MAFFT. Local BLAST is also often used. Conda can simplify the deployment of software on a pipeline-by-pipeline basis. Conda repositories exist that collect and distribute these bioinformatics softwares.  


## Table of Contents
* [1. Installation of Conda](#protocol-installation-of-conda)
* [2A. Setting up an environment for the first time](#protocol-setting-up-an-environment-for-the-first-time)
* [2B. Setting up an environment from an environment.yml file](#protocol-setting-up-an-environment-from-an-environmentyml-file)
* [3. Using the environment](#protocol-using-the-environment)


## Protocol (Installation of Conda)
Refer to the instructions posted on https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html for the appropriate operating system. 
Note that many bioinformatics software are Unix-based and will not work on Windows. Consider installing WSL if you are using Windows.  


### Protocol (Setting up an environment for the first time)

1. Create an environment by running the following command in the terminal
```
conda create --name $name
```
You can also append names of the packages that you would like to install while creating the environment
If you would like to clone an environment, add the following flag
`--clone $name_of_environment`

The newly created environment will contain all of the packages of the template environment

2. Install packages that you would like to have in the environment by running the following command
```
conda install -c bioconda $name_of_package
```

The `-c` flag indicates that you want to search the bioconda repo first for the package you would like to install

To install a specific version of the package, add the version number like so: `$name_of_package=x.x`

To prevent pre-requisite conflicts, try to install ALL of your desired packages at the same time. The Conda environment solver will ensure that all the necessary pre-requisites will be installed so that all packages work.

3. To share this environment configuration with others, you will need to generate an `environment.yml` file. Run the following command
```
conda env export --name $name_of_environment > $name_of_environment.yml
```
For any bioinformatics pipeline, ensure that you store the environment.yml file somewhere in your working directory and archival directory so that anyone can replicate the exact environment you used to perform the analysis

### Protocol (Setting up an environment from an environment.yml file)
1. Create an environment from an environment.yml file by running the following command in the terminal
```
conda env create --file $name_of_environment.yml 
```

## Protocol (Using the environment)
1. To list all of the available environments, run the following command in the terminal
```
conda env list
```


2. Activate the environment by running the following command in the terminal
```
conda activate $name_of_environment
```
The shell now has access to all of the software that is installed to the environment

3. To deactivate the environment, run the following command in the terminal
```
conda deactivate
```

### References
https://docs.conda.io/projects/conda/en/latest/user-guide/index.html