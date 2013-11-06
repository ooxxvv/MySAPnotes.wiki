<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
--------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# POPUP_TO_DECIDE_WITH_MESSAGE
 * 最多三列的說明文字及最多三列的問題文字, 顯示在含兩個自定按鈕及Cancel按鈕的對話小視窗

## EXPORTING
 * defaultoption => 預設游標停留的按鈕(DEFAULT '1')
 * diagnosetext1 => 第一列說明文字
 * diagnosetext2 => 第二列說明文字
 * diagnosetext3 => 第三列說明文字
 * textline1 => 第一列問題文字
 * textline2 => 第二列問題文字
 * textline3 => 第三列問題文字
 * text_option1 => 第一個按鈕上的文字
 * text_option2 => 第二個按鈕上的文字
 * titel => 對話窗的標題
 * start_column
  * Default 25
 * start_row
  * Default 6
 * cancel_display
  * Default 'X'

## IMPORTING
 * answer
  * "A"=user has chosen Cancel
  * "1"=user has chosen First Option
  * "2"=user has chosen Second Option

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