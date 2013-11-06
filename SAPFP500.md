<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
--------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# SAPFP500
 * 包含了許多日期運算相關的 PERFORM 的程式，並不是一個 Function 。
 * 可用 [[SE80]] 來查看此程式的相關資料。
 * Report

## PERFORM
 * LAST_DAY_IN_MONTH => 捉取月份的最後一天

## Code
{{{#!abap
DATA: l_datum LIKE sy-datum.

PERFORM last_day_in_month(sapfp500) USING sy-datum  "輸入日期變數
                     l_datum . "輸出日期變數
}}}



{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagFunction]]