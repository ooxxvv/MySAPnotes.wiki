<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
--------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# REUSE_ALV_COMMENTARY_WRITE
 * 在 ALV 已被執行的狀態下加入資料

## EXPORTING (Import)
 * it_list_commentary
  * TYPE slis_t_listheader
  * 是個 internal table 型態的變數，但沒有 Header line
## IMPORTING (Export)
## TABLES
## EXCEPTIONS
## Attributes
## Methods
## Code
{{{#!abap

 DATA: lt_header TYPE slis_t_listheader,
       lw_header TYPE slis_listheader.

*---set top-of-page of ALV
 lw_header-typ = 'A'.
 CONCATENATE text-h01 p_bukrs INTO lw_header-info.
 APPEND lw_header TO lt_header.

 lw_header-typ = 'A'.
 CONCATENATE text-h02 p_date INTO lw_header-info.
 APPEND lw_header TO lt_header.

 CALL FUNCTION 'REUSE_ALV_COMMENTARY_WRITE'
  EXPORTING
   it_list_commentary = lt_header.
}}}


{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagFunction]]