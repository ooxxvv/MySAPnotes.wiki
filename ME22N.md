<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
--------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# ME22N
 * Change Purchase Order
 * 更改採購單
 * 建立 => [[ME21N]] ， 顯示 => [[ME23N]]

# Features
 * Item Details 
  * Invoice -> GR-Bsd IV (Goods-Receipt-Based IV) => 有選擇的話，表示需做完 GR 後才能做 LIV
   * 此部份的設定可由 Vendor 主檔 ( [[XK02]] ) 或 Info Record ( [[ME12]] ) 中設定
  * Confirmations -> Order Acknowledgment => 若是 Reference 詢價單 (Requisition) 來開 PO 單的話，則需選擇此部分，不然會無法做 GR

 * Order Type 
  * PO 單的型態
  * Framework order => 沒有 GR 的單子，直接就可做 IR

{{{#!comment 
# TCODE
# TABLE
# FUNCTION, PROGRAM & CLASS
# USER EXIST
}}}

{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagTcode]]