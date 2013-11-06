<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
--------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# TMP_GUI_BROWSE_FOR_FOLDER
  * 選擇 Local PC 上的資料夾 (只有路徑，不包含檔案名稱)

## Code
{{{#!abap
 PARAMETERS: p_pcpath LIKE rlgrap-filename DEFAULT 'C/\temp'.

 CALL FUNCTION 'TMP_GUI_BROWSE_FOR_FOLDER'
  EXPORTING
   initial_folder=p_pcpath
  IMPORTING
   selected_folder=p_pcpath
  EXCEPTIONS
   cntl_error  =1
   OTHERS    =2.
}}}

{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagFunction]]