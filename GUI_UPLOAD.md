<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
--------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# GUI_UPLOAD
 * 將所指定的檔案內容存入所指定的 internal table 中。

## EXPORTING
 * FILENAME
  * TYPE string
  * 檔案名稱，其變數型態必需為 string 
 * FILETYPE => 資料型態
   * ASC -> 純文字(預設)
   * BIN -> 位元型態
 * HAS_FIELD_SEPARATOR => 用來指定分隔欄位的符號
  * 可用 「#」 來代表 「tab鍵」，且檔案中如果有「#」不會被誤判為分隔符號。

## TABLES
 * DATA_TAB
  * 一行文字為一筆資料，由型態為 string 的 line 所組成的 internal table 

{{{#!comment
## IMPORTING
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