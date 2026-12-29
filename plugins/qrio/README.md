[繁體中文](README.zh-TW.md)

# Qrio (Claude plugin)

See how each student is thinking as they work, from a single lesson to a full project, and give each one the support they need in time.

With this plugin, teachers plan lessons together with AI in Claude and save their plans to Qrio Learning Engine.

## What's included

- **Qrio connection** (MCP connector): once you authorize it with your own Qrio account, Claude can read and write your lesson plans in Qrio (units, tasks, learning objectives, success criteria, questions, and answer keys). It can also ask Qrio to check learning objectives, write questions, and map each question to the success criteria it looks at.
- **Three skills**:
  - `qrio-connect`: checks the connection and, if you aren't connected, walks you through authorization.
  - `qrio-about`: explains what Qrio can do for teachers and which steps happen on the Qrio website.
  - `qrio-lesson-prep`: plans a lesson step by step, starting from your teaching goal, and saves it to Qrio.

## How to use

1. In claude.ai, go to **Customize > Plugins** and add this plugin.
2. In the plugin's **Connectors** tab, click **Connect**, sign in with your Qrio account, and approve access. Only activated teacher accounts can authorize the connection.
3. In a conversation, say "Help me plan a lesson", or just describe what you want to teach.

## Data sent to Qrio

- **Saving**: Claude saves the lesson plan content you have confirmed to Qrio (learning-engine.qrio.ai) only after you agree.
- **Asking Qrio for suggestions**: Claude includes a short planning background that summarizes the key points you have discussed with it, such as the confirmed teaching goal, the purpose of the task, the general situation of your students, and what you thought of earlier suggestions. This helps the suggestions fit what you have in mind. Claude also includes the subject, grade, textbook unit, and the matching curriculum standard codes with their sources (taken from your lesson plan if it has them; otherwise Claude looks them up in the official curriculum). Qrio keeps this background and uses it to improve its suggestions. Claude tells you before sending it for the first time, and you can ask to see it first or say what to leave out. The background does not include student names or other information that could identify a student.
- **Sending feedback about Qrio**: when you want to do something Qrio can't do yet, or you have a complaint or suggestion about Qrio, Claude drafts a summary, shows it to you, and asks whether you want to send it to the Qrio team so we know what to improve. It is sent only after you agree, and you can edit it first or choose not to send it. The summary does not include student names.
- Qrio does not receive your full conversation with Claude.
