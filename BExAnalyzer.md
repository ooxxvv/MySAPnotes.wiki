# BEx Analyzer
 * SAP BW 與 MS Excel 整合的報表工具

## Analyzer Authorization
 * 可以從標準的 S_RS* 的 Profile 為範本，但這些範本可能會少某些 Authorization Object ，需要手動新增或修改：
  * S_GUI => 61
  * S_RFC => 16, *, FUGR
  * S_USER_AGR => 01, 03
  * S_RS_AUTH => *

## Report
  * [[RSWB_ROLES_REORG]] => 是一支 Report ，用來查詢系統中 Workbook 與 Role 的連結狀況，可以用來刪除沒有連結的 Workbook

## Function
  * [[BX_FAVOS_ADD_TRANSACTION]] => 將 Workbook 連結到指定 User 的最愛

## Table
  * [[RSRWBINDEX]] => 記錄系統中 Workbook 的相關資訊