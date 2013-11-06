<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]

# bwEnhancement
 * 和 BW Enhancement 相關的資料


= Enhancement = 
 *  Tcode => [[CMOD]]

 * 所有的 BW DataSource 都是用 RSAP0001 這個 Enhancement ，包含了四個元件：
  * [[EXIT_SAPLRSAP_001]] => 交易類型的 Enhancement
  * [[EXIT_SAPLRSAP_002]] => 主檔的 Enhancement
  * [[EXIT_SAPLRSAP_003]] => 主檔 Text 的 Enhancement
  * [[EXIT_SAPLRSAP_004]] => Hierarchy 的 Enhancement

 * 所有的 BW Variable  的 User Exist 都是用 RSR00001 這個 Enhancement ，包含了一個元件：
  * [[EXIT_SAPLRRS0_001]] => BI: Enhancements for Global Variables in Reporting

 * 如果要在報表執行的結果中，動態產生不同的 Characteristic 資料 (不存在 Cube 中或是動態修改 Cube 資料)，要用 RSR00002 這個 Enhancement







{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagDataIndex]]