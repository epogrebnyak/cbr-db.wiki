## Basic data flow
```
Files       Database 
========    ===============================
  DBF  ----->  'f101'  --->  'balance'
               'f102'  --->  (not impleneted)                             
========    ================================
Steps:
(1-4)          (5-6)         (7)
```

### Data extraction (1-4)
```                                                        
                  Files:                                     Raw database:

www.cbr.ru -(1)-> zip/rar files -(2)-> DBF -(3)-> CSV -(4)-> bulk tables 
```
1. file download
2. unpack archives
3. dump DBF to CSV
4. import CSV to bulk tables in raw database

### Raw data transformation (5-6)
```
Raw database:

bulk tables --(5)--> views on bulk tables  --(6)--> final dataset
               ^
               |
               List of dates and banks 
               to include in final dataset
```
5\. truncate bulk tables (by 'regn' and 'dt')  
6\. create final dataset 

Not shown:

- Final dataset is migrated from raw to final database.

### Final data transformation (7)
```
Final database:

final dataset  ----------(7)-------> aggregated report
(account-level            ^          (balance sheet and P&L items)
data)                     |  
                        Aggregation algorithm
```
7\. Aggregate account-level data into reports

