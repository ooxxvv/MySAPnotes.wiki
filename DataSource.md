# DataSource
 * 在 [[BI]] 或 [[BW]] 中用來表示資料來源
 * 出現 No active PSA table 時，應該是 DM 的相關 Data Source 沒有 Active，可以用下列兩支程式再 Active 一次
  * [[RSDS_DATASOURCE_ACTIVATE_ALL]]  => 7x datasource
  * [[RS_TRANSTRU_ACTIVATE_ALL]] => 3x datasource.
 * [[RSAR_PSA_CLEANUP_DIRECTORY]] => 把 PSA 中刪不掉的 Request 修復成可以刪除的狀態
 * [[RSAR_PSA_CLEANUP_DIRECTORY_MS]] => 把 PSA 中刪不掉的 Request 修復成可以刪除的狀態

### Tcode
* [[SBIW]]: 在 ERP 的機器上，與 BW 有關的 IMG
* [[LBWG]]: 刪除 Setup Table 的資料