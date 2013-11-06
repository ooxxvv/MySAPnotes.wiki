<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]

# SD_ORGDATA_CHECK
 * 用來檢查 Sales Org. 相關資料的關係，就像 [[VA01]] 所做的檢查。
 * 如果不將 EXCEPTIONS 打開的話，就會由 Function 自動出 Message ，不用自已判斷。

## EXPORTING
## IMPORTING
## TABLES
## EXCEPTIONS
## Attributes
## Methods
## Code
{{{#!abap
  CALL FUNCTION 'SD_ORGDATA_CHECK'
    EXPORTING
      fi_vkorg                   = zjoey_vbak-vkorg
      fi_vtweg                   = zjoey_vbak-vtweg
      fi_spart                   = zjoey_vbak-spart
      fi_vkbur                   = zjoey_vbak-vkbur
      fi_text_get                = 'X'
      fi_text_spras              = sy-langu.

}}}

{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagFunction]]