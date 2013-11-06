<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
--------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# POPUP_TO_SELECT_MONTH
 * 會出現一個只選擇年份及月份的彈跳式視窗

## EXPORTING
 * actual_month => 視窗一出現時要帶入的月份

## IMPORTING
 * selected_month => 要把月份傳入哪一個變數
  * 輸出的格式為 YYYYMM

## TABLES
## EXCEPTIONS
## Attributes
## Methods
## Code
{{{#!abap
PARAMETERS: p_fcurr LIKE isellist-month DEFAULT sy-datum(6).

AT SELECTION-SCREEN ON VALUE-REQUEST FOR p_fcurr.
 CALL FUNCTION 'POPUP_TO_SELECT_MONTH'
    EXPORTING
      actual_month       =sy-datum(6)
    IMPORTING
      selected_month      =p_fcurr
    EXCEPTIONS
      factory_calendar_not_found=1
      holiday_calendar_not_found=2
      month_not_found     =3
      OTHERS          =4.
 IF sy-subrc <> 0.
  p_fcurr=sy-datum(6).
 ENDIF.
}}}


{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagFunction]]