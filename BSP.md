<!-- Version: 1 -->
<!-- Author: joeylee -->
[[PageOutline]]

# BSP
 * Business Server Page
  1. 使用者可在瀏覽器內輸入網址來呼叫 BSP 程式
  1. BSP 會在 OnInitialization 的 event 初始化 HTML 頁面
  1. 系統呼叫 Smart Form ，其輸出格式必需為 HTML
  1. Smart Form 會將輸出結果存在 JOB_OUTPUT_INFO
  1. 利用 SET_DATA 這個 method 將其轉成 HTTP response
  1. Web AS 將 HTTP response 傳送給使用者








{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagKeyWord]]