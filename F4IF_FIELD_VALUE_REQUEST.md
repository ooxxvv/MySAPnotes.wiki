<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
--------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# F4IF_FIELD_VALUE_REQUEST
 * F4 help for fields that are only known at runtime
 * 在程式中動態呼叫 dictionary 中某個 table 的 field 所定義的 search help 。

## Code
{{{#!abap
 CALL FUNCTION 'F4IF_FIELD_VALUE_REQUEST'
  EXPORTING
   tabname     ='MARA'
   fieldname    ='MATKL'
   dynpprog    =sy-repid
   dynpnr     =sy-dynnr
   dynprofield   ='MARA-MATKL'
  EXCEPTIONS
   field_not_found =1
   no_help_for_field=2
   inconsistent_help=3
   no_values_found =4
   OTHERS     =5.
}}}

{{{#!comment
## EXPORTING
## IMPORTING
## TABLES
## EXCEPTIONS
## Attributes
## Methods
## Code
{{{#!abap
}}}
}}}


{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagFunction]]