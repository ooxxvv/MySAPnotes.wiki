<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]

# STATUS_TEXT_EDIT
 * Read Object Status (JSTO and JEST)
 * 讀取 [[Production Order]] 的狀態

## Code
{{{#!abap
DATA: l_objnr LIKE afko-objnr

CALL FUNCTION 'STATUS_TEXT_EDIT'
 EXPORTING
  flg_user_stat ='X'
  objnr     =l_objnr
  only_active  ='X'
  spras     =sy-langu
 IMPORTING
  line      =ls_statu
 EXCEPTIONS
  object_not_found=01.

}}}


{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagFunction]]