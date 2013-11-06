<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]

# DOMAIN_VALUE_GET
 * 取得物料主檔中「採購類型」的 Description 。

## EXPORTING
## IMPORTING
## TABLES
## EXCEPTIONS
## Attributes
## Methods
## Code
{{{#!abap
  DATA: l_donam LIKE dd07v-domname,
        l_doval LIKE dd07v-domvalue_l.

  MOVE: p_donam TO l_donam,
        p_doval TO l_doval.

  CALL FUNCTION 'DOMAIN_VALUE_GET'
    EXPORTING
      i_domname  = l_donam
      i_domvalue = l_doval
    IMPORTING
      e_ddtext   = p_dotxt
    EXCEPTIONS
      not_exist  = 1
      OTHERS     = 2.

  IF sy-subrc <> 0.
    CLEAR: p_dotxt.
  ENDIF.
}}}



{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagFunction]]