<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
--------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# ENQUEUE
 * ENQUEUE ...
 * 用來呼叫 [[Lock Object]] ，並鎖定的函式。
 * 解除鎖定則呼叫 [[DEQUEUE]] 。

## EXPORTING
 * MODE_ ... => 指定 lock object 的鎖定型態，有 E ， X ， S 三種型態。
 * MANDT => SY-NAMDT 預設值
 * BUKRS => 要鎖定那些資料的某些欄位的值，如果'*'表示鎖定所有資料。
 * _SCOPE => 在 COMMIUT 時，鎖定的方式。預設值為 '2'
 * _COLLECT => 在此時先不 Lock 直到呼叫 [[FLUSH_ENQUEUE]] 時才 Lock 。










{{{#!comment
## EXPORTING
## IMPORTING
## TABLES
## EXCEPTIONS
## Attributes
## Methods
## Code
{{{#!abap
}}}
}}}


{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagFunction]]