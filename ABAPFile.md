<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
---------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# ABAPFile
 * Server 上的檔案是用 Dataset 來操作
  * [[OPEN DATASET]]

 * Tcode
  * [[AL11]] => 查看 server 上所存放的檔案

 * Function
  * [[GUI_DOWNLOAD]] => 將 internal table 的資料下載到 local 端
  * [[GUI_UPLOAD]] => 從PC上傳檔案到 internal table 中
  * [[GUI_CREATE_DIRECTORY]] => 在 PC 上建立目錄
  * [[GUI_REMOVE_DIRECTORY]] => 刪除 PC 上的目錄
  * [[GUI_DELETE_FILE]] => 刪除 PC 上的檔案
  * [[GUI_EXEC]] => 執行 PC 上的程式
  * [[GUI_RUN]] => 運行 PC 上的程式（ShellExecute）
  * [[GUI_GET_DESKTOP_INFO]] => 得到 local 端的系統信息
  * [[TMP_GUI_BROWSE_FOR_FOLDER]] => 選擇 Local PC 上的資料夾 (只有路徑，不包含檔案名稱)
  * [[ALSM_EXCEL_TO_INTERNAL_TABLE]] => 將 excel 的資料存入 internal table 中。
  * [[EPS_GET_DIRECTORY_LISTING]] => 用來取得 Server 上某個目錄下的所有檔案名稱。

## 強迫 Excel 把數字當字串顯示
 * 把欄位內容寫成 「="123"」的樣子即可

## 用 OLE 的方式讀寫 Excel 檔案
 * [[Code20080827]] => 用 OLE 的方式讀取 Excel 檔案

{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagDataIndex]]