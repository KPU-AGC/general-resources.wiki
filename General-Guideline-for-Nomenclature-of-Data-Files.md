**This document is intended to provide naming conventions for data files.**

## Table of Contents
* [Date Sorting](#date-sorting)
* [File Extensions](#file-extensions)
* [Standardizing File Extension Synonyms](#standardizing-file-extension-synonyms)
* [Standardizing Tables and Delimited Files](#standardizing-tables-and-delimited-files)
* [Image Processing](#image-processing-moniques-territory)
* [Metadata](#metadata)
* [SeqStudio File Name Format](#seqstudio-file-name-format)

## Data File Naming Guidelines
A couple of important guidelines: 
1. Data file names should be consistent within a project.
2. For files that will be programmatically accessed, ensure that there is a standard naming convention with important values delimited by underscores in the name. This is to allow for ease of access within scripts.
3. Data files from an instrument (e.g., SeqStudio) should have the date included in their name so that their provenance can be tracked.

## Date Sorting
To allow for easy date-sorting, dates are encouraged at the beginning of the filename in YYYY-MM-DD format. This allows for ease of parsing.
```
# Correct 
1999-03-18_data.txt 
 
# Incorrect 
10193899_data.txt 
```

## File Extensions
File extensions should be the standard file extensions. Do not output a file with comma-separated values (csv) but expect it to be treated as a FASTA file. 
 
File names and file extensions should be written in lowercase for consistency. There are obviously exceptions to be made for when the capitalization is important and must be differentiated.
```
# Correct 
1999-03-18_data.txt 
bosTau9_latest_genomic.fna.gz 
 
# Incorrect 
10193899_data.TXT
```

## Standardizing File Extension Synonyms
Some filetypes have multiple suffixes that are allowed. One major example is the use of FASTA files. In literature, there are `.fna`, `.fasta`, `.fa`, `.aln`, and others which all correspond to the FASTA format.

* **`.fna`** This format is reserved for genomic references, especially those downloaded through NCBI datasets. Example: `GRCh38_latest_genomic.fna.gz`
* **`.fasta`** This format is reserved for "short" sequences. This will be used for anything. Example: `dnmt3a_cds.fasta`
* **`.aln`** This format is intended for multiple sequence alignments in fasta format. Note: Jalview saves multiple sequence alignments in `.fa` which is incorrect and must be corrected. Example: `TBG_samples_16S_alignment.aln`

## Standardizing Tables and Delimited Files
Tables and DataFrames are often used for output and summarizing files. The filetypes used in this purpose must also be standardized.

* **`.csv`** This format is a text file with values separated by a comma (hence its name: comma-separated values).
* **`.tab/.csv`** This format is a text file with values separated by a tab. The use-case for this type is limited, but acceptable. This format is intended for tabular output that must be human-readable.

## Image-processing: Monique's Territory
I think we are recommending that images be stored in lossless formats, but you'll have to ask our resident image-processing professional, Monique. 
 
#TODO: Get Monique to provide input on this. 

## Metadata
Metadata and intermediate files should be stored in `JSON` format. Do not store them in `XML` or others. `JSON` is one of the easiest file formats to parse and generate. Its limitations with types of data stored is usually not an issue due to the fact that we mainly work with strings and numbers anyway.

## SeqStudio File Name Format
Sequencing trace files (`.ab1`) and fragment length analysis files (`.fsa`) should be formatted in the SeqStudio Plate Manager according to the template. It has been decided that this format contains all the minimally necessary information for computational processing.

```
# Sample Naming Template:
# This is what should be entered into the SeqStudio Plate Manager.
{sample-name}_{sequencing-primer}-{F/R}
```

* `Sample Name` This property represents the name of the sample.
* `Sequencing Primer` This property represents the primer used for sequencing or fragment length analysis.
* `Primer Directionality` This property represents the sequencing primer's direction. Note that although this is somewhat arbitrary, it is recommended that this direction matches the reference sequence if available.

## Changelog
* 1.0.0 (August 26 2022): Initial draft of document.