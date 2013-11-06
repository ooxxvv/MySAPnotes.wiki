<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
--------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# POPUP_TO_CONFIRM
 * Standard Dialog Popup

 * 新版建議使用的 POPUP 視窗 Function

## Code
{{{#!abap
FORM confirm_delete .
  DATA: l_answer TYPE c.

*-Confirm
  CALL FUNCTION 'POPUP_TO_CONFIRM'
    EXPORTING
      text_question  = text-m03
    IMPORTING
      answer         = l_answer
    EXCEPTIONS
      text_not_found = 1
      OTHERS         = 2.
  IF sy-subrc <> 0.
    MESSAGE ID sy-msgid TYPE sy-msgty NUMBER sy-msgno
            WITH sy-msgv1 sy-msgv2 sy-msgv3 sy-msgv4.
    STOP.
  ENDIF.

  IF l_answer NE '1'.
    STOP.
  ENDIF.
}}}

{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagFunction]]