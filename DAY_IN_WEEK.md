<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
--------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# DAY_IN_WEEK
 * 用來算出所指定的日期為星期幾

## Code
{{{#!abap
DATA: l_wotnr TYPE p.

CALL FUNCTION 'DAY_IN_WEEK'
   EXPORTING
     datum=sy-datum
   IMPORTING
     wotnr=l_wotnr.
}}}






{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagFunction]]