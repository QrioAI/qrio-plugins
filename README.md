[繁體中文](README.zh-TW.md)

# Qrio Plugins

The Claude plugin marketplace from Qrio.

| Plugin | Description |
|---|---|
| [Qrio](plugins/qrio/README.md) (`qrio`) | Design learning tasks that make student thinking visible, from quick exit tickets to project-based learning (PBL), then see what each student understands and what to teach next. |

## Installation

### Claude (web or desktop app)

1. Go to **Customize > Plugins** and choose **Add marketplace**.
2. Paste `https://github.com/QrioAI/qrio-plugins` and wait for it to sync.
3. Install **Qrio**.
4. Open the plugin's **Connectors** tab, click **Connect**, sign in with your Qrio account, and approve access.

Only activated teacher accounts can authorize the connection. Qrio is opening to more teachers soon: [join the waitlist](https://docs.google.com/forms/d/e/1FAIpQLScdLRIk041WCWigpXI7QNxeDH9f_NwPnPYHDK5F4wb6n5MXsA/viewform) and we'll tell you first. Teaching at a partner school? Email contact@qrio.ai to activate your account.

### Claude Code

```
/plugin marketplace add https://github.com/QrioAI/qrio-plugins.git
/plugin install qrio@qrio
```

After installing, type `/mcp` and select `qrio` to sign in.

## Getting started

In a conversation, say "Help me plan a lesson", or just describe what you want to teach.

Learn more: https://qrio.ai
