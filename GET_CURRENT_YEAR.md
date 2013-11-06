<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
--------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# GET_CURRENT_YEAR
 * 取得所指定公司目前及上一期的會計年度

## EXPORTING
## IMPORTING
## TABLES
## EXCEPTIONS
## Attributes
## Methods
## Code
{{{#!abap
DATA: l_currm LIKE bkpf-monat,
   l_curry LIKE bkpf-gjahr,
   l_prevm LIKE bkpf-monat,
   l_prevy LIKE bkpf-gjahr.

CALL FUNCTION 'GET_CURRENT_YEAR'
   EXPORTING
     bukrs='SED1'
     date=sy-datum
   IMPORTING
     currm=l_currm
     curry=l_curry
     prevm=l_prevm
     prevy=l_prevy.
}}}



{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagFunction]]