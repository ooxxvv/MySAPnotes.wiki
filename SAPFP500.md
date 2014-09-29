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
