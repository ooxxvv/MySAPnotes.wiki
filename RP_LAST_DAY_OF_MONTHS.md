# RP_LAST_DAY_OF_MONTHS
 * 取得所指定月份的最後一天
 * BW 上可以用 [[SN_LAST_DAY_OF_MONTH]]

## Code
````abap
DATA: l_date TYPE d.

CALL FUNCTION 'RP_LAST_DAY_OF_MONTHS'
   EXPORTING
     day_in     =l_date
   IMPORTING
     last_day_of_month=l_date
   EXCEPTIONS
     day_in_no_date =1
     OTHERS     =2.
````