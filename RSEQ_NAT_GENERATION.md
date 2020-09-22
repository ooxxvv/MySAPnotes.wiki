RSEQ_NAT_GENERATION
==========================
 * 將 BW Query 轉成 OData Service
 * 也可以透過 [[EQ_RS_AUTOSETUP]] 這個 Program 來產生 OData Service

IMPORT
-------------------
 * I_S_QUERY => BW Query
   * I_S_QUERY-DESCRIPTION => 可以是空白
 * I_PACKAGE_NAME => 把產生的程式放到那個 Package。如果是空白的話，就會放到 $EQ_GW_NAT 這個 Package 下
 * I_TRANSPORT_NO => 要包到那一個 Transport Request 中

TABLES
-------------------
 * E_T_MESSAGES => 回傳的 Messages