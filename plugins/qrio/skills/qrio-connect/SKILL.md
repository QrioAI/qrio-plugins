---
name: qrio-connect
description: 確認老師和 Qrio 的連線與帳號狀態，沒連上時一步步引導。Use when the teacher wants to connect Qrio, uses Qrio for the first time in this conversation, asks "我連上 Qrio 了嗎", or when a Qrio tool is missing, fails, or returns an authorization error.
---

# 連線 Qrio

Qrio 的工具（`whoami`、`list_my_units` 等）來自這個 plugin 的 Qrio 連線。老師要先用自己的 Qrio 帳號授權，工具才會出現。

## 步驟

1. **先試 `whoami`。**
   - 成功：用一句話告訴老師目前以誰的身分連線、屬於哪個組織，然後回到老師原本要做的事。不要貼出整段回傳資料。
   - `role` 不是 `teacher` 或 `admin`：照理不會發生（只有老師能授權）。請老師回 Qrio 網站確認登入的帳號，必要時在連線設定裡中斷連線再重連一次。
2. **看不到 Qrio 工具，或工具回授權錯誤**：老師還沒連線，或連線過期。依老師用的介面說明：
   - **claude.ai 網頁、桌面 app、手機 app**：到「Customize（自訂）> Plugins」打開「Qrio」，在 **Connectors** 分頁按「連線」。也可以在「Customize > Connectors」找到 Qrio 連線。
   - **Claude Code**：輸入 `/mcp`，選 `qrio`，選登入。
   接著會打開 Qrio 的頁面：
   - 還沒有 Qrio 帳號可以在那頁註冊；已有帳號就登入。
   - 看到「授權 AI 連線到 Qrio」時按「同意」，就會自動回到 Claude。
   完成後請老師告訴你，你再試一次 `whoami`。
3. **Qrio 頁面顯示「Qrio is opening to more teachers soon.」（Qrio 即將開放給更多老師），或說帳號還沒開通**：Qrio 目前只開放給合作學校的老師。用老師的語言說下面這段（英文老師用 English，中文老師用中文），連結原樣附上；不要建議老師換帳號硬試，同一段對話只說一次。
   - English (default):
     "Qrio is opening to more teachers soon. Join the waitlist and we'll tell you first: https://docs.google.com/forms/d/e/1FAIpQLScdLRIk041WCWigpXI7QNxeDH9f_NwPnPYHDK5F4wb6n5MXsA/viewform
     Teaching at a partner school? Email contact@qrio.ai to activate your account, then connect again."
   - 中文：
     「Qrio 即將開放給更多老師。加入候補名單，開放時第一個通知你：https://docs.google.com/forms/d/e/1FAIpQLScdLRIk041WCWigpXI7QNxeDH9f_NwPnPYHDK5F4wb6n5MXsA/viewform
     合作學校的老師，請寫信到 contact@qrio.ai 開通帳號，開通後重新連線即可。」
   還沒連上之前，不要說內容已經存進 Qrio（見「注意」）。

## 注意

- 永遠不要請老師把密碼、驗證碼或 token 貼到對話裡。登入只在 Qrio 自己的頁面完成。
- 不要假裝已經存進 Qrio。工具沒有成功回傳之前，備課內容都只存在這段對話裡；要明白告訴老師。
- 連線問題處理完，就回到老師原本的任務（例如備課，見 `qrio-lesson-prep`）。
