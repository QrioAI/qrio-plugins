# Qrio 工具的欄位填法

> 依 Qrio 連線（learning-engine.qrio.ai）的工具寫成。參數名、筆數和長度上限以工具說明為準；工具回錯誤時照錯誤訊息修正再呼叫一次。

ID 類欄位（`unitId`、`taskId`、`swbatId`、`activityId`、`questionId`、`cfsId`）一律用工具回傳的數字，不要自己猜；找不到就先 `list_my_units`、`get_unit` 或 `get_task`。

## `context`（三個建議工具）

見 `context.md`。三個工具都要帶，每次都是完整的一份。

## `subjects`、`grades`、`textbookUnits`、`curriculumCodes`（三個建議工具，選填）

**沒有就不帶**，不追問老師；有的話每次呼叫都帶上目前已知的全部。

| 欄位 | 填法 |
|---|---|
| `subjects` | 用工具說明列的代碼（例如國語是 `chinese`）；對不上就不帶，科目寫在 context |
| `grades` | 「五年級」→ `[5]`；「三到六年級混齡」→ `[3, 4, 5, 6]`；國中一年級是 7 |
| `textbookUnits` | 照老師的說法，例如 `["康軒五上第九單元"]` |
| `curriculumCodes` | 老師資料上有就照原文抄（以老師給的為準）；沒有就填你從官方來源**查到原文**的代碼（見 `curriculum.md` 原則第 5 點）。只抄代碼本身，例如 `["N-5-4", "n-III-6"]`；條文摘要和來源寫在 context 的【課綱對齊】 |

常見錯誤：只憑記憶寫代碼、沒有查到原文；代碼和【課綱對齊】列的不一致；把學習階段（I～V）當年級。

## `briefId`

用在 `save_swbat`、`update_swbat`、`save_activity`、`save_question`、`update_question`、`save_cfs`、`update_cfs`。

- 存的內容是從某一次 Qrio 建議來的，就帶那次回傳的 `briefId`，**老師後來有修改也照樣帶**。
- 好幾次建議都有參與（例如先 `suggest_activity`、再 `refine_questions`）：帶**最後一次**的。
- 老師完全自己寫、或看過建議但決定不用：不帶。
- 存檔回「找不到這次建議，請不帶 briefId 再存一次。」：內容沒有存進去；拿掉 `briefId`、其他不變，再呼叫一次。

## `refine_swbat`

- `statement`：老師自己寫的照原文送；你擬的送草稿，**不先給老師看**，context 註明「草稿由 Claude 依老師的意圖擬寫，老師還沒看過」，並寫出老師的原話。
- `swbatId`：改寫已存的學習目標時才給。
- 回傳：`refined`（Qrio 的版本）、`original`、`notes`（改了什麼、為什麼）。**自己比 `original` 和 `refined`**：一樣（只差標點空白也算一樣）＝原文可以用，存檔卡上放原文，附一句「原文就可以」和 `notes` 的理由，不擺兩版；不一樣才把 Qrio 的版本放上存檔卡（老師自己寫的，原文和 Qrio 版都列，讓老師選）。`prerequisites`、`targets` 目前一律是空的，不用理會。回傳 `demo: true` 時是示範內容，要告訴老師。

## `suggest_activity`

- `idea`：老師對**這份任務**的具體要求，例如「10 分鐘出場券、3 題」。意圖放 context，不要塞進 `idea`。
- `expressions`：老師明確指定作答方式才帶（「全部用選擇題」→ `["choice"]`、「要畫圖」→ `["draw"]`）；沒指定就不帶。

## 題目的欄位（`save_activity` 的每題、`save_question`、`refine_questions` 的每題）

| 欄位 | 什麼時候有 | 填法 |
|---|---|---|
| `expression` | 每題 | `choice` 選擇、`text` 文字、`draw` 數位白板；存了就不能換 |
| `prompt` | 每題 | 題目全文，學生看得到 |
| `options` | 選擇題必填 | 2～6 個選項，依順序 |
| `multiple` | 選擇題 | 要選好幾個才算對時 `true`；預設單選 |
| `correct` | 選擇題 | 正確選項的索引，**從 0 起**；投票題不帶或 `[]` |
| `answerText` | 有唯一答案的文字題 | 老師看得懂的正確答案，例如「27」；空字串＝沒有 |
| `answerPatterns` | 有 `answerText` 時選填 | 其他算對寫法的正規表示式，老師看不到；照 Qrio 回傳的帶 |
| `format` | 文字題 | `digits` 只能輸入數字；預設 `free` |
| `boundaries` | 開放的文字題、白板題、理由題 | 判讀條件，一條一句；照 Qrio 回傳的帶，老師改過就用老師的。老師在設計時不必看 |

- **從 Qrio 建議來的題目，存檔時把正解、`answerPatterns`、`boundaries` 一起帶上**，沒帶就不會存。
- 老師刪了某一題或調換順序：正解和判讀條件跟著它那一題走，不要對錯題。
- 不要自己寫判讀條件補上；老師要改時照老師的話改。
- **不要自己寫 `answerPatterns`**：只原樣存 Qrio 建議裡的。改了 `answerText` 而沒帶 `answerPatterns`，舊的會被清掉；要補就用 `refine_questions` 請 Qrio 給一份。
- 工具說明裡把 `boundaries` 叫「判讀重點」，就是這裡的判讀條件；設計時一樣不給老師看。

### 老師的題目沒有正解時：你先補

Qrio（`refine_questions`）**不會替沒有正解的題目補正解**：送進去的文字題沒有 `answerText`，回來也不會有，還會被當成開放題出判讀條件；選擇題沒有 `correct` 也會被當成投票題。所以老師自帶的題目裡，**有唯一答案、卻沒附答案的題目**，在呼叫 `refine_questions` **之前**由你算出答案：

1. 填進那題的 `answerText`（數字題同時帶 `format: "digits"`）；不確定答案時不要猜，在題目確認時問老師。
2. context 寫一句「第 N 題的正解由 Claude 補，老師還沒確認」。
3. 題目確認時在那題標「✅ 正解：27（我補的，請確認）」；老師更正就用老師的，用 `update_question` 或存檔前直接改。
4. 有正解的題目 Qrio 會補 `answerPatterns`、不出判讀條件，照它回傳的存。

選擇題同樣先自己判斷，填進 `correct`（索引從 0 起）；投票題（沒有對錯）不填。

## `refine_questions`

- `questions[]`：這次要檢查的題目，通常是正在處理的這個活動的題目，依順序。同一個學習目標底下的其他題目，Qrio 會自己讀。
  - 已存、沒改：只給 `{ questionId }`。
  - 已存、老師在對話裡改了但還沒存：`questionId`＋**完整的題目欄位**（`expression`、`prompt` 一定要給）。
  - 還沒存的題目：給 `key`（自己取，例如 `k1`，不能以 `#` 開頭）＋完整的題目欄位。
- `focus`：`all`＝檢查題目、補判讀條件與其他算對的寫法、列成功準則；`cfs`＝題目已定案，只列成功準則。
- 回傳的每題：`ref`、`questionId`、`original`、`suggested`（都是完整的題目欄位）、`changed`、`discardsCfs`、`reason`。`changed: false` 的不用跟老師講；`discardsCfs: true` 的，照著改之前先告訴老師會丟棄哪條成功準則（從 `get_task` 找出 `questionIds` 含這題的）。Qrio 不會換作答方式，也不會改文字題的正解。
- 回傳的成功準則：`statement`、`refs`、`questionIds`（已存的題目）、`unsavedRefs`（還沒存的題目，是你給的 `key`）、`existingCfsId`。

### 涵蓋缺口：你自己歸納

Qrio 不會另外回報這組題目缺了什麼，你要自己看，在題目確認時依老師選的用法說：

- **怎麼看**：把回傳的成功準則各對到哪幾題，對照 context 的【學習階梯】和學習目標。找兩件事：① 學習目標需要、但沒有任何一題看得出來的那一段（例如沒有一題請學生說理由）；② 好幾題看的是同一階、同一件事（交卷後分不出學生差在哪）。`notes`、`reason` 提到的缺口也算。
- **照原樣用**：最多一句、不擋路，例如「這四題都在同一階，報告會看不出誰說得出理由；要的話我可以補一題」。
- **幫我看看**：具體建議補哪一題或刪哪一題、為什麼，老師可以拒絕。
- 沒有缺口就不提。

## `save_activity`

- `title`、`minutes`（1～40）、`description`：用 `suggest_activity` 回傳的，老師改過就用老師的。老師自帶題目時，名稱與分鐘照任務形式的預設（見 `design.md`），寫在題目確認上讓老師改。
- `questions[]`：老師定案的題目，依順序，至少一題；從 `suggest_activity` 來的，**去掉 `key`** 原樣放進來。
- `cfs[]`：每條至少對到一題。

| 情況 | 怎麼填 |
|---|---|
| 對到這次一起存的題目 | `questionIndexes`：這次 `questions[]` 的第幾題，**從 0 起** |
| 沿用同一個學習目標的既有成功準則 | `existingCfsId`＋`questionIndexes`（`statement` 可省略） |

- 從 `suggest_activity` 來：`questionIndexes` 可以直接用，**前提是老師沒有刪題、調換順序**；有的話要重新對應。它回傳的 `questionIds`（也對到的既有題目）`save_activity` 不收；要接上，存完後用 `update_cfs`（`questionIds` 整組帶）。
- 從 `refine_questions` 來（題目還沒存）：成功準則的 `unsavedRefs` 是你給的 `key`，依你在 `questions[]` 裡放的順序換成 `questionIndexes`。
- `questions[]` 最多 20 題。
- 常見錯誤：index 從 1 開始；老師刪了一題，index 沒跟著改；漏了 `title` 或 `minutes`；同一個學習目標超過 4 條成功準則（存檔不會擋，但 readiness 會要求每個學習目標 1～4 條，算上既有的）。

## `save_cfs`、`update_cfs`

- `statement`：老師的語言（成功準則不給學生看），通常用 Qrio 建議的版本，老師改過就用老師的。
- `questionIds`：同一個學習目標底下已存的題目。`update_cfs` 是**整組取代**。
- Qrio 建議沿用既有的成功準則（`existingCfsId`）時，用 `update_cfs` 接上題目，不要再 `save_cfs` 一條重複的。

## `update_question`

- 只改有給的欄位。
- 題目文字、選項、單選多選有變 → 對到這題的成功準則會被丟棄，呼叫前先告訴老師。
- 只改 `correct`、`answerText`、`answerPatterns`、`format`、`boundaries` → 不會丟棄。
- `options`、`boundaries`、`answerPatterns` 是整組取代：只改其中一條，也要帶完整的新清單（先從 `get_task` 拿到目前的整組）。
- `expression` 不能改：要換作答方式就先 `save_question`（新題）再 `delete_question`（舊題），見 `tools.md`。
- 回傳的 `discardedCfsIds` 不是空的：Qrio 不會自動補，告訴老師 → `refine_questions`（`focus: cfs`）→ 給老師看 → `save_cfs`。

## `create_unit`、`save_task`、`update_*`

- `create_unit.title`：單元主題，12 字內，例如「分數」。工具裡叫 unit，Qrio 網站上叫「專案」；只有一層，沒有子單元。
- `save_task.title`：這一堂課的名稱，學生看得到，例如「異分母比大小出場券」。
- `save_task.description`：**給學生看的任務說明**，不是給老師的備課筆記（備課筆記放 context）。沒有就不給。
- `update_*` 的說明欄位給空字串＝清掉；`update_activity` 可以改 `title`、`minutes`、`description`。
