Pipeline-prep project's goal is in two folds - first create a set reusable modules used to pre-index the reference 
before running a given data pipeline - second create an automation that triggers pre-indexing of the reference each time 
one of the following events happen: 
  1) A new version of the alignment tool was installed, or 
  2) A new release of the reference was downloaded

The goals :
  1) For each alignment tool, create a stable process that Pre-Indexes the reference genome/transcripome 
  2) Automate the Pre-indexing step
  ```
    a) Create a trigger to index the reference when a New Data version is detected
    b) Create a trigger to index the reference when a New Tool version is detected
  ```
  
Indexes are created by tool version -> data source version > organism-dataset. Each data source specifies
the format of each of its datasets and each tool has its own sets of command to index the reference data.

The package is currently written in bash shell and assumed the reference datasets are already downloaded and
the alignment tool(s) installed.

## Dependencies
 1) Linux 
 2) sh shell

## Documentation 
  1) [How To Use This Package](#how-to-use-this-package)
  2) [Package Organization](#the-package-organization)
  3) [Indexers](#indexers)
  4) [Triggers](#triggers)
  5) [Data Source Config](#data-source-config)
  6) [Package Integration](#the-package-integration)