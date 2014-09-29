# GUI_UPLOAD
 * 將所指定的檔案內容存入所指定的 internal table 中
 * 可以用 [[RSDS_CONVERT_CSV]] 這個 Function 來分割 CSV 字串 (在 BW 上也可以用)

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
