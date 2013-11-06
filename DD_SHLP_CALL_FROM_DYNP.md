<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]

# DD_SHLP_CALL_FROM_DYNP
 * 可以用來做 Sales Org. 相關的 F4 功能，和 [[VA01]] 的功能一樣。
 * 要確定其他欄位是否有帶入值，否則不會有功能。建議還是直接用 [[VBAK]] 來做為 Screen 欄位，比較方便。

## EXPORTING
## IMPORTING
## TABLES
## EXCEPTIONS
## Attributes
## Methods

## Code
{{{#!abap
  DATA: wa_help LIKE help_info,
        it_dynselect LIKE dselc OCCURS 0 WITH HEADER LINE,
        it_dynvalue LIKE dval OCCURS 0 WITH HEADER LINE.

*-Help data
  CLEAR: wa_help.

  wa_help-program = sy-cprog.
  wa_help-dynpro = sy-dynnr.
  wa_help-tabname = 'VBAK'.
  wa_help-fieldname = 'VTWEG'.
  wa_help-dynprofld = 'ZJOEY_VBAK-VTWEG'.
  wa_help-dynpprog = sy-cprog.

*-DynSelect
  CLEAR: it_dynselect, it_dynselect[].
  it_dynselect-fldname = 'VKORG'.
  it_dynselect-fldinh = zjoey_vbak-vkorg.
  it_dynselect-dyfldname = 'ZJOEY_VBAK-VKORG'.
  APPEND it_dynselect.

  it_dynselect-fldname = 'VBAK'.
  it_dynselect-fldinh = zjoey_vbak-vtweg.
  it_dynselect-dyfldname = 'ZJOEY_VBAK-VTWEG'.
  APPEND it_dynselect.

  CALL FUNCTION 'DD_SHLP_CALL_FROM_DYNP'
    EXPORTING
      help_infos   = wa_help
    TABLES
      dynpselect   = it_dynselect
      dynpvaluetab = it_dynvalue.

}}}


{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagFunction]]