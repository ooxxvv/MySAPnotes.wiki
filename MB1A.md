<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]

# MB1A
 * Enter Goods Issue
 * 輸入發貨

# Features
 * 粗略估計，對生產訂單 261 發料，更改包括：物料主數據、訂單主數據、物料分類帳、物料憑證、會計憑證、成本對像等等。

# TCODE
# TABLE
 * 成本： 
  * [[COKEY]] => CO key sub-numbers / CO 碼次級編號 / HRKFT
  * [[COKA]] => CO Object/ Control Data for Cost Elements / 成本控制對像：成本要素控制數據 / KSTAR
 * 物料分類帳： 
  * [[MBEW]] => Material Valuation / 物料評估 / KALNR
  * [[CKMLHD]] => Material Ledger/ Header Record / 物料分類帳：標題記錄
  * [[CKMLPR]] => Material Ledger/ Prices / 物料分類帳：價格
  * [[CKMLPP]] => Material Ledger Period Totals Records Quantity / 物料分類帳期間匯總記錄數量
  * [[CKMLCR]] => Material Ledger/ Period Totals Records Values / 物料分類帳：期間匯總記錄值
  * [[CKMLPRKEKO]] => Material Ledger/ Cost Component Split (Header) for Prices / 物料分類帳; 價格的成本組件分割 (標題)

# FUNCTION, PROGRAM & CLASS
 * [[MB_UPDATE_TASKS]] => 物料主數據更新
 * [[MCF_STATISTICS_UPD_V2]] => Update of statistical data production
 * [[CKMS_POST_PERIOD_DELTA]] => 更新物料分類帳期間匯總記錄數量、價值
 * [[CKMS_POST_HEADER]] => 更新物料分類帳表頭部分
 * [[POST_DOCUMENT]] => 更新會計憑證
 * [[K_DOCUMENT_UPDATE]] => 更新成本對像數據

# USER EXIST
# BI CONTENT


{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagTcode]]