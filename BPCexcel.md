<!-- Version: 2 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
---------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}

# BPCexcel
 * 如果在選 Data 這個功能時出現錯誤，則目前有人說在 Server 上下此指令可以修正，但試過還是不行
  * REGSVR32 X:\PC_NW\Websrvr\web\bin\EN\OSoftResSvrZFP_EN.dll
  * Version: NW75
  * 後來重裝 Server，因為在安裝後，有手動去改 BPCsysadmin 的帳號，和當初安裝 Server 時所輸入的 BPCsysadmin 的帳號不同，造成執行 COM 的帳號還一直用安裝時的那個帳號執行，於是要重新安裝，重新指定新的帳號。這個的相關 Error 會在  Windows Server 的 System error  中。

 * 如果 Journal 無法存檔，則需進後台再執行一次 Journal Wizard 
  * 如果還是不行，檢查 Application Set 的 Parameter 中，是否有  Allow Structure Change 這個 Parameter ，如果沒有就新增



{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagDataIndex]]