<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]

# SD_PARTNER_READ
 * 可取得以下 SD module 文件的 Partner 資料
  * Sales Order (Header, Item)
  * Deliver Note (Header, Item)
  * Billing Document (Header, Item)

## EXPORTING
## IMPORTING
 * F_VBELN => 文件號碼 (SO number, Billing number, DN number, ... )
 * OBJECT => Table 名稱，如果是要捉 SD module 文件的話，用預設值「VBPA」即可
## TABLES
## EXCEPTIONS
## Attributes
## Methods
## Code
{{{#!abap
}}}


{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagFunction]]