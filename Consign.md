<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
---------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# Consign
 * Consignment
 * 寄銷

# 在  SAP 中的實做流程
 * 是利用 Sales Order 的 Document Type 來實做出貨的流程。

  1. 先用 KB (Consignment Fill-up) 將貨指定給客戶。
   * 此張 [[SO]] 的後續只會有 [[DO]]。
   * 貨還在自已公司的倉庫裡。
  
  1. 實際出貨時用 KE (Consignment Issue) 來出貨給客戶。
    * 此張 [[SO]] 會有 [[DO]] 及 [[Billing]]。
    * 貨運到客戶的倉庫裡。

  1. 退貨時用 KR (Consignment Returns) 將貨運回來。
    * 此時可能會有 Create Memo。
    * 貨從客戶的倉庫裡運回。

  1. 最後用 KA (Consignment Pick-up) 將貨指定回自已的庫存。
   * 貨只是在自已公司內移動。
 
# 系統相關資訊
 * Tcode
  * [[MMBE]]

 * Table
  * [[MARD]]






{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagKeyWord]]