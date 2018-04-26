## Pipeline-prep

This package pre-indexes the reference used in data pipelines.
The package includes indexers, triggers, and datasets configuration.

1. [[About This Package|About-This-Package]]
2. [Adding A New Indexer](#adding-a-new-indexer)

## Adding A New Indexer
## Indexers
Each indexer is a reusable module that uses the index program of the associated alignment tool 
to pre-index the reference before running a given data pipeline.
Each run generates a unique log file that contains useful information about the dataset and the version of the tool used to generate the indexes. Current indexers include:
1. [[Bwa | Bwa-Indexer]]
2. [[Bowtie2 | Bowtie2-Indexer]]
3. [[Hisat2 | Hisat2]]
4. [[Kallisto | Kallisto]]

## Triggers
Triggers are an automation that toggles pre-indexing of the reference each time a new version of the alignment tool was installed, or a new release of the reference was downloaded.

Current triggers include: 
1. New dataset release trigger
2. New indexer version trigger

## Data Sources Configuration 
1. Ensembl
2. Wormbase

## Dependencies
 1) Linux 
 2) sh shell

## Package Organization
1. **data_sources/**  
 ```
  -- a directory containing data sources config files
```
2. **tools/**       
```
 -- a directory containing indexers - scripts and configuration files.
    Each indexer is a sub-directory under tools
```
3. **Configuration.cfg**            
```
-- a config file to set global variables
```
4. **newDatasetVersionTrigger.sh**
```
 -- a trigger that run the indexers each time a new release of
    the targeted reference has been downloaded
```
5. **newToolVersionTrigger.sh**
```
-- a trigger that run the indexers each time a new version of
   the targeted alignment tool has been installed
```