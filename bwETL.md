<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]

# bwETL
 * 和 BW ETL 相關的資料


# UD Connect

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





{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagDataIndex]]