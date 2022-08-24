# calc_Ta.py
This program is used to calculate annealing temperatures (°C) for primer pairs using different ThermoFisher polymerases.

## Usage
Usage syntax depends on whether the input is a single primer pair or a file containing a list of primer pairs.

### Single primer pair input:

This is intended for quick calculation of annealing temperature (°C) of a single primer pair. The following are the minimally required parameters and will print results to console. See below for optional parameters. 

    calc_Ta.py primer \
        -f <forward primer sequence (5'-3')> \
        -r <reverse primer sequence (5'-3')> \

### File input:

This is intended for a batched calculation of annealing temperatures (°C) across multiple primer pairs. The following are the minimally required parameters and will print results to console. See below for optional parameters. 

    calc_Ta.py file <input path of file>

The following filetypes and formats are accepted:
  - comma-separated values (.csv): `ID#1,Primer#1,ID#2,Primer#2`
  - tab-delimited, tab-separated values (.tab/.tsv): `ID#1	Primer#1	ID#2	Primer#2`
  - ThermoFisher website format: `ID#1 Primer#1 ; ID#2 Primer#2`

The following are optional and may be added depending on your required use:

    -o <directory to output .csv file>    # (Path, default=None)
    -p <polymerase>                       # choose from: SuperFi, Phusion, DreamTaq (str, default=Phusion)
    -c <conc>                             # primer concentration (uM) (float, default=0.5)


