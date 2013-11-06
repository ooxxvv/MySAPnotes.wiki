<!-- Version: 8 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment
-------------------------------------------------- 以上的部份是固定的，不要變動 ----------
-------------------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] ----------
}}}
# BCS

## Tcode
 * [[UCWB]] => Consolidation Workbench
 * [[UCMON]] => Consolidation Monitor

## Error Fix
 * TSV_TNEW_PAGE_ALLOC_FAILED
  * 調整 Profile 裡的 abap/shared_objects_size_MB 到 100 MB ~ 200 MB
   * 參考 Note 741864
 * 如果在 UCWB 這個 Tcode 出現 Lock table overflow 的訊息
  * 調整 Profile 裡的 enque/table_size 到 20000 
# Consolidation Functions

## Consolidation of Investments
#### Settings -> Location of Values
 * 用來設定那些「長期投資」及「股東權益」科目與「Movement Type」 要沖銷。

#### Settings -> Equity


# Consolidation Master Data
 * 最好新增一個  Info Area 來放置 BCS 要 Addon 的 InfoObjects 
 * 應該要換掉的 InfoObject (因為可能會和系統標準混在一起，不容易分別)
  * 0COMPANY




{{{#!comment
-------------------------------------------------- 以下的部份是固定的，不要變動 ----------
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagDataIndex]]