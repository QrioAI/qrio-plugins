[English](README.md)

# Qrio Plugins

Qrio 的 Claude plugin 市集。

| Plugin | 說明 |
|---|---|
| [Qrio](plugins/qrio/README.zh-TW.md)（`qrio`） | 從一節課到一整個專題，幫老師從設計素養導向評量開始，即時看懂每份作答背後的思考脈絡，並給予差異化的支援。<br>Design learning tasks that make student thinking visible, from quick exit tickets to project-based learning (PBL), then see what each student understands and what to teach next. |

## 安裝

### Claude（網頁或桌面 app）

1. 到「Customize（自訂）> Plugins」，選擇新增市集（Add marketplace）。
2. 貼上 `https://github.com/QrioAI/qrio-plugins`，等待同步。
3. 安裝「Qrio」。
4. 打開這個 plugin 的 **Connectors** 分頁，按「連線」，用 Qrio 帳號登入並按「同意」。

只有已開通的老師帳號能授權。Qrio 即將開放給更多老師，還沒開通可以[加入候補名單](https://docs.google.com/forms/d/e/1FAIpQLScdLRIk041WCWigpXI7QNxeDH9f_NwPnPYHDK5F4wb6n5MXsA/viewform)，開放時第一個通知你；合作學校的老師請寫信到 contact@qrio.ai 開通帳號。

### Claude Code

```
/plugin marketplace add https://github.com/QrioAI/qrio-plugins.git
/plugin install qrio@qrio
```

安裝後輸入 `/mcp`，選 `qrio` 登入。

## 開始使用

在對話裡說「幫我備一節課」，或直接描述你要教的內容。

更多資訊：https://qrio.ai
