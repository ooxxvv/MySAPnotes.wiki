<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]

# MLCCS_KEPH_MLCD_READ
 * 期初、期末的金額(料、工、費)， 數量。

## 未整理


  1.1.1.      將物料MTO/MTS的成本估算號碼(CKMLHD-KALNR), 評價範圍(CKMLHD-BWKEY)傳入function

  1.1.2.      Loop output internal table: et_keph_mlcd


||<tablewidth="100%" tablestyle="border: medium none ; width: 100%; border-collapse: collapse;"^28% style="border: 1pt solid windowtext; padding: 0cm 1.4pt; width: 28.02%;">       ||<^32% style="border-style: solid solid solid none; border-color: windowtext windowtext windowtext -moz-use-text-color; border-width: 1pt 1pt 1pt medium; padding: 0cm 1.4pt; width: 32.98%;">   categ   ||<^39% style="border-style: solid solid solid none; border-color: windowtext windowtext windowtext -moz-use-text-color; border-width: 1pt 1pt 1pt medium; padding: 0cm 1.4pt; width: 39%;">   objtyp   ||
||<^28% style="border-style: none solid solid; border-color: -moz-use-text-color windowtext windowtext; border-width: medium 1pt 1pt; padding: 0cm 1.4pt; width: 28.02%;">   期初   ||<^32% style="border-style: none solid solid none; border-color: -moz-use-text-color windowtext windowtext -moz-use-text-color; border-width: medium 1pt 1pt medium; padding: 0cm 1.4pt; width: 32.98%;">   AB   ||<^39% style="border-style: none solid solid none; border-color: -moz-use-text-color windowtext windowtext -moz-use-text-color; border-width: medium 1pt 1pt medium; padding: 0cm 1.4pt; width: 39%;">   CA   ||
||<^28% style="border-style: none solid solid; border-color: -moz-use-text-color windowtext windowtext; border-width: medium 1pt 1pt; padding: 0cm 1.4pt; width: 28.02%;">   期末   ||<^32% style="border-style: none solid solid none; border-color: -moz-use-text-color windowtext windowtext -moz-use-text-color; border-width: medium 1pt 1pt medium; padding: 0cm 1.4pt; width: 32.98%;">   EB   ||<^39% style="border-style: none solid solid none; border-color: -moz-use-text-color windowtext windowtext -moz-use-text-color; border-width: medium 1pt 1pt medium; padding: 0cm 1.4pt; width: 39%;">   CA   ||



||<tablewidth="100%" tablestyle="border: medium none ; width: 100%; border-collapse: collapse;"^49% style="border: 1pt solid windowtext; padding: 0cm 1.4pt; width: 49.98%;">   欄位名稱   ||<^50% style="border-style: solid solid solid none; border-color: windowtext windowtext windowtext -moz-use-text-color; border-width: 1pt 1pt 1pt medium; padding: 0cm 1.4pt; width: 50.02%;">   Internal table fields   ||
||<^49% style="border-style: none solid solid; border-color: -moz-use-text-color windowtext windowtext; border-width: medium 1pt 1pt; padding: 0cm 1.4pt; width: 49.98%;">   料   ||<^50% style="border-style: none solid solid none; border-color: -moz-use-text-color windowtext windowtext -moz-use-text-color; border-width: medium 1pt 1pt medium; padding: 0cm 1.4pt; width: 50.02%;">   kst001   ||
||<^49% style="border-style: none solid solid; border-color: -moz-use-text-color windowtext windowtext; border-width: medium 1pt 1pt; padding: 0cm 1.4pt; width: 49.98%;">   工   ||<^50% style="border-style: none solid solid none; border-color: -moz-use-text-color windowtext windowtext -moz-use-text-color; border-width: medium 1pt 1pt medium; padding: 0cm 1.4pt; width: 50.02%;">   kst002   ||
||<^49% style="border-style: none solid solid; border-color: -moz-use-text-color windowtext windowtext; border-width: medium 1pt 1pt; padding: 0cm 1.4pt; width: 49.98%;">   費   ||<^50% style="border-style: none solid solid none; border-color: -moz-use-text-color windowtext windowtext -moz-use-text-color; border-width: medium 1pt 1pt medium; padding: 0cm 1.4pt; width: 50.02%;">   kst004   ||
||<^49% style="border-style: none solid solid; border-color: -moz-use-text-color windowtext windowtext; border-width: medium 1pt 1pt; padding: 0cm 1.4pt; width: 49.98%;">   數量   ||<^50% style="border-style: none solid solid none; border-color: -moz-use-text-color windowtext windowtext -moz-use-text-color; border-width: medium 1pt 1pt medium; padding: 0cm 1.4pt; width: 50.02%;">   menge   ||


  金額(期初/期末) = 料 + 工 + 費  PS. 僅期初、期末有料、工、費

3.1.1.  將物料MTO/MTS的成本估算號碼(CKMLHD-KALNR), 評價範圍(CKMLHD-BWKEY)傳入function 3.1.2.  Loop output internal table: et_keph_mlcd

 . categ   objtyp

期初      AB      CA 期末      EB      CA

欄位名稱    Internal table fields 料       kst001 工       kst002 費       kst004 數量      menge 金額(期初/期末) = 料 + 工 + 費 PS. 僅期初、期末有料、工、費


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