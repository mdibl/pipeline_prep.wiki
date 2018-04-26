## Pipeline-prep

This package pre-indexes the reference used in data pipelines.
The package includes indexers, triggers, and datasets configuration.

## Getting Started 
1. [[How To Install This Repos |How-To-Install-This-Repos]]
2. [[About This Package|About-This-Package]]
3. [Package Dependencies](#dependencies)
3. [Adding A New Indexer](#adding-a-new-indexer)

## Getting Started

## Adding A New Indexer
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