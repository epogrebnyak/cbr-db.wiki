For testing purposes below are two minimum (primitive) requirements. These milestones do not cover verified contents of files or more advanced functions. Their execution satisfies a condition the program has at least some output. 

Milestone 1: "Raw database output"
----------------------------------
Must obtain non-empty ```output/f101.sql``` by executing:
```
python bankform.py reset database     
python bankform.py download   101 2015-06
python bankform.py unpack     101 2015-06
python bankform.py make csv   101 2015-06
python bankform.py import csv 101 2015-06
python bankform.py make dataset 101 2015
python bankform.py save dataset 101
```

Status: completed. Runs locally and on a remote server. 

Milestone 2: "Final database output"
------------------------------------
Must obtain three non-empty ```tmp_output_*.txt``` files in  ```output``` by executing code above and:

```
python bankform.py import alloc
python bankform.py import table
python bankform.py migrate dataset 101
python bankform.py make balance
python bankform.py report balance 
```
Status: completed on a local machine, not tested on remote.

Milestone 3:
------------
Adds ```output/output.xlsx``` by running:

```
python bankform.py report balance --xls
```

Status: completed on a local machine, not tested on remote.