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
www.cbr.ru -(1)-> zip/rar files -(2)-> DBF               
                                       DBF -(3)-> CSV        Raw database:
                                                  CSV -(4)-> bulk tables 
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

### Final data transformation (7)
```
Final database:
final dataset  ----------(7)-------> aggregated report
(account-level            |          (balance sheet and P&L items)
data)                     |  
                 aggregation algorithm
```
7\. Aggregate account-level data into reports


