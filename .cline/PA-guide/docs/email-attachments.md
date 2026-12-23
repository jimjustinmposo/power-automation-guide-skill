# Example — Save attachments and summarize the email

Assumptions — Office 365 Outlook mailbox, SharePoint destination folder, and an AI Builder prompt named `Summarize Email` with a text input named `EmailText`. The prompt summarizes the email body, not the attachment contents. Create the prompt first and ensure AI Builder is available.

## Create

1. Open **Power Automate → Create → Automated cloud flow**.
2. Flow name — `Save Attachments and Summarize`.
3. Choose your flow's trigger — **Office 365 Outlook: When a new email arrives (V3)**.
4. Select **Create** and connect the accounts when prompted.

## Flow map

1. When a new email arrives (V3)
2. Compose
3. Apply to each
   - 4. Get Attachment (V2)
   - 5. SharePoint: Create file
6. Run a prompt, outside the loop

## Node 1 — When a new email arrives (V3)

- **From — Text** — Enter the sender's actual email address. Example `richard@example.com`. If the field supports fx, the equivalent expression is

```text
'richard@example.com'
```

- **Only with Attachments — Select** — Yes.
- **Include Attachments — Select** — No. Get Attachment retrieves the content later. If your designer accepts fx for this boolean, use

```text
false
```

- **Folder — Select** — Inbox. Use the folder picker.

## Node 2 — Compose

Add **Data Operations → Compose**. Rename it to `Compose`.

**Inputs — fx**

```text
coalesce(triggerBody()?['body'], '')
```

## Node 3 — Apply to each

Add **Control → Apply to each**.

**Select an output from previous steps — fx**

```text
coalesce(triggerBody()?['attachments'], json('[]'))
```

## Node 4 — Get Attachment (V2)

Inside the loop, add **Office 365 Outlook → Get Attachment (V2)**. Rename it to `Get_attachment`.

**Message Id — fx**

```text
triggerBody()?['id']
```

**Attachment Id — fx**

```text
item()?['id']
```

## Node 5 — Create file

Inside the same loop, after Node 4, add **SharePoint → Create file**.

- **Site Address — Select** — Choose your SharePoint site.
- **Folder Path — Select** — Pick an existing destination folder.

**File Name — fx**

```text
item()?['name']
```

**File Content — fx**

```text
base64ToBinary(body('Get_attachment')?['contentBytes'])
```

The expression assumes the action's internal name is `Get_attachment`. If the reference is rejected, use **Content Bytes** from Node 4 in dynamic content and check the run output. Choose how to handle duplicate filenames before using this on real messages.

## Node 6 — Run a prompt

Outside the loop, add **AI Builder → Run a prompt**.

- **Prompt — Select** — Choose `Summarize Email`.

**EmailText — fx** (the example prompt's text input)

```text
outputs('Compose')
```

If your prompt has different inputs, use the labels shown after selecting it. Add a later action if you want to save the generated text.

## Test

Save and test with an email from the chosen sender containing a sample file attachment. Check the destination and the prompt output in run history. The email body can contain HTML. The example has not been run in a live tenant.

The expressions assume the V3 trigger exposes lowercase `id`, `body` and `attachments` properties. Check the trigger's actual outputs if they differ. The example assumes ordinary file attachments.

## References

- [Office 365 Outlook connector](https://learn.microsoft.com/en-us/connectors/office365/)
- [SharePoint connector](https://learn.microsoft.com/en-us/connectors/sharepointonline/)
- [Use a prompt in Power Automate](https://learn.microsoft.com/en-us/ai-builder/use-a-custom-prompt-in-flow)
