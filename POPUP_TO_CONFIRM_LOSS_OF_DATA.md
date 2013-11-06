<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
--------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# POPUP_TO_CONFIRM_LOSS_OF_DATA
 * 資料尚未儲存但仍要跳離時使用, 包含兩列的問題文字, 顯示在含Yes, No兩個按鈕的對話小視窗 (對話窗上的說明文字固定為 Data will be lost)

## EXPORTING
 * defaultoption => 預設游標停留的按鈕 (DEFAULT 'Y')
 * textline1 => 第一列問題文字
 * textline2 => 第二列問題文字
 * titel => 對話窗的標題
 * start_column
  * Default 25
 * start_row
  * Default 6
 * cancel_display
  * Default 'X'

## IMPORTING
 * answer
  * "J"=user has confirmed the step
  * "N"=user has canceled the step

{{{#!comment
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