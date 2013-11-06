<!-- Version: 25 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
---------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# BASIS
 * 系統設定相關的 Tcode
 * [[STMS]] => 傳送 Package (Request)
 * [[Code20110827]] => 產生安裝過程中所需的 Solution Manager Key
 * 在 IDES 一裝完的時候，可用 IDADMIN/ides 來登入 Client 800

# 未歸類
 * [[OLE]] => 「OLE 2.0」的示範程式
 * [[SAINT]] => 安裝 Add-on
 * [[SCC3]] => 檢視 [[Client Copy]] 的紀錄
 * [[SCCL]] => Client Copy
 * [[SEARCH_SAP_MENU]] => 可用關鍵字或 Tcode 來搜尋在 SAP 首頁的 Menu
 * [[SM37]] => 觀看 background job 的狀況
 * [[SNOTE]] => 查看系統中有上的 Notes
 * [[SPAM]] => 升級 Support Package
 * [[STAT]] => 查看系統的相關 log (使用者、tcode、程式……) 
 * [[TSTC]] => Tcode 的相關資料
 * [[BAS]]
 * [[ALE]]
 * [[BMBC]]
 * [[BSP]]
 * [[BTE]]
 * [[LSMW]]
 * [[Tcode]]
 * [[XDF]]

# After Install
 * [[RZ10]] => 管理系統的 Profile


## 使用者 (User)

### 預設密碼
 * 如果是 Client 000/001，則 SAP* & DDIC 都是在安裝過程中所輸入的密碼
 * 如果是 IDES 中，除了 000/001 之外的其他 Client ，則 SAP* => 06071992 ，DDIC => 19920706
### Tcode
 * [[SM04]] => 踢系統中的 user
 * [[SM12]] => 管理 Lock Entries
 * [[SM50]] => 查看系統內 Process 的狀況
 * [[Authorization]] => 設定使用者權限
 * [[RSECADMIN]] => 管理 BW 的權限
 * [[SCC4]] => 管理 Client 的權限
 * [[PFCG]] => 設定 Role

### 把 user 的密碼複製到另一個 Client
{{{#!abap

TABLES: usr02.

SELECT SINGLE * 
  FROM USR02
  CLIENT SPECIFIED
  WHERE MANDT = '800'
    AND BNAME = 'SAP*'.

USR02-MANDT = '001'.
USR02-LTIME = SY-UZEIT.
USR02-BCDA1 = USR02-BCDA2 = USR02-BCDA3 = SY-DATUM.
USR02-BCDA4 = USR02-BCDA5 = SY-DATUM. 

UPDATE USR02 CLIENT SPECIFIED.


}}}
## 程式設計 (Program)
 * [[CATT]] => 測試工具
 * [[SCC1]] => 將 Request 複製到另一個 Client。
 * [[SCOT]] => 手動將系統中的 Mail 發出去。
 * [[SE03]] => 管理 Request 的 Object List
 * [[SE09]] => Request and Package
 * [[SE19]] => 管理 BADI
 * [[SE24]] => Class
 * [[SE30]] => 程式測試 (Performance)
 * [[SE37]] => Function
 * [[SE38]] => Report 
 * [[SE41]] => Menu Editor
 * [[SE43N]] => 建立 Menu
 * [[SE71]] => Layout Set
 * [[SE80]] => Online
 * [[SE91]] =>  管理 Message class
 * [[SE93]] => Maintain Transaction
 * [[SLG1]] => 程式的 Log
 * [[SMARTFORMS]] => Smart Form
 * [[ST05]] => 追蹤系統相關動作
 * [[ST22]] => 檢查程式當掉的記錄
 * [[STMS]] => Request and Package
 * [[TRDIR]] => 所有程式的相關資料

## 檔案 (File)
### Tcoe
  * [[CG3Z]] => Upload File => 上傳檔案
  * [[CG3Y]] => Download File => 下載檔案
  * [[AL11]] => 伺服器上的檔案

### Function
 * [[RSTXPDFT4]] => 將某個 spool 中的文件轉成 PDF 檔
## 列印 (Print)
 * Epson 2180c 無法支援太短的紙張，可換 570+ 或 570c 的驅動程式來支援。
 * [[Spool]]

### Tcode
  * [[SP01]] => Output Controller ( 管理在 [[Spool]] 中的文件)
  * [[SPAD]] => Spool Administration (印表機設定)
  * [[SE73]] => 字型管理
  * [[VOK2]] => 維護管理 Output Type 的設定

### Function
  * [[GET_PRINT_PARAMETERS]] => 呼叫列印時指定印表機的畫面。
  * [[SET_PRINT_PARAMETERS]] => 設定列印時的相關屬性，可用來控制 background job 時的列印行為
## 與外部系統的連接 (Connection)

### Tcode
 * [[SM59]] => 管理 Connection
 * [[SCOT]] => 管理 SAP 和外部系統的連結 (SAPconnect) ，例如 Email, Fax 等
 * [[SMGW]] => 查詢系統相關資訊 (例如 Host name, Host service……)
## Query
 * 參考：[[Query]]
 * Tcode
  * [[SQ01]] => 在功能區中產生 Query 表
  * [[SQ02]] => 生成功能區
  * [[SQ03]] => 對 Query 表分配用戶群組
  * [[SQVI]] => 單一用戶的簡易 Query
## Java
 * Test JDBC connection => http://<host>:<port>/TestJDBC_Web/TestJDBCPage.jsp
## 沒時間仔細看的資料 (NotYet)
 * 請見 => [[NotYet]]



{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagDataIndex]]