# Qrio 工具的使用時機

「等老師」＝先把要做的事或要存的內容給老師看，老師明確同意才呼叫。卡片上的選項也算同意（見 `cards.md`）。

> 依 Qrio 連線（learning-engine.qrio.ai）的工具寫成。工具名稱、參數以工具本身的說明為準；不一致時照工具說明做，並告訴 Qrio 團隊。工具裡的 `unit` 就是單元（Qrio 網站上叫「專案」）。

## 讀取（不用等老師）

| 工具 | 什麼時候用 | 不要用在 | 用完接 |
|---|---|---|---|
| `whoami` | 這次對話第一次用 Qrio 時 | 每一步都呼叫 | 失敗或不是老師身分 → `qrio-connect` |
| `list_my_units` | 開始備課，判斷要接續還是新建；老師說「我上次那個」 | 需要完整內容（用 `get_unit`、`get_task`） | 接續 → `get_unit`／`get_task`；新的 → 存檔卡。只列最近編輯的 20 個（`total` 是全部的數量）；找不到時請老師到 Qrio 網站「我的專案」找，或貼專案頁網址 |
| `get_unit` | 讀整個單元：任務、學習目標、成功準則、活動、題目；老師貼來 Qrio 專案頁網址（網站「在 Claude 修改」複製的那段）時給 `url` | 只需要一個任務（用 `get_task`） | 找起點線索、接續；貼網址時用幾行告訴老師現況、問要改哪裡 |
| `get_task` | 接續一個任務；建立再檢核前讀回原任務；老師問「還缺什麼」 | 剛存完東西就再讀一次（寫入類回傳已經帶 `readiness`） | 依 `readiness` 引導下一步 |

## 請 Qrio 建議（不存檔、不用先問老師；呼叫前告訴老師要等一下：`refine_swbat` 幾秒、`refine_questions` 約 5～15 秒、`suggest_activity` 約 10～30 秒）

三個工具都要帶 `context`；知道科目、年級、教材單元時也一起帶，課綱代碼照 `curriculum.md` 原則第 5 點帶上（見 `fields.md`）。

| 工具 | 什麼時候用 | 前面要有 | 用完接 |
|---|---|---|---|
| `refine_swbat` | **必經**：有新的學習目標（包括改寫已存的）。你依老師意圖擬的草稿不先給老師看，擬好就送 | 草稿、context | 自己比 `original` 和 `refined`，一樣就說原文可以用（見 `fields.md`）→ 存檔卡 → `save_swbat`／`update_swbat`（帶 `briefId`） |
| `suggest_activity` | 學習目標已存，要 Qrio 出一份任務 | `swbatId`、context | 回傳完整題目、正解、判讀條件、暫定成功準則 → 先濃縮成設計卡片 → 題目確認 → `save_activity` |
| `refine_questions` | 老師自帶題目（`focus: all`，沒附正解的先自己補，見 `fields.md`）；老師改了 Qrio 的題目（`focus: all`，帶整組）；題目已定、要重列成功準則（`focus: cfs`）；老師改了文字題的正解、要 Qrio 補其他算對的寫法 | `swbatId`、題目、context | 自己歸納涵蓋缺口（見 `fields.md`）→ 題目確認 → 存檔 |

## 回報回饋（要等老師）

| 工具 | 什麼時候用 | 不要用在 | 注意 |
|---|---|---|---|
| `report_teacher_feedback` | 老師想做的事 Qrio 目前做不到；老師對 Qrio 有抱怨或建議 | 備課內容、和 Qrio 無關的事、你自己的推測 | 先給老師看摘要，老師明確同意才呼叫；同一件事一個對話一次；寫法見 `SKILL.md`「規則」 |

## 新增（都要等老師）

| 工具 | 什麼時候用 | 注意 |
|---|---|---|
| `create_unit` | 存檔卡上是新單元 | 先用 `list_my_units` 確認沒有相同的 |
| `save_task` | 存檔卡上的任務；建立再檢核任務 | `title`、`description` 學生看得到 |
| `save_swbat` | 存檔卡上的學習目標 | 來自 Qrio 建議就帶 `briefId`；一個任務可以有好幾個學習目標 |
| `save_activity` | 題目確認選「好，到 Qrio 派發」 | 名稱、分鐘、說明、題目（至少一題）、成功準則一起存；活動排在任務最後 |
| `save_question` | 在已存的活動最後補一題 | 補題之後，成功準則可能沒對到它 → 問老師要不要重列 |
| `save_cfs` | 單獨加一條成功準則（題目都已存） | 每個學習目標 1～4 條（延伸另成一條「挑戰」）；至少對到一題 |

## 修改（都要等老師）

| 工具 | 什麼時候用 | 注意 |
|---|---|---|
| `update_unit`、`update_task` | 改名稱或說明 | 只改有給的欄位 |
| `update_swbat` | 改學習目標文字（先經過 `refine_swbat`） | 題目和成功準則不會自動跟著改；意思變很多時，問老師要不要重看題目 |
| `update_activity` | 改活動名稱、分鐘、說明 | 不影響題目和成功準則 |
| `update_question` | 改題目 | **作答方式不能換**（要換就刪了再加）。題目文字、選項、單選多選有變 → 對到這題的成功準則會被丟棄，呼叫前先告訴老師；只改正解、答案寫法、輸入限制、判讀條件不會丟棄。`options`、`boundaries`、`answerPatterns` 都是整組取代 |
| `update_cfs` | 改成功準則文字或對到的題目 | `questionIds` 整組取代，要把原本的也帶上；已丟棄的不能改 |

## 丟棄、刪除（都要等老師明確同意）

| 工具 | 什麼時候用 | 注意 |
|---|---|---|
| `delete_question` | 老師要刪一題；要換作答方式（先存新題再刪舊題） | 無法復原；活動至少留一題；對到這題的成功準則會被丟棄 |
| `discard_cfs` | 老師不要這條成功準則，或要換成新的 | 保留紀錄但不再使用；換新的時先存新的再丟舊的 |

## 每次寫入之後

- 有成功準則被丟棄：**一定要告訴老師**是哪幾條、為什麼，並提議用 `refine_questions`（`focus: cfs`）重列。
- 看 `readiness`：還沒好時用一句話告訴老師還缺什麼，並提議下一步；好了就寫老師接下來要做的事，附 `url`，例如「存好了。到 Qrio 先看學生看到的畫面，沒問題就派給班級：〔連結〕」。
- 存檔回「找不到這次建議，請不帶 briefId 再存一次。」：拿掉 `briefId` 再呼叫一次，其他不變。
- 派發過的任務照樣可以改：派發時 Qrio 已經另存一份給學生，改的內容只影響之後的派發。
- 老師也可能在 Qrio 網站直接改過文字、題目或選項：要改之前先用 `get_unit`／`get_task` 讀最新的。
- 不要把回傳的 JSON 貼給老師；講重點、附連結。

## 串起來的流程

### 新備課（例：五年級「異分母比大小」出場券）

| # | 老師／你 | 工具 | 等老師 |
|---|---|---|---|
| 1 | 「下週五年級要上分數比大小，幫我做一份出場券」 | `whoami` → `list_my_units` | — |
| 2 | 背景對齊課綱（查官方課綱原文，代碼與來源寫進【課綱對齊】、放進 `curriculumCodes`）；老師已說清楚，跳過課綱確認卡；你擬學習目標草稿 | `refine_swbat` → briefId A | — |
| 3 | 存檔卡：學習目標＋「分數」單元＋任務名稱 → 老師「好」 | `create_unit`（需要時）→ `save_task` → `save_swbat`（briefId A） | ✓ 存檔卡 |
| 4 | 猜起點，寫進 context | `suggest_activity` → briefId B | — |
| 5 | 設計卡片：每題一行＋起點＋錯法 → 老師補「有人會分子分母一起加」 | `suggest_activity`（context 補上老師的話）→ briefId C | 起點 |
| 6 | 題目確認：完整題目與成功準則 → 老師選「好，到 Qrio 派發」 | `save_activity`（briefId C） | ✓ 題目確認 |
| 7 | 到網站派發 | 給老師 `url` | 在 Qrio 網站確認 |

### 換了一個對話接續

1. 老師貼了專案頁網址 → `get_unit(url)`；否則 `list_my_units` → 找到單元 → `get_unit` 或 `get_task`。
2. 用幾行告訴老師目前存了什麼、還缺什麼（`readiness`）。
3. 要請 Qrio 建議時，從 `get_task` 的 `latestContext.context` 開始，補上這次的新討論再呼叫；`latestContext` 的科目、年級、教材單元、課綱代碼也一起沿用（`[]` 就不帶）。不要重問老師已經講過的事。

### 老師自帶題目（例：校長出的四題入場券，選「照原樣用」）

1. 課綱確認卡（老師的話已透露用法就不出三個選項）→ 從題目推出學習目標 → `refine_swbat` → 存檔卡 → `save_task`、`save_swbat`。
2. 有唯一答案卻沒附正解的題目，你先算出來填進 `answerText`／`correct`（見 `fields.md`）。
3. `refine_questions`（`focus: all`，每題給 `key`＋題目欄位；context 寫【老師提供的題目與用法】）。
4. 自己歸納涵蓋缺口，照原樣用最多提一句 → 題目確認（你補的正解標「我補的，請確認」）→ **等老師** → `save_activity`（題目用 `suggested`；`unsavedRefs` 換成 `questionIndexes`；帶 briefId）。**照原樣用時**，就算 `suggested` 改了題目文字或選項（`changed: true`），也一律存老師的原文與原選項，只取 `suggested` 的 `answerPatterns`、`boundaries`，Qrio 的改法最多提一句。

### 換作答方式（例：文字題改成選擇題）

1. 告訴老師要刪掉舊題再新增，對到這題的成功準則會被丟棄 → **等老師**。
2. `save_question`（新題）→ `delete_question`（舊題）。先存新的再刪舊的，活動才不會只剩 0 題；新題排在活動最後，要調順序請老師到網站拖曳。
3. 照下一個流程從第 2 步接著做。

### 改題目之後重列成功準則

1. 老師要改第 2 題的文字 → 先告訴老師對到這題的成功準則會被丟棄 → **等老師** → `update_question`。
2. 告訴老師哪條成功準則已丟棄。
3. `refine_questions`（`focus: cfs`，這個活動的題目都帶 `questionId`，context 寫老師為什麼改）。
4. 給老師看 → **等老師** → 新的用 `save_cfs`，沿用既有的用 `update_cfs`。
