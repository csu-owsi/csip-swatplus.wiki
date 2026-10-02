
# Requesting files from the service run

 - add the a `files` key to `metainfo` with a string array as values
 - each array element is a file name or a file name pattern 
 - a file could be any input or output file for the model run.
 
```json
 "metainfo" : {
     ...
     "files" : ["hru_*_yr.txt"],
     ...
   }
 ```
  
Some examples for `files` value: 
| Value               | files fetched                                    |
|---------------------|--------------------------------------------------|
|`["basin_*_yr.txt"]` |       all annual basin output files |
|`["hru_*_yr.txt"]`   |        all annual hru output files  |
|`["*_yr.txt"]`       |        all annual output files |
|`["*.txt", "*.out"]`  |         all output files |
|`["*.{txt,out}"]`      |        all output files |
|`["*.sch", "*.dtl", "*.cli"]`|  the management.sch, all decision tables, all climate files |
|`["salt.*", "plants.plt"]`  |   all salt input files, and the plants.plt file |
|`["print.prt"]`              |  the print prt file. |
|`["*.*"]`                    |  all files in the workspace of a model run |



