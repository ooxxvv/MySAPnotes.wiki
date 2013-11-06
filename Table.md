<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
---------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# Table
  * 如果不管會計的借貸的話，在 table 中，通常 「S」代表加項，「H」代表減項
  * Item 欄位如果是零的話，代表此筆資料是 Header

# Smart Form
 * 用來顯示多筆資料的表格。
 * 如果被包含在 [[Main Window]] 中，則會跟據資料量及所設定的高度自動換頁。

## 切換顯示方式
 * Table -> Details
  * 切換成文字設計模式
 * Table -> Table Painter
  * 切換成圖形設計模式

## 操作流程
 1. 在 Table 中設計 Line Type
 1. 在 Header、 Main Area、 Footer 中新增 Table Line
  * Header=表頭
   * 可設定出現的時機
   * 可設定多行，但不會因資料量的增加而自動增加行數
  * Main Area=表身
   * 可設定多行
   * 會依在此出現的資料量而自動增加行數，如果超過顯示範圍則會自動換頁
  * Footer=表尾
   * 可設定出現的時機
   * 可設定多行，但不會因資料量的增加而自動增加行數
 1. 指定 Table Line 的 Line Type
  * 指定位置： Output Options -> Output Table -> Line Type
 1. 在要顯示資料的欄位中新增 [[Node]]
 1. 在 [[End Node]] 中指定要顯示的資料





{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagKeyWord]]