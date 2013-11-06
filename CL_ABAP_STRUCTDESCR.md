<!-- Version: 4 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
--------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# CL_ABAP_STRUCTDESCR
 * Class
 * Runtime Type Services
 * 動態產生 Structure 結構

## EXPORTING

## IMPORTING

## TABLES

## EXCEPTIONS

## Attributes

## Methods
 * CREATE => 根據傳入的Internal table產生 Structure。 Internal table 的結構說明如下：
  * COMPONENT_TABLE-NAME=欄位名稱
  * COMPONENT_TABLE-TYPE=欄位型態 (用 [[CL_ABAP_ELEMDESCR]] 產生)

## Code
 * 相關範例
  * [[CL_ABAP_TABLEDESCR]] 的程式碼。
  * [[code20071023]]


{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagClass]]