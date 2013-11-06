<!-- Version: 10 -->
<!-- Author: joeylee -->
[[PageOutline]]

# CO module
 * 和 [[CO]] 相關的訊息
 * 各主要 Table 的關係 => [[FiCoTables]]
 * [[Controlling Area]]
 * [[Job Costing]] => 分批成本制 (適用於訂單式生產)
 * [[Process Costing]] => 分步成本制  (適用於連續式生產)
 * [[Backflush Costing]] => 逆溯成本制  (適用於及時式生產 - [[JIT]])
 * [[ABC]] => 作業基礎成本計價 (Activity Based Costing)
 * [[Variable Costing]] => 變動成本法，直接成本法。
 * [[Cost Behavior Analysis]] => 成本習性分析。
 * [[Actual Costing]] => 實際成本。
 * [[Overhead]] => 經常費用 （如機台折舊…）

## 主檔 (Master Data)
 * [[Controlling Area]]
 * [[Operating Concern]]
 * [[Cost Element]]
 * [[Cost Center]]
 * [[Activity Type]]
 * [[Statistic Key Figures]]
 * [[Internal Order]]
 * [[Profit Center]]
 * [[Profitability Segments]]

### Tcode
 * [[OKTZ]] => 成本要素和成本元件的關係。

### Table
 * [[TKA01]] => 成本控制範圍
  * Controlling Area 和 Operating Concern 的關係。
 * [[TKA02]] => Controlling area 和 Company code 的對應關係
 * [[T001]] => Company code 和 Plant 的對應關係
 * [[T001K]] => 評價範圍 ([[Valuation area]]) 主檔
 * [[T001W]] => 工廠主檔
 * [[T001K]] => Company code 和 Valuation Area 的對應關係
 * [[T025]] => 評價類型 ([[Valuation Class]]) 主檔
 * [[TRWCA]] => 指定在FI CO 模組在那幾個會計年度中有用
 * [[CEPCT]] => 利潤中心內文
 * [[TWEWT]] => 外部物料群組的說明
 * [[CSKS]] => Cost center 主檔

### Function
 * [[G_SET_LIST_SELECT]] => 用來抓 Profit center group, Cost center group … 等。
  * 需配合 [[K_HIERARCHY_TABLES_READ]] 這個 Function


## 交易資料 (Transaction Data)

### Tcode
 * [[CK13N]] => 列出成本估算的結果
 * [[CKM3]] => 物料價格分析
 * [[KE24]] => 列出實際項目
 * [[KP06]] => CO 模組的預算輸入

### Table
  * CO 的交易資料存放在建立 Operation concern 時所產生的 Table 中。
   * 這些 Table 都是以 [[CE]] 開頭，請見 => [[Operating Concern]]
 * [[COVP]] => CO 物件：行項目（按期間和文件表頭）
 * [[CKMLCR]] => 依照選取的成本估算號碼抓取月加權平均值
 * [[CKMLHD]] => 以物料及評價範圍抓取成本估算號碼(MTS/MTO)
 * [[CAUFV]] => 以工單單號查詢該異動資料耗用於生產哪個物料
 * [[COEP]] => CO 物件：行項目（按期間）
 * [[COSP]] => 成本總計 - 外部過帳
 * [[COSS]] => 成本總計－內部過帳
 * [[KEKO]] => 成本估算 ([[CK13N]]) 的表頭資料
 * [[CE]] => CE開頭的 Table，共有四個，CE1，CE2，CE3，CE4

### Function
 * [[MLCCS_KEPH_MLCD_READ]] => 期初、期末的金額(料、工、費), 數量。
 * [[CKM8N_DOCUMENT_REPORT]] => 異動資料: 數量, 金額, 價差(價格差異、匯率差異)。
 * [[CKM8N_DOCUMENT_REPORT_CCS]] => 料，工，費。
 * [[BAPI_COPAQUERY_GETCOST_ACTDATA]] => 用來捉 [[KE24]] 的資料。
## 成本計算表 (Costing Sheet)
### Tcode
 * [[S_ALR_87008180]] => 檢視 Quantity-based overhead 
 * [[S_ALR_87013611]] => 檢視 實際/計劃/差異 的金額
 * [[KOB1]] => 檢視實際成本的明細項目
 * [[KZS2]] => 成本計算表


## 副模組 (Sub Module)
### CO 的副模組
 * CCA => Cost Center Accounting => 成本中心會計
 * IOA => Internal Order Accounting => 內部訂單會計
 * ABC => Activity-Based costing => 作業成本制
 * PCC => Product Cost Controlling => 產品成本控制
 * PA => Profitability Analysis => 獲利能力分析
 * PCA => Profit Center Accounting => 利潤中心會計

### 管理會計和 SAP 各模組的關係
||<rowbgcolor="#CCCCCC">分類||管理會計 (中文)||管理會計 (英文)||SAP 相關模組||
||產品成本||分批成本制||Job Costing||CO||
|| ||分步成本制||Process Costing||CO||
|| ||逆溯成本制||Backflush Costing||CO||
|| ||作業成本制||Activity-Based Costing (ABC)||ABC (in CO), MM, PP, SD, HR||
|| ||成本分攤||Cost Allocations||CO||
|| ||成本習性分析||Cost Behavior Analysis||CO||
|| ||直接成本法||Variable Costing||CO||
||管理規劃與控制||成本數量利潤分析||Cost-Volume-Profit Analysis||CO, MM, PP, SD||
|| ||標準成本制||Standard Costing||CO ||
|| ||預算編制||Budgeting||CO, FI, MM, PP, SD, HR||
|| ||責任會計||Responsibility Accounting||CCA (in CO)||
|| ||市場區隔報表||Segment Reporting||PA (in CO)||
|| ||績效衡量||Performance Measurement||FI, CO (財務性指標) MM, PP, SD (非財務性指標)||
|| ||存貨規劃與控制||Inventory Planning and Control||CO, MM||
|| ||品質成本控制||Quality Cost Control||CCA, IOA, ABC(in CO), QM||
||管理決策||產品訂價||Product Pricing||PC (in CO)||
|| ||移轉計價||Transfer Pricing||CCA, ABC, PCA(in CO)||
|| ||短期決策分析||Short-Term Decision Analysis||FI, CO, MM, PP, SD, HR||
|| ||資本支出決策||Capital Budgeting||FI, CO, MM, PP, SD, HR||
## 其他 (Others)
### Tcode
 * [[KB21N]] => 將成本手動分配給工單。

### Function
 * [[BAPI_ACC_ACTIVITY_ALLOC_POST]] => 輸入 Activity 到工單 ([[KB21N]] 的功能)








{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagDataIndex]]
 * [[wiki:tagDataIndex]]