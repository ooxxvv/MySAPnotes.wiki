<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
---------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# Table Maintenance
 * 簡易的維護 Table 資料的程式 。
 * 有時會稱之為 Table Maintenance 。

## 在建立 Table 時的設定
 * 請見 => [[SE11]]

## 建立 Table Maintain 的設定
 * 若發現在 PRD 上無法使用，出現 TK 430 的訊息，請做如下設定：
  *  Dialog Data Transport Detalis -> no, or user, recording routine
  *  Compare Flag -> Automatically Adjustable 


## 在 Table Maintain 中寫程式
 * Event
  * 05 (Creating a new entry) => 新增資料時，在按下 「Enter」後，會一筆一筆的檢查資料，並觸發此事件。

 * 系統變數
  * total => 整個 Table 的資料會放置到此 Internal table 中。
  * <table1> => Event 被觸發時，游標所指向的那一筆資料。
  * <table2> => Event 被觸發時，游標「將要」指向的那一筆資料 (下一筆資料)。

 * Screen
  * 若程式有改變值，則要用 <status>-upd_flag = 'X'. 來更新資料


## Lock 機制
 * [[VIEW_ENQUEUE]] => Lock 或 Unlock 都是用此 Function。

## View Cluster
  * [[SE54]] => 建立較複雜的 Table maintain

## Tcode
  * [[SE11]]  
  * [[SE55]]  
  * [[SM30]]  

{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagDataIndex]]