<!-- Version: 22 -->
<!-- Author: joeylee -->
[[PageOutline]]

# SD module
 * 和 [[SD]] Module 相關的資料。
 * [[Forecast]] => 銷售預測。
 * [[Master Data]] => 主檔資料。
 * [[ATP]] => 允諾可用量
 * [[DSO]] => 當日尚未付款的銷售金額 

# 基本流程
 * Sales Order -> Delivery -> Transfer Order -> Goods Issue -> Billing
## 客戶 (Customer Master)
### Tcode
  * [[XD02]] => 修改客戶主檔
  * [[VD52]] => Customer Material Information
  * [[OBB8]] => Terms of payment
  * [[OVSG]] => Incoterms

### Table
  * [[KNA1]] => 客戶主檔
  * [[KNB1]] => 客戶主檔 (Company Level)
  * [[KNMT]] => Customer-Material Info Record Data Table
  * [[KNVV]] => 客戶主檔 (銷售)
  * [[KNVP]] => 客戶主檔 (Partner Function)
  * [[KNKK]] => 客戶主檔信用管理﹕控制區域資料
  * [[ADRC]] => 地址﹝中央地址管理﹞

### Funciton
 * [[BAPI_CUSTMATINFO_GETLIST]] => 取得 Customer Material 的詳細資料

## 保留 (Reservation)

 * [[Reservation]]

### Tcode
  * [[MB1C]] => 建立保留文件
  * [[MB22]] => 更改保留文件

### Table
  * [[RESB]]
  * [[RKPF]]
  * [[MSEG]]

## 報價 (Quotation)
### Tcode
 * [[VA22]] => 更改報價單

## 契約 (Contract)

### Tcode
 * [[VA42]] => 修改契約


## 訂單 (Sales Order)
 * [[Consign]] => 寄銷
 * 訂單資料，共有三個階層，分別為 Header -> Item -> Schedule Line 
 * [[Text Item]] => 在 SO 上，沒有料號的 Item
 * [[RMA]] => Return Materiel Authorization，退貨授權

### Table
  * [[VBAK]] => 銷售文件 (Header)
  * [[VBAP]] => 銷售文件 (Item)
  * [[VBUP]] => Sales Document 的狀態 (Item Status)
  * [[VBUK]] => Sales Document 的狀態 (Header Status)
  * [[KONP]] => 條件 (Conditions for Item)
  * [[KONV]] => 條件 (Conditions for Transaction Data)
  * [[ADRC]] => 地址 (Addresses)
  * [[VBPA]] => 合作夥伴 (Partner)
  * [[VBFA]] => 文件流程 (Document Flow)
  * [[VBEP]] => 時程明細 (Schedule Line) 

### Tcode
  * [[VA02]] => 訂單資料
  * [[VA05]] => 查詢某客戶所有的 Sales Order

### Function
  * [[SD_PARTNER_READ]] => 取得 SD module 各文件的 Partner 資料
  * [[RV_PRICE_PRINT_HEAD]] => 取得 SD Header 的 Condition
  * [[RV_PRICE_PRINT_ITEM]] => 取得 SD Item 的 Condition
  * [[SD_ORGDATA_CHECK]] => 檢查 Sales Org. 相關的資料，和 [[VA01]] 的檢查功能一樣
  * [[DD_SHLP_CALL_FROM_DYNP]] => 可以用來做 Sales Org. 相關的 F4 功能，和 [[VA01]] 的功能一樣
  * [[BAPI_SALESORDER_CREATEFROMDAT1]] => 建立銷售訂單
  * [[BAPI_SALESORDER_CHANGE]] => 更改、刪除銷售訂單

## 出貨單 (Deliver Note)
* 在會計處理上，會有一暫時科目 ([[COGS]])

### Table
  * [[LIKP]] => 出貨單 (Header)
  * [[LIPS]] => 出貨單 (Item)
  * [[TVLK]] => 系統內所有 Delivery Types 的資料，在抓 [[VBFA]] (SD document flow) 時可用來做為判斷文件形態的參考。
  * [[T9L22]] => 被刪除的 Delivery Note (D/O) 的文件記錄

### Tcode
  * [[VL02N]] => 對客戶交貨 (Outbound Delivery)

### Function
  * [[SD_PARTNER_READ]] => 取得 SD module 各文件的 Partner 資料
  * [[FI_F4_ZTERM]] => Payment term 的 F4 功能。
## 撿貨單 (Transfer Order)
 * [[Transfer Order]]

### Tcode
  * [[LT02]] => 撿貨
## 實際出貨 (Post Goods Issue)
 * 實際出貨的動作，會在 [[MM module]] 中更動其庫存量。
 * [[PGI]] => [[Post Goods Issue]]
 * [[GI]] => Goods Issue

### Table
  * [[MKPF]] => 物料文件 (Header)
  * [[MSEG]] => 物料文件 (Item)
 
### Tcode
  * [[MB03]] => 檢視物料文件
  * [[VL02N]] => 對客戶交貨 (Outbound Delivery)
  * [[VL09]] => Reverse Post Good Issue

## 運輸成本 (Shipment Cost)
### Table
 * [[VFKP]]
 * [[VTTK]]

### Tcode
  * [[VI02]] => 運輸成本文件

## 向客戶請款 (Billing, Invoice)
 * [[Billing]]
 * 向客戶請款，開發票的動作。會在 [[FI module]] 中自動產生相對應的分錄。

### Table
  * [[VBRK]] => Billing 文件的 Header
  * [[VBRP]] => Billing 文件的 Item
  * [[BSAD]] => Customer 的 clear item (已結帳的資料)
  * [[BSID]] => Customer 的 open item (尚未結帳的資料)

### Tcode
  * [[VF02]] => 請款文件 (Billing Document)
  * [[VF11]] => 取消請款文件 (Cancel Billing Document)
  * [[FBL5N]] => 顯示客戶的 Invoices

### Function
  * [[SD_PARTNER_READ]] => 取得 SD module 各文件的 Partner 資料

## 其他，未整理 (Others)
 
 * [[LIV]]
 * [[Consign]]

### Table
  * [[KONH]]
  * [[KONP]]
  * [[KONV]]
  * [[EIKP]]






{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagDataIndex]]
 * [[wiki:tagDataIndex]]