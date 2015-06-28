## Sample scripts
The script below will download data and produce final balance sheet report for Jan 1, 2015 for reporting form 101. The final report files will be located in 'output' folder.

```
python bankform.py reset database raw
python bankform.py reset database final    
python bankform.py download   101 2015-01-01
python bankform.py unpack     101 2015-01-01
python bankform.py make csv   101 2015-01-01
python bankform.py import csv 101 2015-01-01
python bankform.py migrate dataset 101        
python bankform.py make   balance
python bankform.py report balance --xls
dir ..\output

```

Same result shorter:

```
python bankform.py reset database 
python bankform.py update 101 2015-01-01
python bankform.py migrate dataset 101        
python bankform.py make balance
python bankform.py report balance --xlsx
dir ..\output

```