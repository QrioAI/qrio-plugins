[繁體中文](README.zh-TW.md)

# Qrio (Claude plugin)

Design learning tasks that make student thinking visible, from quick exit tickets to project-based learning (PBL), then see what each student understands and what to teach next.

A right answer can hide a guess, and an open-ended project has no answer key at all. Qrio helps teachers turn any teaching idea into a learning task that makes student thinking visible, then see what each student understands and what to teach next. Use it for formative assessment such as entry tickets, exit tickets and quick checks for understanding, for worksheets, and for the inquiry-based, problem-based and project-based learning (PBL) that is hardest to plan, run and assess.

With this plugin, teachers plan lessons together with AI in Claude and save their plans to Qrio Learning Engine.

## What's included

- **Qrio connection** (MCP connector): once you authorize it with your own Qrio account, Claude can read and write your lesson plans in Qrio (units, tasks, learning objectives, success criteria, questions, and answer keys). It can also ask Qrio to check learning objectives, write questions, and map each question to the success criteria it looks at.
- **Three skills**:
  - `qrio-connect`: checks the connection and, if you aren't connected, walks you through authorization.
  - `qrio-about`: explains what Qrio can do for teachers and which steps happen on the Qrio website.
  - `qrio-lesson-prep`: plans a lesson step by step, starting from your teaching goal, and saves it to Qrio.

## How to use

1. In claude.ai, go to **Customize > Plugins** and add this plugin.
2. In the plugin's **Connectors** tab, click **Connect**, sign in with your Qrio account, and approve access. Only activated teacher accounts can authorize the connection. If yours isn't activated yet, [join the waitlist](https://docs.google.com/forms/d/e/1FAIpQLScdLRIk041WCWigpXI7QNxeDH9f_NwPnPYHDK5F4wb6n5MXsA/viewform), or email contact@qrio.ai if you teach at a partner school.
3. In a conversation, say "Help me plan a lesson", or just describe what you want to teach.

## Data sent to Qrio

- **Saving**: Claude saves the lesson plan content you have confirmed to Qrio (learning-engine.qrio.ai) only after you agree.
- **Asking Qrio for suggestions**: Claude includes a short planning background that summarizes the key points you have discussed with it, such as the confirmed teaching goal, the purpose of the task, the general situation of your students, and what you thought of earlier suggestions. This helps the suggestions fit what you have in mind. Claude also includes the subject, grade, textbook unit, and the matching curriculum standard codes with their sources (taken from your lesson plan if it has them; otherwise Claude looks them up in the official curriculum). Qrio saves this background with its suggestions so you can pick up the plan later, and for support and troubleshooting. Claude tells you before sending it for the first time, and you can ask to see it first or say what to leave out. The background does not include student names or other information that could identify a student.
- **Sending feedback about Qrio**: when you want to do something Qrio can't do yet, or you have a complaint or suggestion about Qrio, Claude drafts a summary, shows it to you, and asks whether you want to send it to the Qrio team so we know what to improve. It is sent only after you agree, and you can edit it first or choose not to send it. The summary does not include student names.
- **Another AI model writes Qrio's suggestions**: when you ask Qrio to check an objective, suggest an activity or review questions, Qrio sends your draft and planning background to a model run by OpenAI. OpenAI's model, not Claude, writes the result. It also interprets student answers, which are sent without names, student numbers or seat numbers.
- **Student data**: students answer on the Qrio website, not in Claude. Qrio uses student names, student numbers, classes, seat numbers and answers only to deliver tasks, interpret answers and prepare reports for their teacher and school. The teacher who assigned the task can see them. Authorized Qrio staff can access them only for support, fixing problems, security or legal obligations. Our service providers process them only to run Qrio.
- **Help improve Qrio (optional, off by default)**: only if you turn this on, the Qrio team analyzes de-identified planning background, Qrio's suggestions and your edits to improve the product experience. It does not include student answers. Everything works the same if you leave it off, and you can change it anytime in Qrio under Settings > Privacy (隱私).
- Qrio does not receive your full conversation with Claude.

For details, see the [Qrio Learning Engine Privacy Policy](https://learning-engine.qrio.ai/privacy).

## License

Qrio Plugin License 1.0. See [LICENSE](LICENSE).
