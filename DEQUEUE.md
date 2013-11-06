<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
--------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# DEQUEUE
 * DEQUEUE ...
 * 視不同的 [[Lock Object]] 而有不同的結尾。
 * 用來解除 [[Lock Object]] 的鎖定。
 * 鎖定則呼叫 [[ENQUEUE]] 。
 * 這是用來 Unlock 特定的資料，如果只是要 Unlock 這個 User 底下所有的 LUW，可用 [[DEQUEUE_ALL]]。

## EXPORTING
 * MODE_ ... => 指定 lock object 的鎖定型態，有 E ， X ， S 三種型態。
 * MANDT => SY-NAMDT 預設值
 * BUKRS => 要鎖定那些資料的某些欄位的值，如果'*'表示鎖定所有資料。
 * _SCOPE => 在 COMMIUT 時，鎖定的方式。預設值為 '2'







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