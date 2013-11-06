<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
--------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# CURRENCY_CONVERTING_FACTOR
 * 用來取得 Currency Factor 的 Factor。

## 程式碼
{{{#!abap
FORM get_factor  USING    fi_waers
                 CHANGING fo_factor.

  DATA: l_tcurr  LIKE tcurr-tcurr,
        l_factor TYPE p DECIMALS 3.

  l_tcurr = fi_waers.

  CALL FUNCTION 'CURRENCY_CONVERTING_FACTOR'
    EXPORTING
      currency          = l_tcurr
    IMPORTING
      factor            = l_factor
    EXCEPTIONS
      too_many_decimals = 1.

  IF sy-subrc NE 0.
    fo_factor = 1.
  ELSE.
    fo_factor = l_factor.
  ENDIF.

ENDFORM.                    " GET_FACTOR
}}}

{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagFunction]]