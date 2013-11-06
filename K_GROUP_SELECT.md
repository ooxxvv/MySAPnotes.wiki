<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
--------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# K_GROUP_SELECT
 * 用來產生 Cost-object groups 的 Search Help (F4) 的列表

## EXPORTING

## IMPORTING
 * CLASS => Class, for cost centers
  * Profit center area ([[CEPC]] - KHINR) => '0106'

## TABLES
## EXCEPTIONS
## Attributes
## Methods
## Code
{{{#!abap
 DATA: l_set_name(12) TYPE c.

 CALL FUNCTION 'K_GROUP_SELECT'
    EXPORTING
      class    ='0106'
      field_name ='YFIB0037_3-KHINR'
    IMPORTING
      set_name  =l_set_name
    EXCEPTIONS
      no_set_picked=1.

 IF sy-subrc NE 0.
  yfib0037_3-khinr=space.
 ELSE.
  yfib0037_3-khinr=l_set_name.
 ENDIF.

}}}



{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagFunction]]