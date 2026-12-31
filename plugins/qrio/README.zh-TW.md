[English](README.md)

# Qrio（Claude plugin）

從一節課到一整個專題，幫老師從設計素養導向評量開始，即時看懂每份作答背後的思考脈絡，並給予差異化的支援。

Design learning tasks that make student thinking visible, from quick exit tickets to project-based learning (PBL), then see what each student understands and what to teach next.

讓老師在 Claude 裡和 AI 一起備課，並把備課存進 Qrio Learning Engine。

## 內容

- **Qrio 連線**（MCP connector）：用老師自己的 Qrio 帳號授權後，Claude 可以讀寫老師在 Qrio 的備課（單元、任務、學習目標、成功準則、題目與正解），也可以請 Qrio 檢查學習目標、出題，並整理每一題看的是哪條成功準則。
- **三份 skill**：
  - `qrio-connect`：檢查連線狀態，沒連上時引導老師完成授權。
  - `qrio-about`：說明 Qrio 能替老師做什麼、哪些事回 Qrio 網站做。
  - `qrio-lesson-prep`：從確認教學目標開始，一步步備一節課並存進 Qrio。

## 使用方式

1. 在 claude.ai 的 Customize > Plugins 加入這個 plugin。
2. 在 plugin 的 Connectors 分頁按「連線」，用 Qrio 帳號登入並按「同意」。只有已開通的老師帳號能授權；還沒開通可以[加入候補名單](https://docs.google.com/forms/d/e/1FAIpQLScdLRIk041WCWigpXI7QNxeDH9f_NwPnPYHDK5F4wb6n5MXsA/viewform)，開放時第一個通知你；合作學校的老師請寫信到 contact@qrio.ai 開通帳號。
3. 在對話裡說「幫我備一節課」，或直接描述你要教的內容。

## 傳送的資料

- **存檔**：只有在老師同意後，Claude 才會把老師確認過的備課內容存進 Qrio（learning-engine.qrio.ai）。
- **請 Qrio 建議時**：Claude 會附上一段備課背景，整理你和 Claude 討論過的重點（確認的教學目標、任務用途、學生大概的狀況、你對前一次建議的看法等），讓建議更貼近你的想法；也會附上科目、年級、教材單元，以及對應的課綱代碼與出處（你的教案上有就用你的，沒有就由 Claude 從官方課綱查證）。Qrio 會保留這些背景，用來改進建議。第一次送出前 Claude 會告訴你，你可以要求先看內容，或指定哪些不要送。背景不會包含學生姓名等可以認出學生的資料。
- **回報對 Qrio 的回饋**：你想做的事 Qrio 目前做不到，或你對 Qrio 有抱怨、建議時，Claude 會擬一段摘要給你看，問你要不要回報給 Qrio 團隊，讓我們知道要改進什麼。你同意後才會送出，也可以先修改或選擇不回報。摘要不包含學生姓名。
- Qrio 不會收到你和 Claude 的完整對話。

詳見 [Qrio Learning Engine 隱私權政策](https://learning-engine.qrio.ai/privacy)（英文）。

## 授權

Qrio Plugin License 1.0，全文見 [LICENSE](LICENSE)。
