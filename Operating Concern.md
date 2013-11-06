<!-- Version: 3 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
---------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# Operating Concern
 * 營運考量 => 用來進行獲利能力分析 ([[Profitability Analysis]]) 的組織。
 * 只是一個虛擬的組織單位。
 * 一個控制範圍 ([[Controlling Area]]) *只對應一個*  Operating Concern，但一個 Operating Concern *可對應多個* 控制範圍。 

## Tables
### 主檔
 * [[TKA01]] => Controlling Area 和 Operating Concern 之間的關係。
 * [[TKA02]] => Controlling Area 和 Company Code 之間的關係。

### 資料
 * 在建立營運考量後，系統會自動在 ABAP Dictionary  中產生下列物件，用來存放資料： 
  * 如果要捉這些 Table 的資料，其中 「CE1」開頭的資料可用 [[BAPI_COPAQUERY_GETCOST_ACTDATA]] 這個 Function 來捉。
  * 「xxxx」表示 Operating Concern 的名稱。
|| Type || Name || Description ||
|| Structure || CE0xxxx || logical line item structure ||
|| Table || CE1xxxx || actual line item table ||
|| Table || CE2xxxx || plan line item table ||
|| Table || CE3xxxx || segment level ||
|| Table || CE4xxxx || segment table ||
|| Table || CE4xxxx_KENC || realignments ||
|| Table || CE4xxxx_ACCT || account assignments ||
|| Table || CE4xxxx_FLAG || posted characteristics ||
|| Structure || CE5xxxx || logical segment level ||
|| Structure || CE7xxxx || internal help structure for assessments ||
|| Structure || CE8xxxx || internal help structure for assessments ||






{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagKeyWord]]