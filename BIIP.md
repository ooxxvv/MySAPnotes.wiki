# BIIP
 * 又稱 BW-IP, BWIP 或 BI-IP
 * 要開發 BIIP 相關程式的話，一定要有 SAP_S_RFCACL 這個 Role 的權限，不然可能連 Display Data 都會出問題 (尤其是透過 Multi-Provider 的時候)。

## Analyzer Authorization
 * 可以從標準的 S_RS* 的 Profile 為範本，但這些範本可能會少某些 Authorization Object ，需要手動新增或修改：
  * S_GUI => 61
  * S_RFC => 16, *, FUGR
  * S_USER_AGR => 01, 03
  * S_RS_AUTH => *

## Data Slice
 * 請見 [[Data Slice]]

## Tcode
 * [[RSPLAN]] => BIIP 的工作台，此 Tcode 的功能定位類似 BW 的 [[RSA1]]