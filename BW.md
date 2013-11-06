<!-- Version: 29 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------------------------------------- 以上的部份是固定的，不要變動 ----------
--------------------------------------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] ----------
}}}
# BW
 * Business Warehouse

# Summary
 * [[DTP]] => Data Transfer Process
 * [[WebService]] => 和 Web Service 相關的資料
 * [[DataSource]] => 在 [[BI]] 或 [[BW]] 中用來表示資料來源
 * [[OLAP]]

 * 如果要讓 End Routine 一定可以把值帶入欄位，不受是否設為「No Update」的影響：
  * Ctl + Shift + F7

 * 如果要讓屬性可以在 Query 上當作一個 Dimension (和其他 InfoObject 同級) 的話，要在主檔中將屬性的 Type 設成「NAV」，並且在 Cube 中的瀏覽屬性中的「開/關」的選項勾起來。
  
 * 測試 UD Connect 所連接的外部 Database 的資料
  * http://Host:5xx00/TestJDBC_Web/TestJDBCPage.jsp 

 * 如果用 iView 連 BW 的 Tcode ，出現「error: service '?' unknown」的訊息，可能是 EP 上 System 的 「server port」設定的關係，可以改設下列的數值：
  * Load Balance: 3200
  * Single Application Server: 3600

 * 如果用 Multi-Provider 時，有時候 Query 會無法做 Suppress Zero 的功能，是因為其他 Cube 有值，造成 Query 判斷 Zero 時會有錯，可以用下列的方式強迫 Query 加總後再判斷：
  * Query Designer => Key Figures (or Structure) => Display (Properties) =>Suppress Zero => Structure As Group 拿掉

## Sub Page Index
 * [[bwQuery]] => Query 相關的資料
 * [[bwETL]] => ETL 相關資料
 * [[bwEnhancement]] => Enhancement 的相關資料
## Tcode
 * [[LBWE]] => 修改 BI Content (Source System)
 * [[LISTCUBE]] => 顯示 InfoCube 的資料
 * [[LISTSCHEMA]] => 顯示 InfoCube 的資料庫架構
 * [[MDXTEST]] => 測試 MDX 語法的 Tcode
 * [[RRMX]] => 測試 Analyzer
 * [[RSA1]] => BI 的主要設定
 * [[RSA3]] => 測試 BI Content 的 DataSource
 * [[RSA5]] => 安裝 BI Content 的 DataSource 
 * [[RSA6]] => 管理 BI Content 的 DataSource (Enhancement)
 * [[RSA7]] => 查看 Delta Queue 的狀態及資料
 * [[RSA9]] => Transfer Application Components
 * [[RSBBS]] => 設定 [[RRI]] 的功能
 * [[RSCUR]] => 管理 BW 匯率轉換類型
 * [[RSD1]] => Edit InfoObjects
 * [[RSECADMIN]] => 管理 BW 的權限
 * [[RSGLMP]] => 設定在 Transport 時，Source System 的 Mapping 關係
 * [[RSH1]] => 維護 Hierarchy
 * [[RSKC]] => 允許 BW 可以使用的特殊字元
 * [[RSO2]] => 建立 DataSource
 * [[RSPC]] => Process Chain Display Planning View
 * [[RSRDA]] => Real-Time Data Aquisistion Monitor
 * [[RSRT1]] => 測試 Query
 * [[RSRV]] => 檢查及修正 BW 物件的錯誤
 * [[RSUOM]] => 維護 Quantity Conversion 的 Rule type 
 * [[RSZC]] => Copy Query
 * [[RSZDELETE]] => 刪除 BW 的相關物件 (Query, Variable, Filter...)
 * [[SBIW]] => BW DataSource 的 IMG 設定
 * [[SLG1]] => BW 系統訊息的 Log

## Table
 * RSPCCHAINATTR => Process Chain 的相關主檔資料
 * RSPCCHAINT => Process Chain 的說明


# Function

 * [[SALP_CALC_DATE]] => 在 BW 系統上，計算日期的 Function
### Data Source
 * 出現 No active PSA table 時，應該是 DM 的相關 Data Source 沒有 Active，可以用下列兩支程式再 Active 一次
  * [[RSDS_DATASOURCE_ACTIVATE_ALL]]  => 7x datasource
  * [[RS_TRANSTRU_ACTIVATE_ALL]] => 3x datasource.
 * [[RSAR_PSA_CLEANUP_DIRECTORY]] => 把 PSA 中刪不掉的 Request 修復成可以刪除的狀態
 * [[RSAR_PSA_CLEANUP_DIRECTORY_MS]] => 把 PSA 中刪不掉的 Request 修復成可以刪除的狀態


### Query
   * BAPI_MDDATASET 開頭的 Function 可以下 MDX 語法
   * [[RSCRMBW_REPORT]] => 可以直接捉取 Query 的結果
   * [[CONVERSION_EXIT_GENID_INPUT]] => 取得 Query 的 Internal Name


### InfoProvider
 * RSDRD_DELETE_FACTS => Report (如果要用程式刪除 Cube 的資料)
 * [[RSDRD_SEL_DELETION]] => Function (依條件刪除 Info Provider 的資料)
 * [[RSDRI_INFOPROV_READ]] => 在 ABAP 程式中讀取 InfoProvider (InfoCube) 資料
 * [[SAP_CONVERT_NORMAL_TRANS]] => 把已經建立好的 Cube 改成 Retime Cube


### Process Chain
 * [[RSPC_API_CHAIN_START]] => 從程式中啟動 Process chain


# Source Code
 * 和 BI Module 相關的程式碼

 * [[Code20091203]] =>  利用 MDX 語法取得 Query 或 Cube 的資料 
 * [[Code20110525]] => 在 ABAP 程式中讀取 InfoProvider (InfoCube) 資料 (via )

### Source System
 * 如果在 Transfermation 要捉到 Source System 的值：

{{{#!abap
    DATA : l_ogsys(10) TYPE c,
           l_soursysid TYPE rssoursysid.

*---Source System
    l_ogsys = p_r_request->get_logsys( ).

*---Source System ID
    SELECT SINGLE soursysid
      INTO l_soursysid
      FROM rssoursystem
      WHERE logsys EQ l_ogsys.

    result = l_soursysid.
}}}

# Hierarchy
### Tcode
 * [[MCK1]] => 在 ERP 上建立自已的 Hierarchy (可自由選擇某個 Data Element 為基底)
 * [[BW10]] => 在 ERP 上產生 Data Source 來萃取 [[MCK1]] 所建立的 Hierarchy


# Authorization
 * 如果在執行 Process Chain 出現權限不足的訊息，請檢查 BWREMOTE (也就是 IMG 中所設定 BW 的 Background 執行 ID) 的權限
  * 至少要有這兩個 Profile => S_BI-WHM_RFC, S_BI-WX_RFC
### Tcode
 * [[RSECADMIN]] => 管理及分析權限

### Authozation Object
 * [[S_USER_AGR]] => 讓使用者可以使用存在 Role 底下的 Workbook

# Open Hub
### Function
 * [[RSBK_DEL_DTP_REQ_FROM_OHD]] => 刪除 Open Hub 的 Request 





{{{#!comment -------------------------------------------------- 以下的部份是固定的，不要變動 ----------
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagDataIndex]]