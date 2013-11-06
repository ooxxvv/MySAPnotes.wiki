<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]

# NET_DUE_DATE_GET
 * 計算 Net Due Date
 * 類似的 Function
  * [[DETERMINE_DUE_DATE]]

## Code
{{{#!abap
DATA/ lw_bseg like bseg,
       l_fdtag LIKE bseg-fdtag.

CALL FUNCTION 'NET_DUE_DATE_GET'
    EXPORTING
      i_zfbdt=lw_bseg-zfbdt
      i_zbd1t=lw_bseg-zbd1t
      i_zbd2t=lw_bseg-zbd2t
      i_zbd3t=lw_bseg-zbd3t
      i_shkzg=lw_bseg-shkzg
      i_rebzg=lw_bseg-belnr
    IMPORTING
      e_faedt=l_faedt.
}}}


{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagFunction]]