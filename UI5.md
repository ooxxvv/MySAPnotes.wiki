Gateway Service for OData
=====================================================================
 * Tcode: [[SEGW]]
 * Tcode: [[/IWFND/MAINT_SERVICE|IWFND_MAINT_SERVICE]]

Upload Fiori App
=====================================================================
 * Tcode: [[LPD_CUST]]
 * Tocde: [[SE38]] -> [[/UI5/UI5_REPOSITORY_LOAD|UI5_UI5_REPOSITORY_LOAD]]
 * Tcode: [[SE80]] -> BSP Application
 * Tcode: [[SICF]]

Initial UI5 project by generator-easy-ui5
=====================================================================
 * sudo npm install -g yo generator-easy-ui5
 * yo easy-ui5 project
   * Platform: SAP Launchpad service
   * View Type: XML
   * UI5 libraries : Content delivery network (SAPUI5)

Fiori Launchpad
=====================================================================
 * Tcode: [[LPD_CUST]]
 * Tcode: [[/UI2/SEMOBJ|UI2_SEMOBJ]]
   * URL: Launchpad designer -> https://<host>.<domain>:<port>/sap/bc/ui5_ui5/sap/arsrvc_upb_admn/main.html?sap-client=<client>?scope=CUST
 * Tcode: [[PFCG]]
   * URL: Launchpad -> https://<host>.<domain>:<port>/sap/bc/ui5_ui5/ui2/ushell/shells/abap/Fiorilaunchpad.html?sap-client=<client>&sap-language=EN
