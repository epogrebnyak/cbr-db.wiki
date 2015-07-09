For testing purposes below are two minimum (primitive) requirements. These milestones do not cover verified contents of files or more advanced functions. Their execution satisfies a condition the program has at least some output. 

Milestone 1: 
------------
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

Milestone 2:
------------
Must obtain more files in  ```output``` by executing code above and:

```
python bankform.py migrate dataset 101
python bankform.py make   balance
python bankform.py report balance --xls
```