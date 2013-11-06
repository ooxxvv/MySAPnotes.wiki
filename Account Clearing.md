<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
---------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# Account Clearing
 * 並無實際付款，只是將一正一反相同數字的 Item (同一個會計科目) 歸零，並設定這些 Item 為 [[Cleared Item]]。
 * 例如：Manually clearing an open invoice with a related credit memo and payment on account.
  * 供應商送來一張 [[Credit Memo]]，將之前的某張發票沖銷。
 * 在 SAP 系統中，Account Clearing 的會計傳票和 [[Revers]] 的會計傳票的不同。
  * Account Clearing => 傳票只會有 Header ，不會有任何 Item
   * 例外：不同的幣別，可能會有匯差的 Item
   * If line items from different business areas are part of the clearing procedure, the system may require clearing entries to balance the business areas.
  * Revers => 傳票會有 Header 與 Item
 * Tcode
  * [[F-03]] => Clear G/L Account
  * [[F-32]] => Clear Customer
  * [[F-44]] => Clear Vendor








{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagKeyWord]]