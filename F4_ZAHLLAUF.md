<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]

# F4_ZAHLLAUF
 * 實作如同 [[F110]] 的執行日期及識別的 F4 功能。

## Code
### Run Date (LAUFD)
{{{#!abap
FORM f4_laufd .
  DATA: BEGIN OF lt_laufk OCCURS 1.
          INCLUDE STRUCTURE ilaufk.
  DATA: END OF lt_laufk.

  lt_laufk-laufk = space.
  lt_laufk-sign  = 'I'.
  APPEND lt_laufk.

  CALL FUNCTION 'F4_ZAHLLAUF'
    EXPORTING
      f1typ = 'D'
      f2nme = 'P_LAUFI'
    IMPORTING
      laufd = p_laufd
      laufi = p_laufi
    TABLES
      laufk = lt_laufk.

ENDFORM.                                                    " F4_LAUFD
}}}

### Identification (LAUFI)
{{{#!abap
FORM f4_laufi .
  DATA: BEGIN OF lt_laufk OCCURS 1.
          INCLUDE STRUCTURE ilaufk.
  DATA: END OF lt_laufk.

  lt_laufk-laufk = space.
  lt_laufk-sign  = 'I'.
  APPEND lt_laufk.

  CALL FUNCTION 'F4_ZAHLLAUF'
    EXPORTING
      f1typ = 'I'
      f2nme = 'P_LAUFD'
    IMPORTING
      laufd = p_laufd
      laufi = p_laufi
    TABLES
      laufk = lt_laufk.

ENDFORM.                                                    " F4_LAUFI
}}}

{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagFunction]]