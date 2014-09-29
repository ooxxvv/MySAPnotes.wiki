# TCURR
 * Exchange Rates
 * 匯率

 * 可用 [[OB08]] 來維護此表格的內容

# FIELD
## GDATU
 * 此匯率的生效日期
  * 此欄位需經過 Conversion 後才能取得資料
   * 其 Conversion 所輸入或輸出的需為日期字串，其格式由 user profile 決定，不是一般的日期變數
     * [[CONVERSION_EXIT_INVDT_OUTPUT]], [[CONVERSION_EXIT_INVDT_INPUT]]
  * 此欄位中的*日期越早*則其值*越大*