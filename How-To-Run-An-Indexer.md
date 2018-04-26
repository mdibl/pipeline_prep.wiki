# Assumptions
```
1. The data source config file for this dataset
    exists under this_package/data_sources 

2. The target dataset is defined in DATASETS array 
    in this_package/data_sources/source_name.cfg 

3. The target tool(indexer) is included in ALIGN_TOOLS_LIST array
   in this_package/data_sources/source_name.cfg 

4. The target organism is included in ORGANISMS array 
   in this_package/data_sources/source_name.cfg 

5. The path to flat files of the target dataset is set 
   in FASTA_FILES_BASE in this_package/Configuration.cfg 

6. The path to alignment tools install is set
   in EXTERNAL_TOOLS_BASE  in this_package/Configuration.cfg 
```