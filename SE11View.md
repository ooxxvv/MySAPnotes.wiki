<!-- Version: 2 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
--------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# SE11View
 * Dictionary/ Display View
 * 管理 View
 * 通常由 [[SE11]] 進入

# View Type
 * Extras -> Change View Type
  * Database view
   * 可選取多個table中的欄位並定義各table inner join的條件，再由條件過濾得到最終所要的資料。
   * 主要功能可使程式開發者在撰寫程式時可直接query此view而得到資料。
  * Projection view
   * 只允許定義一個table，並依需求選擇所要的欄位，供日後query資料用。
   * 使用者可直接由此projection view而非table來抓取所要的資料。
   * projection view的特點在於節省資料庫的存取buffer。
  * Maintenance view
   * 輸入一主要維護的table，並按其relation中所出現的table選擇加入所需的欄位。
   * 利用對該view進行新增、修改、刪除等動作取代直接對資料庫的動作(inner join)。
  * Help view
   * 輸入一個table為master table，並加入多個table以outer join的關係來組成此view。
   * 主要功能供search help用。

# Table maintenance
 1. Maint. Status -> Data Browser/Table View Maint.
  * 設成 ： X Display/Maintenance Allowed
 1. Utilities -> Table Maintenance Generator
  * 建立 Table Mainten，會連至 [[SE56]]
 1. 可透過 [[SM30]] 使用 Table Maintenance

{{{#!comment 
# TCODE
# TABLE
# FUNCTION, PROGRAM & CLASS
# USER EXIST
}}}

{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagDataIndex]]