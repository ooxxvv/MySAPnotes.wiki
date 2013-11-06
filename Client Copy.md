<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
---------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# Client Copy
 1. Create a new record for new client
  * 進入 [[SCC4]] ， 切換到 Change 狀態，新建一個新 Client 記錄，如 800
 1. Logon new client
  * 登錄到新建的 Client ，其用戶名與密碼分別為SAP*及PASS
 1. Local copy
  * 進入 [[SCCL]] ， 輸入一個已經存在的 Client 號碼作為 Source Client ，點擊 Schedule as background job 或 Start immediately 進行client copy, 如果是測試，可以選 Test Run 
  * client copy 完成以後，新建的 client 中的用戶名與密碼會被源系統中的記錄所覆蓋
 1. Client Copy Log
  * 進入 [[SCC3]] 選中相應的記錄，則可以查看 client copy 日誌。

# 說明
 * 如果在進行 client copy 時出現以下樣式的錯誤信息，一般是 Tablespace 空間不足引起的，可以按 《Tablespace擴展手冊》中的方法擴展( http///sapimg.itpub.net/post/17072/219313)。


    2002/01/02 Copy/delete tables from a client
    --------------------------------------------------------------------------
    
    Table Number of entries Size Time
    INS DEL Total Function KBYTE SEC
    --------------------------------------------------------------------------
    
    ERROR/ Write error in client/ 800 DB error, see Syslog table T5C2H
    ERROR/ Write error in client/ 800 DB error, see Syslog table T5C2H
    ERROR/ Write error in client/ 800 DB error, see Syslog table T5C2H
    ERROR/ Write error in client/ 800 DB error, see Syslog table T5C2H
    ERROR/ Write error in client/ 800 DB error, see Syslog table T5C2H
    ERROR/ Write error in client/ 800 DB error, see Syslog table T5C2H
    ERROR/ Write error in client/ 800 DB error, see Syslog table T5CAD
    ERROR/ Write error in client/ 800 DB error, see Syslog table T5CAG
    

{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagDataIndex]]