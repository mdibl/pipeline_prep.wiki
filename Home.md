## Pipeline-prep

This package pre-indexes the reference used in data pipelines.
The package includes indexers, triggers, and datasets configuration.

## Getting Started 
1. [[How To Install This Repos |How-To-Install-This-Repos]]
2. [[How To Run An Indexer | How-To-Run-An-Indexer ]]
3. [[How To Run An Trigger | How-To-Run-An-Trigger ]] 
4. [[How To Add A New Indexer | How-To-Add-A-New-Indexer]]
5. [[About This Package|About-This-Package]]
6. [Package Dependencies](#dependencies)
7. [Package Organization](#package-organization)

## Dependencies
 1) Linux 
 2) sh shell

## Package Organization
The root directory of this package contains the following files and sub-directories:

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