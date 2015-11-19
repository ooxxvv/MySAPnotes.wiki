# bwQuery
 * 和 BW Query 相關的資料

## Summary
 * BAPI_MDDATASET 開頭的 Function 可以下 MDX 語法
 * [[RSCRMBW_REPORT]] => 可以直接捉取 Query 的結果
 * [[CONVERSION_EXIT_GENID_INPUT]] => 取得 Query 的 Internal Name
 * 如果要讓屬性可以在 Query 上當作一個 Dimension (和其他 InfoObject 同級) 的話，要在主檔中將屬性的 Type 設成「NAV」，並且在 Cube 中的瀏覽屬性中的「開/關」的選項勾起來。
  
 * 如果用 Multi-Provider 時，有時候 Query 會無法做 Suppress Zero 的功能，是因為其他 Cube 有值，造成 Query 判斷 Zero 時會有錯，可以用下列的方式強迫 Query 加總後再判斷：
  * Query Designer => Key Figures (or Structure) => Display (Properties) =>Suppress Zero => Structure As Group 拿掉

# Exchange Rate
## Tcode
 * [[RSBBS]] => 設定 [[RRI]] 的功能
 * [[RSCUR]] => 管理 BW 匯率轉換類型
