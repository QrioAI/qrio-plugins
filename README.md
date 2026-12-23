# Qrio Plugins

Qrio 的 Claude plugin 市集。

| Plugin | 說明 |
|---|---|
| [Qrio 學習引擎](plugins/qrio/README.md)（`qrio`） | 在 Claude 裡備課，存進 Qrio Learning Engine |

## 安裝

### Claude（網頁或桌面 app）

1. 到「Customize（自訂）> Plugins」，選擇新增市集（Add marketplace）。
2. 貼上 `https://github.com/QrioAI/qrio-plugins`，等待同步。
3. 安裝「Qrio 學習引擎」。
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
