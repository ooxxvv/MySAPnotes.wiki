BPCadmin (10.1 NW)
====================
 * 如果 Work Status 無法 Enable
   * 確認 SCOPE & ENTITY 這兩個 Dimension 都有 OWNER 這個 Property
   * 確認 Data Access Profile 的 Model 有設定成 Restricted Access (All Member is read and write)
   * 砲認 Task Profile 中有 Work Status 的所有 Activity 權限

BPCadmin (7.5)
====================
 * 在建Dim 的 Property 時，只要是 PARENTH1, PARENTH2... 或是 FORMULA1, FORMULA2... 或是其他特殊的 Property 時，不用建立這幾個 Property ，只要在 Excel 裡直接指定值就可以了，系統會自動建立這些 Property ，而且在 DIM 的 Property 也看不到這些特殊的 Property 。

 * 如果 DIM 有 Reference 到別的 DIM，則被 Reference 的那個 DIM 要最後刪，不然會有檢查完整性的問題會刪不掉，例如  Entity 連結到 Currency ，要先刪 Entity 再刪 Currency。
