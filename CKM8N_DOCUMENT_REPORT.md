<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]
# CKM8N_DOCUMENT_REPORT
 * 異動資料：數量，金額，價差(價格差異、匯率差異)。

## 未整理
1.1.        1.1.1.      將物料MTO/MTS的成本估算號碼(CKMLHD-KALNR)傳入function

1.1.2.      Loop output internal table: ot_docs

1.1.2.1.            收貨、耗用判斷：(用來區分入庫、出庫及其他金額)
||<tablestyle="border: medium none ; margin-left: 39.7pt; border-collapse: collapse;"width="251px" style="border: 1pt solid windowtext; padding: 0cm 1.4pt; vertical-align: top;"> ||<width="253px" style="border-style: solid solid solid none; border-color: windowtext windowtext windowtext -moz-use-text-color; border-width: 1pt 1pt 1pt medium; padding: 0cm 1.4pt; vertical-align: top;">   CATEG ||
||<width="251px" style="border-style: none solid solid; border-color: -moz-use-text-color windowtext windowtext; border-width: medium 1pt 1pt; padding: 0cm 1.4pt; vertical-align: top;">   收貨 ||<width="253px" style="border-style: none solid solid none; border-color: -moz-use-text-color windowtext windowtext -moz-use-text-color; border-width: medium 1pt 1pt medium; padding: 0cm 1.4pt; vertical-align: top;">   'ZU' ||
||<width="251px" style="border-style: none solid solid; border-color: -moz-use-text-color windowtext windowtext; border-width: medium 1pt 1pt; padding: 0cm 1.4pt; vertical-align: top;">   耗用 ||<width="253px" style="border-style: none solid solid none; border-color: -moz-use-text-color windowtext windowtext -moz-use-text-color; border-width: medium 1pt 1pt medium; padding: 0cm 1.4pt; vertical-align: top;">   'VN' ||
||<width="251px" style="border-style: none solid solid; border-color: -moz-use-text-color windowtext windowtext; border-width: medium 1pt 1pt; padding: 0cm 1.4pt; vertical-align: top;">   其他收貨/耗用 ||<width="253px" style="border-style: none solid solid none; border-color: -moz-use-text-color windowtext windowtext -moz-use-text-color; border-width: medium 1pt 1pt medium; padding: 0cm 1.4pt; vertical-align: top;">   'VP' ||




更多參見domain: CKML_CATEG (Fix value)1.1.2.2.            流程類別判斷：用來細分價差(價格差異、匯率差異)
||<tablestyle="border: medium none ; margin-left: 39.7pt; border-collapse: collapse;"width="250px" style="border: 1pt solid windowtext; padding: 0cm 1.4pt; vertical-align: top;"> ||<width="254px" style="border-style: solid solid solid none; border-color: windowtext windowtext windowtext -moz-use-text-color; border-width: 1pt 1pt 1pt medium; padding: 0cm 1.4pt; vertical-align: top;">   PTYP ||
||<width="250px" style="border-style: none solid solid; border-color: -moz-use-text-color windowtext windowtext; border-width: medium 1pt 1pt; padding: 0cm 1.4pt; vertical-align: top;">   採購 ||<width="254px" style="border-style: none solid solid none; border-color: -moz-use-text-color windowtext windowtext -moz-use-text-color; border-width: medium 1pt 1pt medium; padding: 0cm 1.4pt; vertical-align: top;">   'B+' ||
||<width="250px" style="border-style: none solid solid; border-color: -moz-use-text-color windowtext windowtext; border-width: medium 1pt 1pt; padding: 0cm 1.4pt; vertical-align: top;">   收貨移轉過帳 ||<width="254px" style="border-style: none solid solid none; border-color: -moz-use-text-color windowtext windowtext -moz-use-text-color; border-width: medium 1pt 1pt medium; padding: 0cm 1.4pt; vertical-align: top;">   'BUBS' ||
||<width="250px" style="border-style: none solid solid; border-color: -moz-use-text-color windowtext windowtext; border-width: medium 1pt 1pt; padding: 0cm 1.4pt; vertical-align: top;">   耗用 ||<width="254px" style="border-style: none solid solid none; border-color: -moz-use-text-color windowtext windowtext -moz-use-text-color; border-width: medium 1pt 1pt medium; padding: 0cm 1.4pt; vertical-align: top;">   'V+' ||
||<width="250px" style="border-style: none solid solid; border-color: -moz-use-text-color windowtext windowtext; border-width: medium 1pt 1pt; padding: 0cm 1.4pt; vertical-align: top;">   耗用移轉過帳 ||<width="254px" style="border-style: none solid solid none; border-color: -moz-use-text-color windowtext windowtext -moz-use-text-color; border-width: medium 1pt 1pt medium; padding: 0cm 1.4pt; vertical-align: top;">   'VUBS' ||




更多參考table: CKMLMV0091.1.2.3.            幣別判斷
||<tablestyle="border: medium none ; margin-left: 39.7pt; border-collapse: collapse;"width="279px" style="border: 1pt solid windowtext; padding: 0cm 1.4pt; vertical-align: top;"> ||<width="279px" style="border-style: solid solid solid none; border-color: windowtext windowtext windowtext -moz-use-text-color; border-width: 1pt 1pt 1pt medium; padding: 0cm 1.4pt; vertical-align: top;">   CURTP ||
||<width="279px" style="border-style: none solid solid; border-color: -moz-use-text-color windowtext windowtext; border-width: medium 1pt 1pt; padding: 0cm 1.4pt; vertical-align: top;">   公司幣別 ||<width="279px" style="border-style: none solid solid none; border-color: -moz-use-text-color windowtext windowtext -moz-use-text-color; border-width: medium 1pt 1pt medium; padding: 0cm 1.4pt; vertical-align: top;">   '10' ||




 . 1.1.2.4.            價差種類：

||<tablestyle="border: medium none ; margin-left: 39.7pt; border-collapse: collapse;"width="279px" style="border: 1pt solid windowtext; padding: 0cm 1.4pt; vertical-align: top;">   名稱 ||<width="279px" style="border-style: solid solid solid none; border-color: windowtext windowtext windowtext -moz-use-text-color; border-width: 1pt 1pt 1pt medium; padding: 0cm 1.4pt; vertical-align: top;">   欄位 ||
||<width="279px" style="border-style: none solid solid; border-color: -moz-use-text-color windowtext windowtext; border-width: medium 1pt 1pt; padding: 0cm 1.4pt; vertical-align: top;">   單層價格差異 ||<width="279px" style="border-style: none solid solid none; border-color: -moz-use-text-color windowtext windowtext -moz-use-text-color; border-width: medium 1pt 1pt medium; padding: 0cm 1.4pt; vertical-align: top;">   estprd ||
||<width="279px" style="border-style: none solid solid; border-color: -moz-use-text-color windowtext windowtext; border-width: medium 1pt 1pt; padding: 0cm 1.4pt; vertical-align: top;">   單層匯率差異 ||<width="279px" style="border-style: none solid solid none; border-color: -moz-use-text-color windowtext windowtext -moz-use-text-color; border-width: medium 1pt 1pt medium; padding: 0cm 1.4pt; vertical-align: top;">   estkdm ||
||<width="279px" style="border-style: none solid solid; border-color: -moz-use-text-color windowtext windowtext; border-width: medium 1pt 1pt; padding: 0cm 1.4pt; vertical-align: top;">   多層價格差異 ||<width="279px" style="border-style: none solid solid none; border-color: -moz-use-text-color windowtext windowtext -moz-use-text-color; border-width: medium 1pt 1pt medium; padding: 0cm 1.4pt; vertical-align: top;">   mstprd ||
||<width="279px" style="border-style: none solid solid; border-color: -moz-use-text-color windowtext windowtext; border-width: medium 1pt 1pt; padding: 0cm 1.4pt; vertical-align: top;">   多層匯率差異 ||<width="279px" style="border-style: none solid solid none; border-color: -moz-use-text-color windowtext windowtext -moz-use-text-color; border-width: medium 1pt 1pt medium; padding: 0cm 1.4pt; vertical-align: top;">   mstkdm ||


 . 1.1.2.5.            Mseg Key: 抓取物料文件的Movement type, S/H indicator

||<tablestyle="border: medium none ; margin-left: 39.7pt; border-collapse: collapse;"width="279px" style="border: 1pt solid windowtext; padding: 0cm 1.4pt; vertical-align: top;">   Mseg Key ||<width="279px" style="border-style: solid solid solid none; border-color: windowtext windowtext windowtext -moz-use-text-color; border-width: 1pt 1pt 1pt medium; padding: 0cm 1.4pt; vertical-align: top;">   Internal table fields ||
||<width="279px" style="border-style: none solid solid; border-color: -moz-use-text-color windowtext windowtext; border-width: medium 1pt 1pt; padding: 0cm 1.4pt; vertical-align: top;">   MBLNR (物料文件號碼) ||<width="279px" style="border-style: none solid solid none; border-color: -moz-use-text-color windowtext windowtext -moz-use-text-color; border-width: medium 1pt 1pt medium; padding: 0cm 1.4pt; vertical-align: top;">   awref ||
||<width="279px" style="border-style: none solid solid; border-color: -moz-use-text-color windowtext windowtext; border-width: medium 1pt 1pt; padding: 0cm 1.4pt; vertical-align: top;">   MJAHR (物料文件年度) ||<width="279px" style="border-style: none solid solid none; border-color: -moz-use-text-color windowtext windowtext -moz-use-text-color; border-width: medium 1pt 1pt medium; padding: 0cm 1.4pt; vertical-align: top;">   aworg ||
||<width="279px" style="border-style: none solid solid; border-color: -moz-use-text-color windowtext windowtext; border-width: medium 1pt 1pt; padding: 0cm 1.4pt; vertical-align: top;">   ZEILE (物料文件中的項目) ||<width="279px" style="border-style: none solid solid none; border-color: -moz-use-text-color windowtext windowtext -moz-use-text-color; border-width: medium 1pt 1pt medium; padding: 0cm 1.4pt; vertical-align: top;">   urzeile ||


 . 1.1.2.6.            判斷PO(採購), SO(銷售), MO(工單)

||<tablewidth="505px" tablestyle="border: medium none ; margin-left: 39.7pt; border-collapse: collapse;"width="144px" style="border: 1pt solid windowtext; padding: 0cm 1.4pt; vertical-align: top;">   文件類別 ||<width="184px" style="border-style: solid solid solid none; border-color: windowtext windowtext windowtext -moz-use-text-color; border-width: 1pt 1pt 1pt medium; padding: 0cm 1.4pt; vertical-align: top;">   Document (Not initial) ||<width="177px" style="border-style: solid solid solid none; border-color: windowtext windowtext windowtext -moz-use-text-color; border-width: 1pt 1pt 1pt medium; padding: 0cm 1.4pt; vertical-align: top;">   Item ||
||<width="144px" style="border-style: none solid solid; border-color: -moz-use-text-color windowtext windowtext; border-width: medium 1pt 1pt; padding: 0cm 1.4pt; vertical-align: top;">   SO ||<width="184px" style="border-style: none solid solid none; border-color: -moz-use-text-color windowtext windowtext -moz-use-text-color; border-width: medium 1pt 1pt medium; padding: 0cm 1.4pt; vertical-align: top;">   object_list-mat_kdauf   object_list-kdauf ||<width="177px" style="border-style: none solid solid none; border-color: -moz-use-text-color windowtext windowtext -moz-use-text-color; border-width: medium 1pt 1pt medium; padding: 0cm 1.4pt; vertical-align: top;">   object_list-mat_kdpos   object_list-kdpos ||
||<width="144px" style="border-style: none solid solid; border-color: -moz-use-text-color windowtext windowtext; border-width: medium 1pt 1pt; padding: 0cm 1.4pt; vertical-align: top;">   PO ||<width="184px" style="border-style: none solid solid none; border-color: -moz-use-text-color windowtext windowtext -moz-use-text-color; border-width: medium 1pt 1pt medium; padding: 0cm 1.4pt; vertical-align: top;">   object_list-ebeln ||<width="177px" style="border-style: none solid solid none; border-color: -moz-use-text-color windowtext windowtext -moz-use-text-color; border-width: medium 1pt 1pt medium; padding: 0cm 1.4pt; vertical-align: top;">   object_list-ebelp ||
||<width="144px" style="border-style: none solid solid; border-color: -moz-use-text-color windowtext windowtext; border-width: medium 1pt 1pt; padding: 0cm 1.4pt; vertical-align: top;">   MO ||<width="184px" style="border-style: none solid solid none; border-color: -moz-use-text-color windowtext windowtext -moz-use-text-color; border-width: medium 1pt 1pt medium; padding: 0cm 1.4pt; vertical-align: top;">   object_list-aufnr ||<width="177px" style="border-style: none solid solid none; border-color: -moz-use-text-color windowtext windowtext -moz-use-text-color; border-width: medium 1pt 1pt medium; padding: 0cm 1.4pt; vertical-align: top;"> ||

{{{#!comment
## EXPORTING
## IMPORTING
## TABLES
## EXCEPTIONS
## Attributes
## Methods
## Code
{{{#!abap
}}}
}}}


{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagFunction]]