<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]
# ME51N
 * Create Purchase Requisition
 * 建立請購單

# Features
 * 更改 => [[ME52N]], 顯示 => [[ME53N]]
 * 若 PO 單是 Reference 在此 Tcode 所產生的請購單，則 PO 單 ([[ME21N]]) 的 Item -> Detail -> Confirmations 中的 (order acknowledgement) 要勾起來，否則會無法做 GR


{{{#!comment 
# TCODE
# TABLE
# FUNCTION, PROGRAM & CLASS
# USER EXIST
# BI CONTENT
}}}

{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagTcode]]