# Form 101 (balance sheet)
## Public data at Bank of web site

- Each archive file contains two DBF files with form 101 data ("long" and "short" form). "Long" form has two extra fields ('IR' and 'IV'), which represent split of 'ITOGO' into domestic and foreign currency holdings. 
- DBF files are dumped into CSV files. 
- CSV files are imported into bulk tables in raw database. 
- Views of balk tabls make data uniform and also truncate it by ```regn``` and ```dt``` according to lists of banks and dates specified in other tables in database - otherwise ```f101``` is too big for quick manipulations and testing of algorithms that use ```f101```. 
- Final table ```f101``` is union of a union of views on bulk tables. It is ready for transfer to final database.

Sample date: 2014-09-01, end of August 2014 (2014-08)

| Stage              | Location             | "Long" form           | "Short" form           | Comment                                                                            |
|--------------------|----------------------|-----------------------|------------------------|------------------------------------------------------------------------------------|
| Source files       | Archive (zip/rar)    | ```**101**-20140901.rar```      | Same as in long form   | Latest format is RAR, earlier dates use ZIP                                        |
|                    | DBF file             | ```082014B1.DBF```          | ```082014_B.DBF```          | DBF filename timestamp is one month behind reporting date (082014 for 1.9.2014)    |
| Intermediate files | CSV file             | ```bulk_f101b1.082014B1``` | ```bulk_f101_b.082014_B``` | When writing to CSV file 'SUM' rows are omitted with warning.                      |
| Raw database       | Bulk tables          | ```bulk_f101b1```          | ```bulk_f101_b```          | Bulks tables aggregate CSV files for all available dates.                          |
|                    | Views on bulk tables | ```f101_part_f101b1```   | ```f101_part_f101_b```   | Views truncate bulk files by date and regn, otherwise  f101 is too big             |
|                    | Final form           | ```f101```            | Same as in long form   | Table f101 is union of views on bulk tables.  |

123

| "Long form"   | "Short form"  | Final form | 
|-------------|-------------|------------|
| DT          | DT          | DT         |
| REGN        | REGN        | REGN       |
| **NUM\_SC** | **NUM\_SC** | CONTO      |
| A\_P        | A\_P        | A\_P       |
| **IR**      | -           | IR         |
| **IV**      | -           | IV         |
| **IITG**    | **ITOGO**   | ITOGO      |

-   Long form has IR, IV fields and short form doesn't
-   NUM\_SC renamed to CONTO as more explicit variable name