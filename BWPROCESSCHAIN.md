# BW Process Chain #
 * 在 BW 中，將多個動作連結起來，方便自動化作業及背景執行的功能
 * BW 相關資料總表 => [[BW]]


## Tcode ##
 * [[BWCCMS]] => BW 相關 Background Job 的總表 (包含 Process Chain)
 * [[RSPC]] => Process Chain 的維護
 * [[RSPC1]] => 用 Logi ID 查詢 Process Chain 的狀態
 * [[RSPCM]] => 查詢 Periodical Process Chain 的狀態
 * [[RSM37]] => 類似 [[SM37]]，但只是針對 Process Chain 相關的 Background Job，而且增加 Process Chain 所需的相關欄位
 * [[SM64]] => 維護 Event

## Function ##
 * [[RSPC_API_CHAIN_START]] => 從程式中啟動 Process chain
 * [[RSPC_CHAIN_ACTIVATE_REMOTE]] => 如果移轉到不同機器時，Process Chain 沒有啟動的話，可以用這支 Function 來 Active

## Table ##
 * [[RSPCCHAINATTR]] => Process Chain 的相關主檔資料
 * [[RSPCCHAINT]] => Process Chain 的說明
 * [[RSPCPROCESSLOG]] => Process Chain 中各個元件的執行記錄
 * [[RSPCLOGCHAIN]] => Process Chain 的 Log ID 及狀態


