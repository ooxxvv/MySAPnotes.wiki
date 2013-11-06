<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
---------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# Xcelsius

## Error Message
### COM Exception
 * 如果在連 SAP 的時候出現 COM exception 的錯誤，可以試試以下方法
  * 修改 SAP GUI 的連線設定
   * 原本為：
    * IP => 192.168.11.55
    * Router => /H/59.124.57.100/W/soetek/H/
   * 改成：
    * IP => /H/59.124.57.100/W/soetek/H/192.168.11.55
    * Router => 空白
  * 解決方法的原始網址：http://forums.sdn.sap.com/thread.jspa?threadID=1502151&start=0&tstart=0

### Error #2032
 * 可能是因為連到 BW 的機器名稱或Host Name 找不到 DNS 可以解析 IP，因為 Xcelsius 會以「http://<EP_Host_Name>:<Port>」的方式去連 EP，如果連不到 EP 就會出現此錯誤。
  * 可以用設定本機 Host 的方式來解決，但如果是透過 Router String 用外部連線的話，就沒辦法了。
  * 解決方法的原始網址：http://www.sdn.sap.com/irj/scn/weblogs?blog=/pub/wlg/18394%3Futm_source%3Dfeedburner%26utm_medium%3Dfeed%26utm_campaign%3DFeed%253A+SDNWeblogs_BusinessIntelligencebi+%2528SAP+Network+Weblogs%253A+Business+Intelligence+%2528BI%2529%2529







{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagDataIndex]]