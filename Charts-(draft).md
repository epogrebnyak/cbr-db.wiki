### Basic data flow
```
Files     Database
DBF   ->  f101  ->  balance
          f102  ->  p_and_l*

|<------------->|            data extraction 
          |<------------->|  data transformation
```
\* not impleneted

### Data extraction
```
                                                        
www.cbr.ru -(1)-> zip/rar files -(2)-> DBF               
                                       DBF -(3)-> CSV        Raw database:
                                                  CSV -(4)-> bulk tables 
```
1. file download
2. unpack archives
3. dump DBF to CSV
4. import CSV to bulk tables

```
Raw database:
bulk tables -(5)-> views on bulk tables -()



```
                                              |


Files     Database
DBF   ->  f101  ->  balance
          f102  ->  p_and_l*

|<------------->|            data extraction 
          |<------------->|  data transformation
```