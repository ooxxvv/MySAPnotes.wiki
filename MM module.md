<!-- Version: 22 -->
<!-- Author: joeylee -->
[[PageOutline]]

# MM module
 * [[MM]] module 相關的資料索引
 * [[ABC]] => 作業基礎成本計價


## 詢價單 (Requisition, PR)
 * 在 [[ME21N]] 的 Item -> Detail -> Confirmations 中的 (Order Acknowledgement) 要勾起來，否則會無法做 GR

### Tcode
  * [[ME51N]] => 建立請購單

### Table
  * [[EBAN]] => PR, Purchase Requisition
  * [[EBKN]] => PR Account Assignment

## 報價單 (RFQ)
 * [[RFQ]] => Request for Quotation

### Tcode
  * [[ME41]] => 建立 RFQ (Request For Quotation)
  * [[ME47]] => 維謢報價


## 合約 (Contract)
### Tcode
  * [[ME59N]] => 由請購單自動建立採購單
  * [[MRRL]] => 含後勤方面之發票驗證的評估式收貨結算 (ERS)
## 採購 (Purchase Order)
  * [[PO]]
  * [[Info record]] => 採購的價錢

### Tcode
 * [[ME2N]] => 採購單的報表
 * [[ME22N]] => 採購單 (New)
 * [[ME22]] => 採購單
 * [[ME12]] => 物料的採購價格 (Info recorder)
 * [[ME9F]] => 控制 PO 的 [[Message Output]] 狀態
 * [[OMF4]] => 設定 PO 單的輸入畫面 ( ME21N ) 

### Table
  * [[EKKO]] => 採購文件表頭
  * [[EKPO]] => 採購文件項目
  * [[EKBE]] => 採購文件的歷史資料 (此採購文件的相關記錄，例如 GR, IR … 等)
  * [[CDHDR]] => 更改記錄的 head
  * [[CDPOS]] => 更改記錄的 item
  * [[EKET]] => Schedule Line
  * [[KONV]] => Conditions (Transaction Data)
  * [[A018]] => 用來串到 Conditions 的 table
   * [[KONP]] => Conditions (Item)
   * [[KONH]] => Conditions (Head)
  * [[EINA]] => Material 的採購價格
  * [[EINE]] => Material 的採購價格 (Purchasing Organization Data)
## 收貨 (Goods Receipt)
  * [[GR]]

### Tcode
  * [[MIGO]] => 收貨
  * [[MB01]] => 收貨
  * [[MB1B]] => 收貨 (Stock transfer order)
  * [[ML81N]] => 如果是沒有實際的貨品 (例如服務)，則用此 Tcode 來做類似驗收的動作。
  * [[MMPV]] => 開物料帳

### Table
  * [[MKPF]] => 物料文件 (Header)
  * [[MSEG]] => 物料文件 (Item)
  * [[AUFM]] => 物料的相關記錄。是 [[MKPF]] [[MSEG]] 的精簡版。

### Other
||||||<bgcolor="#AACCFF">GR 時會產生 Accounting Document 的情況 ||
|| || PO amount <> 0 || PO amount=0 ||
||Standard Price=0|| 有 || 無 ||
||Standard Price <> 0|| 有 || 有 ||
||Moving Average=0|| 有 || 無 ||
||Moving Average <> 0|| 有 || 無 ||
## 發票 (Invoice)
  * [[Invoice]]
  * [[IR]]
  * [[LIV]]

### Tcode
 * [[MIRO]] => 輸入購貨發票
 * [[MIR4]] => 顯示發票文件
 * [[MIR7]] => 暫存購貨發票
 * [[MR8M]] => 取消發票文件
 * [[MIR6]] => 發票概觀
 * [[MRBR]] => 核發凍結的發票 (Release Blocked Invoices)
 * [[MCE7]] => 根據物料查詢發票總額

### Table
  * [[RBKP]] => 發票文件 (Header)
  * [[RSEG]] => 發票文件 (Item)


## 庫存 (Stock)
  * [[Stock]] => 庫存
  * [[Inventory]] => 庫存
  * [[Valuation Class]]
  * [[LCM]] => 成本與市價孰低法
  * [[PI]] => 盤點

### Tcode
  * [[MB5B]] => 查詢庫存 (Stock on Posting Date)
  * [[MB52]] => 查詢庫存 (Warehouse Level)
  * [[MB5L]] => 檢視庫存的金額
  * [[MB5T]] => 查詢在途庫存 (Display Stock in Transit )
  * [[MMBE]] => 查詢庫存 (Stock Overview/ Company Code/Plant/Storage Location/Batch )

### Table
  * [[MARD]] => 一般的庫存 (Storage Location)
  * [[MSLB]] => Vendor 特殊庫存
   * [[MSLBH]] => Vendor 特殊庫存的歷史資料
  * [[MSKU]] => Customer 特殊庫存
   * [[MSKUH]] => Customer 特殊庫存的歷史資料 
  * [[MCHB]] => 各批次 (Batch) 的庫存
   * [[MCHBH]] => 各批次 (Batch) 的庫存歷史資料
  * [[MBEW]] => 物料的存貨成本 (主要是金額的記錄)
   * [[MBEWH]] => 物料存貨的歷史記錄
  * [[EBEW]] => 物料中客戶所屬的物料庫存價值 ( Made to order ) 
  * [[MSKA]] => 銷售訂單庫存 (Made to Order)
## 物料分類帳 (Material Ledger)

### Table
 * [[CKMLHD]] => Material Ledger 的資料 (Header)

## 出貨 (Delivery)
  * [[Delivery]]

### Tcode
  * [[VL02N]] => 對客戶交貨

## 批次 (Batch)
### Tcode
 * [[MSC3N]] => 顯示批次

## 物料 (Material)
 * [[Material]]
 * [[Material Ledger]]
 * [[MRP]]
 * [[Code20080520]] => 物料主檔各欄位及 Description 的範例程式碼 => 


### Tcode
  * [[MM02]] => 管理物料主檔
  * [[MM06]] => 標示欲刪除之物料
  * [[MB02]] => 更改物料單據
  * [[MB51]] => 查詢物料相關單據
  * [[MB1A]] => 發料 ( [[GI]])
  * [[ME12]] => 物料的採購價格 ([[Info record]])
  * [[MM17]] => 可批次修改物料的某個欄位值
  * [[MMSC]] => 將物料指定到多個 Storage Location 中
  * [[ME03]] => 此物料是由那些供應商供應
  * [[VD52]] => Customer Material Information
  * [[MSC2N]] => 更改批次 (Batch)

### Table
  * [[MAKT]] => 物料說明 (Text)
  * [[MARA]] => 物料主檔
  * [[MARC]] => 物料的 Plant 資料
  * [[MARD]] => 物料的 Storage Location 資料
  * [[MARM]] => 物料計量單位
  * [[MARV]] => 物料控制記錄
  * [[MBEW]] => 物料的存貨成本 (主要是金額的記錄)
  * [[MBEWH]] => 物料存貨的歷史記錄
  * [[MCH1]] => Batch (Cross-Plant)
  * [[MCHA]] => Batch
  * [[MLAN]] => 物料稅種分類
  * [[MLGN]] => 物料和 Warehouse 之間的關係
  * [[MVKE]] => 物料銷售資料 (Sales Org. Level)

### Function
 * [[UNIT_CONVERSION]] => 單位換算
 * [[BAPI_CLASS_GETDETAIL]] => 取得 Classification 的資料
 * [[BAPI_GOODSMVT_CREATE]] => 庫存物料的凍結、解凍
 * [[BAPI_MATERIAL_GET_ALL]] => 用來取得 Material Master 的資料
 * [[BAPI_MATERIAL_SAVEDATA]] => 新增或修改 Material Master 。
 * [[CRS_MATERIAL_READ_ALL]] => 用來讀取 Material Master 的所有資料。
 * [[MD_CONVERT_MATERIAL_UNIT]] =>  Qty. conversion between alternative UoM and base UoM
 * [[UPDATE_MATERIAL_CLASSIFICATION]] => Update material from classification
 * [[VHUMISC_ROUND_TO_BASEUNIT_MULT]] => 將數量自動轉換為 Base unit
 * [[DOMAIN_VALUE_GET]] => 取得採購類型的 Description。


## 供應商 (Vendor)
  * [[Vendor]] => 供應商
  * [[One-time Vendor]] => 一次性供應商
  * [[Account Group]] => 將 Vendor (Vendor Account) 分類
  * [[Partner Schema]] => 將 [[Partner Function]] 分類

 === Tcode ===
  * [[MK02]] => 供應商主檔 (Purchasing Organization Level)
  * [[FK02]] => 供應商主檔 (Company Code Level )
  * [[XK02]] => 供應商主檔 (最常用)
  * [[MK05]] => Block 供應商
  * [[ME49]] => 比較供應商的報價
  * [[ME03]] => 此物料是由那些供應商供應

### Table
  * [[LFA1]] => 供應商主檔 (Client Level)
  * [[LFB1]] => 供應商主檔與公司代碼 (Company Code)
  * [[LFBK]] => 供應商主檔與銀行
  * [[LFBW]] => 供應商主檔記錄與稅
  * [[LFM1]] => 供應商與採購組織 (Purchasing Organization Level)
  * [[LFM2]] => 供應商主檔記錄：採購資料 (Plant & Vendor Subrange Level)
## AP (應付帳款)
 * 請參考 [[FI Module ClearAndReverse]]
 * 請參考 [[AP]]

## 其他主檔 (Master)
 
### Tcode
 * [[ME31K]] => 合約主檔
 * [[ME01]] => 物料的供應商清單 (Source List)
 * [[CUNI]] => 單位主檔

### Table
 * [[T024E]] => Purchasing Organization 主檔
 * [[EORD]] =>  物料的供應商清單 (Source List)

## 其他，未整理 (Others)
 * [[Movement Type]]
 * [[PG]] => Purchasing Group
 * [[Purchasing Organization]]

 * 相關單據和金流的關係
|| ||資訊||物流||金流||
||PO||Yes|| || ||
||GR|| ||Yes||Yes||
||LIV||Yes|| ||Yes||

 * 問題
  * 如何找出 Vendor 和 Material 的對應關係 ?










{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagDataIndex]]
 * [[wiki:tagDataIndex]]