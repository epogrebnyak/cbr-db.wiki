<!---
# Tools to process Russian bank sector statistics 
-->

**bankform.py** allows to import bank sector statistics stored as archived DBF files at [Bank of Russia website][cbr-forms] ("public data") to a local MySQL database, aggregate data into reports and save these reports in csv or xlsx format. The script can also import statistics stored locally in text form files ("private data").

## Original data 

Archived DBF files at Bank of Russia web site contain detailed monthly and quarterly bank reporting forms as well as reporting form descriptions and bank names. URL: [http://www.cbr.ru/credit/forms.asp][cbr-forms] 

[cbr-forms]: http://www.cbr.ru/credit/forms.asp

## Data organisation

- Original archived DBF files are stored at [Bank of Russia website][cbr-forms]
- Download these ZIP/RAR files, unpack to get local DBF files
- Convert DBF files to CSV 
- Import CSV files to "raw data" database (large in size, contains all dates and banks)
- Truncate dataset and migrate it to "final use" database (smaller in size, just a few banks)
- Create output reports and write reports as CSV or XLSX files

See also:
- [Basic idea explained](https://github.com/epogrebnyak/cbr-db/wiki/Basic-idea-explained)
- [Dataflow charts](https://github.com/epogrebnyak/cbr-db/wiki/Dataflow-charts)  
- [Data structures](https://github.com/epogrebnyak/cbr-db/wiki/Data-structures)

## Interface

For full command line interface: 
```
python bankform.py 
```


