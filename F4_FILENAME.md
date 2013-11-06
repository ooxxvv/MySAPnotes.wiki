<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
--------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# F4_FILENAME
 * 讓使用者可選擇檔案，傳回檔案路徑及檔名。
 * [[WS_FILENAME_GET]]

## EXPORTING (Import)
 * PROGRAM_NAME => SYST-CPROG
 * DYNPRO_NUMBER => SYST-DYNNR
 * FIELD_NAME => 要參考那個欄位的值做為起始位置。
## IMPORTING (Export)
 * FILE_NAME => 傳回的檔案路徑及檔名，變數型態為 IBIPPARMS-PATH
## TABLES
## EXCEPTIONS
## Attributes
## Methods
## Code
{{{#!abap
}}}


{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagFunction]]