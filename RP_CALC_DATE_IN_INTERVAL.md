<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
--------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# RP_CALC_DATE_IN_INTERVAL
 * 加減日期，可分別指定年、月、日


## Code
{{{#!abap
DATA: l_date LIKE p0001-begda,
   l_days LIKE t5a4a-dlydy,
   l_months LIKE t5a4a-dlymo,
   l_signum LIKE t5a4a-split,
   l_years LIKE t5a4a-dlyyr.

l_date='20040229'.
l_years=3.
l_signum='+'.

CALL FUNCTION 'RP_CALC_DATE_IN_INTERVAL'
   EXPORTING
     date  =l_date
     days  =l_days
     months =l_months
     signum =l_signum
     years  =l_years
   IMPORTING
     calc_date=l_date.
}}}


{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagFunction]]