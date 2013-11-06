<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]

# BAPI_ACC_DOCUMENT_POST
 * Post FI document 的 BAPI
 * 由於是直接更新資料庫，所以一些系統上的 [[Enhancement]] 可能會失效
 * [[Field Status]] 設為隱藏的欄位也會塞值進去，如果將此欄為設為可見，則在系統中就會看見塞入的值，否則就只能用 [[SE16]] 來查詢其欄位值
  * 如果 [[Field Status]] 設為必輸的話，會檢查到這個條件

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