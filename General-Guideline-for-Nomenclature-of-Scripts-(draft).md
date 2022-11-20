## Introduction
This document is intended to provide the naming conventions for scripts. 
Nomenclature-of-Scripts-%28draft%29-%28draft%29

## Table of Contents
* [File Extensions](https://github.com/KPU-AGC/general-scripts/wiki/General-Guideline-for-Nomenclature-of-Scripts-%28draft%29#file-extensions)
* [Script Naming Conventions](https://github.com/KPU-AGC/general-scripts/wiki/General-Guideline-for-Nomenclature-of-Scripts-%28draft%29#script-naming-conventions)
  * [Descriptive Naming](https://github.com/KPU-AGC/general-scripts/wiki/General-Guideline-for-Nomenclature-of-Scripts-%28draft%29#descriptive-naming)
  * [Lowercase, underscores](https://github.com/KPU-AGC/general-scripts/wiki/General-Guideline-for-Nomenclature-of-Scripts-%28draft%29#lowercase-underscores)
  * [No periods](https://github.com/KPU-AGC/general-scripts/wiki/General-Guideline-for-Nomenclature-of-Scripts-%28draft%29#no-periods)
* [Protected Names and Descriptions](https://github.com/KPU-AGC/general-scripts/wiki/General-Guideline-for-Nomenclature-of-Scripts-%28draft%29#protected-names-and-descriptions)
  * [batch](https://github.com/KPU-AGC/general-scripts/wiki/General-Guideline-for-Nomenclature-of-Scripts-%28draft%29#batch)
  * [summary](https://github.com/KPU-AGC/general-scripts/wiki/General-Guideline-for-Nomenclature-of-Scripts-%28draft%29#summary)

## File Extensions 
File extensions should be the standard file extensions. Do not output a file with comma-separated values (`.csv`) but expect it to be treated as a `FASTA` file. 

## Script Naming Conventions
### Descriptive naming
Script names should somewhat describe what they are used for. This is recommended to avoid the confusion of 'opaque' script naming. See examples below for some real-life cases to avoid. 
```
# Correct 
sanger-sequence-trim.py 
 
# Incorrect 
main.py 
magic.py 
test.py 
```

### Lowercase, underscores
Scripts should be written in all lowercase with underscores for readability. These conventions are also meant to maximize consistency, and therefore predictability. Additionally, in Python, scripts cannot be imported as modules unless their names only include lower/uppercase letters or underscores.
```
# Correct
python_file.py

# Incorrect
Python-File.py
Python_File.py
pYtHoN_fIlE.py
PYTHON_FILE.py
```

### No periods
Scripts should not include periods. These are generally reserved for intermediate output files.
```
# Correct 
python_file.py 
 
# Incorrect 
python_file.deprecated.py
```

## Protected Names and Descriptions
To maintain standards for script naming, there are a set of protected names and descriptions that are explicitly defined here.
### batch
This specifies that a defined process is iteratively applied across multiple files. 
e.g., batch_BiSearch.py performs BiSearch Primer design similarly across a list of FASTA regions in a given directory. There are 30 inputs and 30 outputs. Note that this is different than a summary file. 
 
### summary
This specifies that many files are imported and summarized.

## Class, Function, Variable Naming Conventions - Python
Follow [PEP8](https://peps.python.org/pep-0008/) conventions. Rules for class, function, and variable naming will be listed here for ease of access. Refer to PEP8 for more detail.  
 
Class names should follow the CapWords convention.  
Both functions and variables should be lowercase, with underscores for readability. Names can be prefixed with an underscore if the object is for internal use only.

## Changelog:
* 1.0.0 (August 26 2022): Initial draft of document. 