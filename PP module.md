<!-- Version: 6 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
---------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# PP module
 * 和 [[PP]] Module 相關的資料
 * [[FG]] => 成品
 * [[MPS]] => 主生產排程
 * [[MRP]] => 物料需求計畫
 * [[Raw Material]] => 原料
 * [[SA]] => 半成品
 * [[WIP]] => 在製品
 * [[LIS]] => Logic information system

# 未分類
### Tcode
 * [[CS11]] => 展開 BOM / 逐層
 * [[CK11N]] => Costing Run
 * [[MD61]] => PIR
 * [[MD04]] => MRP
 * [[MD42]] => MPS => 單階
 * [[MD41]] => MPS => 多階
 * [[MD04]] => 是現在的狀況 (例如建完 SO 之就會馬上看到)
 * [[MD05]] => 最後一次跑完 MRP 的結果
 * [[MD73]] => 庫存, SO, 工單的沖銷關係

### Function
  * [[CCAP_ECN_CREATE]]
  * [[CS_BC_BOM_CHANGE_BATCH_INPUT]]
  * [[CS_BI_BOM_CREATE_BATCH_INPUT1]]

## 計劃獨立需求 (PIR)
 * [[PIR]] => 計劃獨立需求

### Tcode
 * [[MD62]] => 更改 PIR
 * [[MS64]] => 複製 PIR
## 工單 (Production Order)
 * [[PO]] => 製造工單 [[Manufacture Order]] ([[MO]])
 * [[Target Cost]] => 目標成本 (工單產生時所帶入的成本)。
 * [[Planned Cost]] => 計劃成本 (在工單中調整過後的成本)。
 * [[Actual Cost]] => 實際成本(Confirm 後的成本)。

### Tcode
 * [[CA02]] => 物料的標準 [[Routing]]
 * [[CO02]] => 生產訂單 ([[PO]])
 * [[CO14]] => Confirmation 生產訂單，也可以看到工單實際的 Routing
 * [[CK13N]] => 在新增工單時所定的 Routing
 * [[COOIS]] => 生產訂單資訊系統
 * [[COOISPI]] => 製程單資訊系統
 * [[KB21N]] => 將成本手動分配給工單。

### Table
 * [[AUFK]] => 工單主檔 (有些資料會在 [[AFKO]] 這個 Table 中)
 * [[AFKO]] => 工單 Header
 * [[AFPO]] => 工單 Item
 * [[CAUFV]] =>  [[AFKO]] [[AUFK]] 的 VIEW
 * [[AUFM]] => 工單相關的物料文件。
 * [[JEST]] => 工單狀態 (目前啟用中的狀態)
 * [[JCDS]] => 工單狀態 (歷史記錄)
 * [[JSTO]] => 狀態物件資訊
 * [[TJ02T]] => 工單各狀態的 Text

 * [[AFVC]] => Routing 的相關資料
 * [[AFRU]] => Confirm 的相關資料 (有報工才有)
 * [[AFVV]] => 實際和標準工時的資料 (沒報工的確認資料也會有)

### Function
 * [[STATUS_TEXT_EDIT]]
 * [[CARO_ROUTING_READ]] => 用來讀取工單的 Routing (也就是 [[CK13N]] 的 Routing)。
## Product Group
### Tcode
  * [[MC86]]
## 料表 (BOM)
 * Bill Of Material => 物料清單
 * 請見 [[BOM]]



{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagDataIndex]]
 * [[wiki:tagDataIndex]]