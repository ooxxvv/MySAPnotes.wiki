Mapping TCode and BW∕4HANA Cockpit
-------------------------------------
 * **Remodeling ADSO** ===> [[RSMONITOR]]
 * **Execute DTP** ===> [[RSDTP]]
   * DTP Monitor ===> [[RSA1]] -> Monitors -> Process Monitor
 * **Manage Request** ===> [[RSMNG]]
 * **Process Chain Editor** ==> [[RSA1]] -> Process Chains or [[RSPC]]
 * **Send Message (Email) for single process type**

Email for Process Chain Status
------------------------------------------
 * 如果用 Web 介面中的功能，要自已設定信件內容，而且要每個 Process Type 都設
   * 此功能在 SAP GUI 中對應的 TCode => [[RSPCM]]
 * 建議使用 [[RSPC]] 中的功能，但在 [[SU01]] 中的 Email 要設定才會發信，不然就只是發到 SAP Index 而已
  * https://blogs.sap.com/2012/05/22/automation-of-failed-process-chain-e-mail-notification-selective-chains/

BW 的功能中，需要用到 Web 介面時出現空白頁面
----------------------------------------------------
 * 把 User 帳號加入 SAP_BW4_MODELER 這個 Role，因為有些 Fiori 的頁面需要 SAP MENU 的設定
   * 請參考：[Configuring the SAP BW∕4HANA Cockpit](https://help.sap.com/viewer/107a6e8a38b74ede94c833ca3b7b6f51/1.0.9/en-US/c1bb9b0a2f174762af44f83057556279.html)
 * 如果頁面標題是停留在 Logon 的話，有可能是 Logon 的頁面出錯，可以改回 Global Setting 的登入頁面看看
   * Tcode: [[SICF]] => Execute
   * Virtual Hosts/Services => default_host/sap/bc/ui2/flp => Display Service (Double Click)
   * Error Pages => Logon Errors => System Logon => Configuration
   * 把 Settings Selection 改成 Use Global Settings
   * 上述的部份操作畫面可參考：[Fiori Launchpad directly asks for username/password without showing sunflower screen](https://blogs.sap.com/2016/01/14/fiori-launchpad-directly-ask-for-usernamepassword-without-showing-sunflower-screen/)

ABAP Hotkeys
---------------------------------
 * Active => Ctrl+F3
 * Pretty Printer => Shift+F1

 * Comment(Add) => Ctrl+Shift+<
   * Comment(Remove) => Ctrl+Shift+>

 * Go to definition => F3
   * Where-used => Ctrl+Shift+G

 * History(Backward) => Alt+Left
   * History(Forward) => Alt+Right 	