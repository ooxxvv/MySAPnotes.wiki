### Summary
 * 如果在執行 Process Chain 出現權限不足的訊息，請檢查 BWREMOTE (也就是 IMG 中所設定 BW 的 Background 執行 ID) 的權限
  * 至少要有這兩個 Profile => S_BI-WHM_RFC, S_BI-WX_RFC
 * 如果執行 RRMX 或 RRMXP 這兩個 Tcode 有問題，可能是因為下列 Authorization Object 的問題：
  * S_GUI => Change, Export & Import
 * 也可參考 [[BIIP]] 的權限說明

### Tcode
 * [[RSECADMIN]] => 管理及分析權限

### Authozation Object
 * [[S_USER_AGR]] => 讓使用者可以使用存在 Role 底下的 Workbook