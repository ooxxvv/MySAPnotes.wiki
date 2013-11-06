<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
--------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# SCOT
 * SAPconnect/ Administration (system status)
 * SAPconnect/ 管理 (系統狀態)

# Features
 * 管理 SAPconnect ，例如 Email, Fax 等。
 * 程式呼叫 [[SO_NEW_DOCUMENT_ATT_SEND_API1]] 這個 send mail 的 Function 後，系統只會將郵件送到這裡 ，要在這個 Tcode 中再把信寄出去。

## 設定 SMTP
 * Double Click 要設定的項目 (SMTP)
    attachment:scot010.jpg

 * 在跳出來的畫面中，只需設定三個欄位
  * Mail Host
  * Code Page
  * Supported address types 內的 Internet (按 Set 的按鈕後，在 Address Area 內輸入 「* 」)
    attachment:scot020.jpg
    attachment:scot030.jpg

 * 最後到 [[SU01 ]] 中維護 Logon User 的 Email Address ( Address -> Communication -> E-Mail ) 就算設定完成。

## 寄發信件
 * 發出的 Mail 會被送到 SAPp connect 內，顯示於 Waiting 的欄位內，此時可執行 Ctrl+ F7 (會跳出一個視窗，按下start繼續執行) 將 Waiting 的信件作真正的發出，成功寄出的信件會放置於 In transit 的欄位內
    attachment:scot040.jpg
{{{#!comment 
# TCODE
# TABLE
# FUNCTION, PROGRAM & CLASS
# USER EXIST
}}}

{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagTcode]]