<!-- Version: 2 -->
<!-- Author: joeylee -->
[[PageOutline]]

# Clear and Reverse
 * Clear 分為以下兩種方式：
  * [[Account Clearing]] => 沒有實際付款，只是設定此 Item 為 Cleared。
  * [[Posting with Clearing]] => 有實際付款。一般的結清是指此種方式，將 Open Item 的款項轉到不同的會計科目下。
   * [[Manual Payment]] => 自行輸入資料來做結清的動作
   * [[Auto Payment]] => 根據設定的資料，由系統自動結清
   * Standard => 全部結清
   * [[Partial]] => 部份結清，產生一個新的 open item ，待原本的 open item 全部結清時才一起轉為 cleared item
   * [[Residual]] => 部份結清，原來的 item 被結清，產生另一個新的 open item 


## Clear
 * Tcode
  * [[F-04]] => 輸入 Clear 的傳票。系統中最通用，最靈活的 Clearing 程式
  * [[F110]] => Auto Payment
  * [[F-53]] => 做 Vendor 的 Posting with Clearing
  * [[F-03]] => Account Clearing (Clear G/L Account)
  * [[F-32]] => Account Clearing (Clear Customer)
  * [[F-44]] => Account Clearing (Clear Vendor)
  * [[FBL1N]] => 供應商的往來帳目
  * [[OBB8]] => Terms of payment

 * Table
   * [[BSAD]] => Customer 的 clear item ( 已結帳的資料 )
   * [[BSAK]] => Vendor 的 clear item
   * [[BSAS]] => [[GL]] Account 的 cleared item
   * [[BSID]] => Customer 的 open item ( 尚未結帳的資料 ) 。
   * [[BSIK]] => Vendor 的 open item
   * [[BSIS]] => [[GL]] Account 的 open item
   * [[BSIM]] => 物料 (Material) 的 Open Item
   * [[BSE_CLR]] => 包含所有 clear 動作的傳票
   * [[FAGLFLEXA]] => 記錄總帳科目的詳細項目
   * [[REGUD]] => 只有付款所清帳的相關文件。

### Reverse
 * Tcode
  * [[FB08]] => 沖銷尚未結清的項目
  * [[FBRA]] => 沖銷已結清的項目
 
 * Function
  * [[CALL_FB08]] => 可用來模擬或執行 FB08 的功能。

### 查詢 open 或 cleared 的 item
 * Tcode
  * [[FBL1N]] => 供應商 (Vendor)
  * [[FBL3N]] => 總帳科目 (G/L Account)
  * [[FBL5N]] => 客戶 (Customer)
  * [[S_ALR_87012178]] => 可用來查詢某個時間點，客戶尚未付款的狀態，也就是系統內建的帳齡分析表。

### Function
 * [[BAPI_AR_ACC_GETBALANCEDITEMS]] => Customer account clearing transactions in a given time period


{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagDataIndex]]