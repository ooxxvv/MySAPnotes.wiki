<!-- Version: 10 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------------------------------------- 以上的部份是固定的，不要變動 ---
--------------------------------------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] ---
}}}
# RSA1
 * Data Warehousing Workbench
 * 資料倉儲工作台

# Features
## Modeling
## Administration
 * 修改 Process Chain 的 Display Component
  * 進入編輯模式
  * Process Chain -> Attributes -> Display Components
  * 如果是新建，也是在這裡用 F4 的功能，裡面會有新增的按鈕

## Transport Connection
 * 將包 Request 的模式切換成系統標準模式
  * Transport Connection -> Edit -> Transport -> Switch-on Standard

## Documents
## BI Content


## Translation

## Metadata Repository

# TABLE
 * 如果要查詢 DSO 的 Table，可用以下三個方式查詢：
  * doubleclick the DSO -> CTRL + F5
  * Click the Information Button on the top (Blue Button with a white "I")
   * Click "Dictionary / DB-STATUS" in the popup
  * rightclick on the DSO -> select "Manage" -> select "Contents"
   * 下方有三個按鈕可看到三個 Table 的資料

# Others
## Query Designer 訊息
 * 如果在連接 Query Designer 時出現下列訊息，以致於要登入兩次才能成功，可以參考 Note 356018 解決這個問題
  * 這是因為系統開啟了自動要求新建 Object (Query, WAD, Report....) 時，一定要給 Request 的功能
  * Message: The Standard Transport System is active. SAP GUI connection is not activated for current connection to BI system.........
  * 解決方式：
   * 用了這個方式後，系統就不會要求新建 Object 時，一定要給 Request 了
    * 整個系統都關掉這個功能
     * Tcode: RSA1
     * Transport connection view
     * Edit ->Transport ->Switch-off Standard
    * 針對個別 User 設定
     * Tcode: SU01 or System -> User Profile -> Own Data
     * Add User Parameters:
     * parameterid = RSOSTANDARDCTOACTIVE
     * parameter = blank (nothing in it)



{{{#!comment 
# TCODE
# FUNCTION, PROGRAM & CLASS
# USER EXIST
}}}

{{{#!comment -------------------------------------------------- 以下的部份是固定的，不要變動 ---------- 
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagTcode]]