BW/4HANA Cockpit 功能對應 SAP GUI TCode 
-----------------------------------------
 * **Remodeling ADSO** ===> [[RSMONITOR]]
 * **Execute DTP** ===> [[RSDTP]]
   * DTP Monitor ===> [[RSA1]] -> Monitors -> Process Monitor
 * **Manage Request** ===> [[RSMNG]]
 * **Process Chain Editor** ==> [[RSA1]] -> Process Chains or [[RSPC]]

Email for Process Chain Status
------------------------------------------
 * 有許多方式可用，請參考：[Monitoring Process Chain Runs](https://help.sap.com/viewer/107a6e8a38b74ede94c833ca3b7b6f51/2.0.3/en-US/479e9290dac60985e10000000a42189c.html)
 
 * 如果用 BW/4HANA Cockpit 的功能，要自已設定信件內容，而且要每個 Process Type 都設
   * 此功能在 SAP GUI 中對應的 TCode => [[RSPCM]]

 * 建議使用 [[RSPC]] 中的功能，但在 [[SU01]] 中的 Email 要設定才會發信，不然就只是發到 SAP Index 而已
   * [Monitoring Current Runs of Periodic Process Chains](https://help.sap.com/viewer/107a6e8a38b74ede94c833ca3b7b6f51/2.0.3/en-US/e15de6362b8f473d8d3772f28fd894bb.html)
   * [Failed process chain e-mail notification](https://blogs.sap.com/2012/05/22/automation-of-failed-process-chain-e-mail-notification-selective-chains/)