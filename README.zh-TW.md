[English](README.md)

# Qrio Plugins

Qrio 的 Claude plugin 市集。

| Plugin | 說明 |
|---|---|
| [Qrio](plugins/qrio/README.zh-TW.md)（`qrio`） | 從一節課到一整個專題，幫老師從設計素養導向評量開始，即時看懂每份作答背後的思考脈絡，並給予差異化的支援。<br>See how each student is thinking as they work, from a single lesson to a full project, and give each one the support they need in time. |

## 安裝

### Claude（網頁或桌面 app）

1. 到「Customize（自訂）> Plugins」，選擇新增市集（Add marketplace）。
2. 貼上 `https://github.com/QrioAI/qrio-plugins`，等待同步。
3. 安裝「Qrio」。
4. 打開這個 plugin 的 **Connectors** 分頁，按「連線」，用 Qrio 帳號登入並按「同意」。

只有已開通的老師帳號能授權；還沒開通請聯絡 Qrio 團隊。

### Claude Code

```
/plugin marketplace add https://github.com/QrioAI/qrio-plugins.git
/plugin install qrio@qrio
```

安裝後輸入 `/mcp`，選 `qrio` 登入。

## 開始使用

在對話裡說「幫我備一節課」，或直接描述你要教的內容。

更多資訊：https://qrio.ai
