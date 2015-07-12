```
Import bank sector statistics stored as archived DBF files at www.cbr.ru/credit/forms.asp to a local MySQL database, aggregate data into reports and save reports in csv or xlsx format. The script can also import statistics stored locally in text form files ("private data").

1. General database operations:
    'save' creates database dump in <db_name>.sql file without data, unless --with-data flag is specified
    'load' imports this dump into database
    'delete' erases database
    'reset' calls 'delete' and 'load'
   Database keywords:
    'raw' refers to initial data database with information form DBF files (size in gigabytes)
    'final' refers to a reduced dataset used for final reports (size in 10Mb's)

2. DBF/TXT file import
2.1. Public data (DBF files as source)
    'download' saves zip/rar files form Bank of Russia web site to local folder
    'unpack' unzips/unrars DBF files
    'make csv' creates a CSV dump of DBF files
    'import csv' reads csv files into raw database
2.2. Private data (TXT files as source)
    'make csv' converts text files to csv
    'import csv' reads csv files into raw database
    Note: no timestamps for private data are used, all files are processed.

3. Dataset manipulation in raw and final database:
    'make dataset' creates a final table in raw database
    'save dataset' ... # todo: as in docstrings
    'import dataset' ... # todo: as in docstrings
    'migrate dataset' dumps final table from raw database and imports it to final database

4. Working with final database:
    'import plan' reads account names into final database
    'import alloc' and 'import tables' read supplementary tables to final database (allocation algorithm)
    'make balance' creates table 'balance' based on 'f101', 'alloc' and supplementary tables (for form 101)
    'report balance' dumps final reporting tables to csv or xls files
    'test balance' performs sample queries on the final reporting tables for verification purposes
```