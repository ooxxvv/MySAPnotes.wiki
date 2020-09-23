BW/4HANA Cockpit 功能對應 SAP GUI TCode 
-----------------------------------------
 * **Remodeling ADSO** ===> [[RSMONITOR]]
 * **Execute DTP** ===> [[RSDTP]]
   * DTP Monitor ===> [[RSA1]] -> Monitors -> Process Monitor
 * **Manage Request** ===> [[RSMNG]]
 * **Process Chain Editor** ==> [[RSA1]] -> Process Chains or [[RSPC]]

Email for Process Chain Status
------------------------------------------
 * 如果用 BW/4HANA Cockpit 的功能，要自已設定信件內容，而且要每個 Process Type 都設
   * 此功能在 SAP GUI 中對應的 TCode => [[RSPCM]]

 * 建議使用 [[RSPC]] 中的功能，但在 [[SU01]] 中的 Email 要設定才會發信，不然就只是發到 SAP Index 而已
   * https://blogs.sap.com/2012/05/22/automation-of-failed-process-chain-e-mail-notification-selective-chains/