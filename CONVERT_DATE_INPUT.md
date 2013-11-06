<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
--------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# CONVERT_DATE_INPUT
 * 將日期字串 (例：30/12/2006) 轉成日期變數 (例：20061230)
 * 舊系統使用，建議改用 [[CONVERT_DATE_TO_INTERNAL]]

## Code
{{{#!abap
 DATA: l_date LIKE syst-datum,
    l_date_str(10) TYPE c.

  CALL FUNCTION 'CONVERT_DATE_INPUT'
     EXPORTING
       input          =l_date_str
       plausibility_check   ='X'
     IMPORTING
       output         =l_date
     EXCEPTIONS
       plausibility_check_failed=1
       wrong_format_in_input  =2
       OTHERS         =3.
  IF sy-subrc <> 0.
   MESSAGE ID SY-MSGID TYPE SY-MSGTY NUMBER SY-MSGNO
    WITH SY-MSGV1 SY-MSGV2 SY-MSGV3 SY-MSGV4.
  ENDIF.
}}}

{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagFunction]]