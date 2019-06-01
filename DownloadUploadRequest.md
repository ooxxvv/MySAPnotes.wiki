# Download & Upload Request
 * 在不同的機器中互相傳 Request (把程式打包到另一家的機器上)
 * 原始參考連結：http://scn.sap.com/docs/DOC-45570

## Download
 * 假設 Request 的號碼為： ABCKXXXXXX 
 * 先到 [[AL11]] 中，找到以下兩個檔案的路徑：
   * DIR_TRANS => cofiles => KXXXXXX.ABC
   * DIR_TRANS => data => RXXXXXX.ABC
 * 再用 [[CG3Y]] 下載這兩個檔案到自已的機器
   * 或者用 Function Module 下載：[[ARCHIVFILE_SERVER_TO_CLIENT]] 

## Upload
 * 用 [[CG3Z]] 上傳檔案到以下的路徑
   * 或者用 Function Module 上傳：[[ARCHIVFILE_CLIENT_TO_SERVER]] 
   * 把 K 開頭的檔案傳到 DIR_TRANS => cofiles 
   * 把 R 開頭的檔案傳到 DIR_TRANS => data 
 * 到 [[STMS]]，進入要 Import 的那個 System，在 Menu 中選擇以下的功能，把 Request 加進來：
   * Extras => Other Requests => Add
