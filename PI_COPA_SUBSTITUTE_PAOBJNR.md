<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]

# PI_COPA_SUBSTITUTE_PAOBJNR
 * 用來捉取 [[FB02]] 中 Profitability Segment (Profit. Segment) 相關的值 。
 * 包含 Product hierarchy

## EXPORTING
 * I_ERKRS
  * LIKE TKA01-ERKRS
  * Operating concern
  * 可由 [[T001]] (Company Code) -> [[TKA02]] (Controlling Area) -> [[TKA01]] (Operating concern) 得到。

 * I_PAOBJNR
  * LIKE BSEG-PAOBJNR
  * Profitability Segment Number

## IMPORTING

## TABLES
 * T_CRITERIA
  * LIKE COPADATA
  * COPADATA-FNAM => 欄位名稱
  * COPADATA-FVAL => 欄位的值

## Code
{{{#!abap
DATA/ lt_criteria LIKE copadata OCCURS 0 WITH HEADER LINE,
    l_erkrs LIKE tka01-erkrs,
    l_paobjnr LIKE bseg-paobjnr,
    l_prdha LIKE mara-prdha.
 
 CALL FUNCTION 'PI_COPA_SUBSTITUTE_PAOBJNR'
  EXPORTING
   i_erkrs =l_erkrs
   i_paobjnr=l_paobjnr
  TABLES
   t_criteria=lt_criteria
  EXCEPTIONS
   error  =1
   OTHERS  =2.

 IF sy-subrc <> 0.
  MESSAGE i398(00) WITH 'Error Code/ ' sy-subrc .
  EXIT.
 ENDIF.

 READ TABLE lt_criteria WITH KEY fnam='PRDHA'.

 IF sy-subrc EQ 0.
  l_prdha=lt_criteria-fval.
 ELSE.
  l_prdha=space.
 ENDIF.
}}}

{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagFunction]]