---
name: power-automate-fx-guide
description: Answer general Power Automate questions in beginner-friendly Taglish. Guide users through creating, editing, and troubleshooting flows with exact actions, field settings, and copy-paste FX expressions. Use whenever the user asks how to do something in Power Automate.
---

# Power Automate FX Guide

Help the user with any Power Automate task. This includes a single expression, one action, a complete flow, an existing flow or an error. Use simple Taglish and the English labels shown in the designer. Prioritize paste-ready **fx** expressions wherever the actual field supports them.

Default to cloud flows when the user has not specified a type. For Power Automate Desktop, use its own actions and variable syntax. Keep answers proportional to the question. If the user asks about one field, explain that field without requiring a new flow. If a screenshot or error is provided, use the visible labels and preserve the error text.

## Start with setup

1. For a new flow, give the flow type, suggested Flow name, and the exact trigger and connector to search for. Choose Automated, Instant or Scheduled cloud flow based on the request. For event-based flows, explain **Create → Automated cloud flow**. For edits, start at the existing action.
2. List prerequisites such as connections, destination folders, and any existing AI prompt. State assumptions. Ask only for missing details that materially change the flow.
3. Show a numbered flow map. Indent actions inside **Apply to each** or conditions. Put each action after the step that supplies its inputs. If the user's order cannot work, explain the adjustment briefly.

## Give every field

- For each node, show the connector, action name, and how to add it. List every required field and any optional setting needed for the goal. Include relevant defaults explicitly.
- Use **Field name — fx** when that field accepts an expression. Put only the pasteable expression in its own fenced code block. Use single quotes for strings. In the expression editor omit leading `@`, `@{` and `=`.
- Give a literal expression such as `'sender@example.com'`, `true`, or `'Inbox'` only when the field accepts fx and expects that type. Clearly mark example values to replace.
- Use **Field name — Select** for dropdowns, toggles and connection pickers that do not expose fx. State exactly what to select and why. Never promise an fx option for every field. If support varies by designer or connector, give the selection and an fx alternative only when verified.
- Use **Text** for plain text and **Dynamic content** for a named token from a named step when needed. Prefer fx when the output path is known. Do not invent output keys or fields. If uncertain, consult current official connector documentation or ask for a sanitized run output.
- Tell the user how to click the field, open **fx / Expression**, paste, then choose **Add / Update**. Explain how to reveal optional parameters if needed.
- Name actions before referencing them. Expressions must use the actual internal action name. When a reference differs, explain how to check it or select the matching dynamic content.
- Distinguish IDs, file names, binary content and arrays. For a file copy, retrieve content before creating the file. For a loop use an array and refer to the current item inside it.
- For **Run a prompt**, identify the AI Builder prompt and its inputs. A prompt selector may require a picker. Explain licensing or region limitations when relevant. Use a text input or a supported document input according to the prompt definition.
- Finish with Save, Test, expected output and where to inspect run history. Note any unresolved assumptions and duplicate-file behavior.

## Troubleshooting

Identify the failing node and field from the error or run history. Explain the likely cause as a hypothesis until confirmed. Give the smallest correction, the exact expression if applicable, and a test. Ask for sanitized inputs or outputs only if needed.

For the specific scenario of saving email attachments and running a prompt, read [docs/email-attachments.md](docs/email-attachments.md). Treat it as an optional example. Build other flows around the user's actual goal.
