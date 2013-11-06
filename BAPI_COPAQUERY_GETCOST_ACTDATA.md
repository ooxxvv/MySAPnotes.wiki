<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
--------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# BAPI_COPAQUERY_GETCOST_ACTDATA
 * BAPI COPA Query.Get Costing Based Actual Data
 * 用來捉 [[KE24]] 的資料。
 * 抓「CE1」開頭 Table 的資料，請參考 [[Operating Concern]]。

## EXPORTING
## IMPORTING
## TABLES
### SELECTION
 * 要傳入的選擇條件
 * 其中的 FIELDNAME 就是 CE1 開頭 Table 中的 Field name

## EXCEPTIONS
## Attributes
## Methods
## Code
{{{#!abap
FORM get_detail_data_of_actual  TABLES pt_select STRUCTURE
                                                 bapi_copa_selection
                                       pt_fields STRUCTURE
                                                 bapi_copa_field
                                       pt_result STRUCTURE
                                                 bapi_copa_data.

  DATA: lt_return LIKE bapiret2 OCCURS 1   WITH HEADER LINE,
        l_numrec  TYPE rke_numrec VALUE '9999999'. "Max records

**->Get plan data through BAPI function
  CALL FUNCTION 'BAPI_COPAQUERY_GETCOST_ACTDATA'
    EXPORTING
      operatingconcern = p_erkrs
      maxrecords       = l_numrec
      currencytype     = c_currencytype
    TABLES
      selection        = pt_select
      selectedfields   = pt_fields
      resultdata       = pt_result
      return           = lt_return.

ENDFORM.                    " GET_DETAIL_DATA_OF_ACT
}}}



{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagFunction]]