Development
----------------------
 * BW4HANA 的開發工具 => [[HANA Studio]]
 * BW4HANA 的管理介面 => SAP BW∕4HANA Cockpit

Email for Process Chain Status
------------------------------------------
 * 用 SAP GUI 設定 (建議使用)
   * Tcode => [[ALRTCATDEF]] 
   * 要在 [[SU01]] 設定 Email Address，不然就只是發到 SAP Index 而已
   * https://blogs.sap.com/2012/05/22/automation-of-failed-process-chain-e-mail-notification-selective-chains/

 * 用 Web 介面設定 (SAP BW∕4HANA Cockpit)
   * 要自已設定信件內容，而且要每個 Process Type 都設
   * 此功能在 SAP GUI 中對應的 TCode => [[RSPCM]]

Function Mapping between BW & BW4HANA
----------------------------------------
 * [[RSSEM_HIER_STRUCTURE_GET]] => [[RSDMD_API_HI_STRUCTURE_GET]]