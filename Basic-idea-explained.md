Main purpose of bankform.py is to makes bank sector data published by central bank more 
accessible for analysis and interpretation. 

We download available information from Bank for Russia web site, store it locally in a database and aggregate this data into more concise representation of balance sheet and profit and loss (P/L) statement. 

In other terms:
- we obtain time series on banks brutto-balance and P/L items (data extraction)
- we run aggregation algorithm to create time series on netto-balance items and concise P/L statement
(data transformation)

Core algorithm
--------------

Imagine we work just with form 101 that has balance sheet information. 

### Data extraction
From DBF files we obtain table ```f101```. It holds brushed-up information contained in monthly DBF files. 
Principal fields in ```f101``` are:
- dt (reporting date)
- regn (bank id - registration number)
- *conto* (account id)
- itogo (account value)
Other fields are supplementary. 

```f101``` is account-level information about banks balance sheet. Creation of ```f101``` concludes data extraction task for form 101.

### Data transformation 
As for data transformation we aggregate accounts in balance sheet lines. We do it by running ```make_balance()```
It takes data table ```f101``` and aggregation table ```alloc``` to produce report table ```balance```. 

```balance``` has following principal fields:
- dt
- regn
- *line* (balance sheet item id)
- itogo (balance sheet item value)

Each bank balance sheet has up to 1125 conto's and about 75 line's. By moving from ```conto``` (in 'f101') to ```lines``` (in 'balance') we produce a 
more concise representation of balance sheet. This concludes data transformation task for form 101. 

Similar logic applies to form 102. 


See also <https://github.com/epogrebnyak/cbr-db/wiki/Dataflow-charts>



 