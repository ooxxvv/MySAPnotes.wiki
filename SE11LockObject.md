<!-- Version: 2 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
---------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# SE11LockObject
 * Dictionary/ Display Lock Object

 * 為了資料的同步，其相關的鎖定機制。相當於資料庫中的鎖定。
 * 自訂的 Lock Object 以 「EZ」或「EY」做為開頭。
 * 由 [[SE11]] 進入此功能
 * 可用 [[SM12]] 列出使用者所使用的 Lock Object


 * Lock Mode
  * E
  * X
  * S
 
# Feature
 * GOTO -> Lock Modules
  * 建立時，系統會自動建立相關的 Function ，在程式用這些 Function 來使用此 Lock Object 。
  * 可找到以下開頭，後面加上 Lock Object 名稱的 Function 。
   * [[ENQUEUE]]
   * [[DEQUEUE]] 



{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagDataIndex]]