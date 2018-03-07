# bwETL
 * 和 BW ETL 相關的資料

### Summary
 * 如果要讓 End Routine 一定可以把值帶入欄位，不受是否設為「No Update」的影響：
  * Ctl + Shift + F
 * 如果資料有漏或者是資料一直無法從 ERP 送到 BW 的 PSA，可以到 ERP 上的 Tcode 去強制送出資料
  * [[SM58]]: 強制送出 iDoc 的資料

# 特殊字元
* 請見 [[RSKC]]

# UD Connect
 * 測試 UD Connect 所連接的外部 Database 的資料
  * http://Host:5xx00/TestJDBC_Web/TestJDBCPage.jsp 

### 設定流程
 1. JAVA server
  * 執行 go.dat
  * 在 Server => Service => JDBC Connector
   * Create 新的 Drivers
  * 在 Server => Service => JCo RFC Provider
   * Program ID => 自訂，全部大寫，但要記住
   * Getway Host, Service => SAP 
 1. BW server
  * sap user 自建 user => j2ee_remote
   * System user
   * Profile => S_BI ????
 1. BW server
  * 建立 RFC
   * TCP/IP connection
   * Spectial Options => Timeout Inactive 要勾選
 1. JAVA server
  * 在 Server => Service => Connector Container Copy 一個出來改
   * Resource Adapter => 指定 Driver(library:剛才的 Driver 名稱)
   * Managed Connection Factory => Properties => 指定路徑及各項參數

## Tcode
 * [[LBWG]] => 刪除 Setup Table 的資料
 * [[NPRT]] => 查詢 Fill Setup Table 的記錄
