<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
--------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# UNIT_OF_MEASUREMENT_HELP
 * 基礎計量單位用的 Search Help

## EXPORTING
 * BUSINESS_UOM => 商業計量單位flag
   * 'X'
   * space

 * DIMID => 象限 (參照 [[DIMENSION_GET]] 或是 [[DIMENSION_GET_FOR_UNIT]] )

 * DISPLAY => 顯示旗標
   * space=可以選擇
   * 'X'=只顯示

 * LANGUAGE => 語言碼

 * SELECT_UNIT_EXTERN => 輸出內部單位或是外部單位
   * space=內部
   * <>space=外部

 * SELECT_UNIT_LONG => 輸出三位數或六位數單位
   * space=三位
   * <>space=六位

## IMPORTING
 * SELECT_UNIT => 回傳之基礎計量單位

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