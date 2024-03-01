To create a data model that takes advantage of all Power BI time intellingence functions, we need to first create a continuos `Dates` table, spanning the full time period of our data. To do this, I created a date table running from the start of the year containing the earliest date in the `Orders['Order Date']` column to the end of the year containing the latest date in the `Orders['Shipping Date']` column. These table contains the following columns, added in `Data View` > `New Calculated Column`, using DAX formulas:

|      Calculated Column      |                                  DAX measure                                  |
|:---------------------------:|:-----------------------------------------------------------------------------:|
|            Dates            | `CALENDAR(MIN('Orders'[Order Date]), MAX ('Orders'[Shipping Date]))` |
|         Day of Week         |                         `FORMAT([Date], "dddd" )`                        |
| Month Number (i.e. Jan = 1) |                            `MONTH(Dates[Date])`                            |
|          Month Name         |                            `Dates[Date].[Month]`                            |
|           Quarter           |                           `QUARTER(Dates[Date])`                           |
|             Year            |                              `YEAR(Dates[Date])`                              |
|        Start of Year        |                           `STARTOFYEAR(Dates[Date])`                          |
|       Start of Quarter      |                        `STARTOFQUARTER(Dates[Date])`                       |
|        Start of Month       |                          `STARTOFMONTH(Dates[Date])`                          |
|        Start of Week        |                   `Dates[Date] - WEEKDAY(Dates[Date],2) + 1`                  |

The `Dates` table should look like the one below.
<img width="732" alt="date_table" src="https://github.com/selvatica-36/PowerBI-ecommerce-report/assets/146069012/272e9222-67a5-4d8e-b38f-59bca4a580a1">

Finally, we need to create a **date hierarchy** inside the dates table. This will allow the user to drill down into our data and perform granular analysis within the report. The hierarchy should be: `Start of Year`>`Start of Quarter`>`Start of Month`>`Start of Week`>`Date`.
To add hierarchy, right clonk on the table of interest > select 'Create hierarchy' from dropdown menu. To add column to the hierarchy, right click on each column > select 'Add to hierarchy'. 
<img width="267" alt="create_hierarchy_right_click" src="https://github.com/selvatica-36/PowerBI-ecommerce-report/assets/146069012/899b1203-a729-435c-aab4-5cf57209e03f">

The dates hierarchy should look as follows:
<img width="170" alt="Dates table" src="https://github.com/selvatica-36/PowerBI-ecommerce-report/assets/146069012/77be460c-4534-4a49-b2cd-4260cc9ee7ae">
