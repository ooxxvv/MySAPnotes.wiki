<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
--------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# RP_LAST_DAY_OF_MONTHS
 * 取得所指定月份的最後一天

## Code
{{{#!abap
DATA: l_date TYPE d.

CALL FUNCTION 'RP_LAST_DAY_OF_MONTHS'
   EXPORTING
     day_in     =l_date
   IMPORTING
     last_day_of_month=l_date
   EXCEPTIONS
     day_in_no_date =1
     OTHERS     =2.
}}}

{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagFunction]]