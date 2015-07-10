## Basic data flow
```
Files:       Database:                           Files:       
 
DBF  ----->  'f101'  --->  'balance'        ---> 'tmp_itogo_*.csv', 'output.xlsx'   
             'f102'  --->  (not impleneted)                             
Steps:
(1-4)        (5-6)         (7)                   (8)
```

### Data extraction (1-4)
```                                                        
                    Files:                                     Raw database:

www.cbr.ru --(1)--> zip/rar --(2)--> DBF --(3)--> CSV --(4)--> bulk tables 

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
Final database:                                               Files:

final dataset  ------(7)-----> aggregated report -----(8)----> CSV or XLSX files
(account-level        ^        (balance sheet                  (e.g. 'tmp_itogo_*.csv', 
data)                 |         and P&L items)                  'output.xlsx')
                      |
                      Aggregation algorithm

```
7\. Aggregate account-level data into reports
8\. Dump reports to files
