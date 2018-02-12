## Pipeline-prep

This package pre-indexes the reference before running a given data pipeline.
The package includes indexers, triggers, and datasets configuration.

## Indexers
Each indexer is a reusable module that uses the index program of the associated alignment tool 
to pre-index the reference before running a given data pipeline.
Each run generates a unique log file that contains useful information about the dataset and the version of the tool used to generate the indexes. Current indexers include:
1. Bwa
2. Bowtie2
3. Hisat2
4. Kallisto

## Triggers
Triggers are an automation that toggles pre-indexing of the reference each time one of the following events happen:
1. A new version of the alignment tool was installed, or
2. A new release of the reference was downloaded

Current triggers include: 

1. New dataset release trigger
2. New indexer version trigger

## Data Sources Configuration 
1. Ensembl
2. Wormbase

## Dependencies
 1) Linux 
 2) sh shell

## Package Documentation
1. [[About This Package|About-This-Package]]