# Data Slice
 * 在 BIIP 中用來控制那些資料不能被寫入，類似開關帳的功能
 * 設在 Realtime Cube 上，任何資料要寫入此 Realtime Cube 之前都會檢查，不管是用 Input Ready Query 或 Planning Function 都會檢查
 * Exit Class => 用自已建 Class 的方式來檢查資料
  * 用 Exit Class 建立 Data Slice 的簡要步驟說明
    * Exit Dataslice => http://www.linkedin.com/groups/Exit-Dataslice-3899554.S.53430456
  * 介紹如何寫 ABAP OO
    * Small Document on Concepts of OO ABAP for Beginners => [[/attach/My_Dataslice Sample.pdf]]
    * [TEST](/attach/My_Dataslice Sample.pdf)
  * 程式碼 Sample
    * BI-IP Data Slices to lock/unlock planning data. => http://scn.sap.com/thread/1302788