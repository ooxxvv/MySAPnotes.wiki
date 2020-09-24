Development
----------------------
 * BW4HANA 的開發工具 => [[HANA Studio]]
 * BW4HANA 的管理介面 => SAP BW∕4HANA Cockpit

Email for Process Chain Status
------------------------------------------
 * Alert Categories (Properties of Process Chain)
   * Tcode => [[ALRTCATDEF]] 
   * 在 [[SU01]] 中對應的帳號要設定 Email Address，不然就只是發到 SAP Inbox 而已
   * https://blogs.sap.com/2012/05/22/automation-of-failed-process-chain-e-mail-notification-selective-chains/

 * Send Message (Properties of Process)
   * 要自已設定信件內容，而且要每個 Process 都要分別設定
   * 此功能在 SAP GUI 中對應的 TCode => [[RSPCM]] -> Automatic Notification

Function Mapping between BW & BW4HANA
----------------------------------------
 * [[RSSEM_HIER_STRUCTURE_GET]] => [[RSDMD_API_HI_STRUCTURE_GET]]