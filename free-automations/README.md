# Free AI Automations: 5 n8n Workflows

Five ready-to-import n8n workflows for solo builders and small teams. Each one uses Claude (Anthropic API) to write or sort text, and sends the results to Slack or email. Nothing is posted publicly on its own: every draft goes to you first.

> **Affiliate disclosure:** some links below are affiliate links. If you sign up through them, I may earn a commission at no extra cost to you.

| # | File | What it does | Trigger |
|---|---|---|---|
| 01 | `01-news-summary-to-slack-email.json` | Reads an RSS feed, summarizes the top 10 items into 5 bullets, and sends the summary to Slack and email | Every day at 08:00 |
| 02 | `02-rss-to-substack-draft.json` | Turns the week's RSS items into a Markdown newsletter draft and emails it to you, ready to paste into Substack | Every Friday at 09:00 |
| 03 | `03-x-viral-draft-generator.json` | Takes a topic and writes 5 different X post drafts (tip, failure story, build log, question, contrarian take), then sends them to Slack | Webhook |
| 04 | `04-blog-youtube-to-threads.json` | Takes a blog URL, or pasted YouTube transcript text, and writes 3 Threads post drafts | Webhook |
| 05 | `05-ai-support-inquiry-router.json` | Classifies a contact-form message as billing, bug, sales or other, rates its urgency, and posts it to the right Slack channel | Webhook |

## What you need

- **n8n**: self-hosted (free) or n8n Cloud → [N8N_LINK]
- **An Anthropic API key**, from console.anthropic.com
- **Slack and/or SMTP email credentials**, depending on the workflow

## Install (about 3 minutes per workflow)

1. In n8n, go to **Workflows → Import from File** and choose a `.json` file from `workflows/`.
2. Open the **Config** node and replace the example values: feed URL, Slack channel, email addresses and language.
3. Create a credential of type **Header Auth**:
   - Name: `x-api-key`
   - Value: your Anthropic API key

   Select this credential in every node whose name starts with **Claude ·**.
4. Select your Slack credential in the Slack nodes and your SMTP credential in the email nodes.
5. Click **Test workflow**. When it works, toggle **Active**.

## Calling the webhook workflows

```bash
# 03 · X drafts
curl -X POST https://YOUR-N8N/webhook/x-draft-generator \
  -H "Content-Type: application/json" -d '{"topic": "shipping a side project in a weekend"}'

# 04 · Threads drafts from a blog post
curl -X POST https://YOUR-N8N/webhook/repurpose-to-threads \
  -H "Content-Type: application/json" -d '{"url": "https://example.com/my-post"}'

# 05 · Support inquiry
curl -X POST https://YOUR-N8N/webhook/support-inquiry \
  -H "Content-Type: application/json" \
  -d '{"name": "Alex", "email": "alex@example.com", "message": "I was charged twice this month"}'
```

Use the **Test URL** (`/webhook-test/...`) while building, and the **Production URL** (`/webhook/...`) once the workflow is active.

## Change the model

Each workflow's **Config** node has a `model` field, set to `claude-haiku-5-5` by default because it is fast and low-cost. Replace it with any model available on your Anthropic account.

## Using Make instead of n8n?

These files are n8n workflows. They cannot be imported into Make, but every step maps to a Make module:

| n8n node | Make module |
|---|---|
| Schedule Trigger | Scheduling (set on the scenario) |
| Webhook | Webhooks → Custom webhook |
| RSS Read | RSS → Retrieve RSS feed items |
| HTTP Request (Claude) | HTTP → Make a request, or Anthropic Claude → Create a prompt |
| Code | Tools → Set variable / Text aggregator |
| Slack | Slack → Create a message |
| Send Email | Email → Send an email |

New to Make? Sign up here: [make.com/en/register?pc=galaxyscribe](https://www.make.com/en/register?pc=galaxyscribe) (affiliate link)

## Notes

- **Substack:** Substack has no public API for creating drafts, so workflow 02 emails the draft to you to paste in.
- **Source checking:** the AI prompts ask Claude not to invent facts or numbers, but you should still check every draft before you publish it.
- **Cost:** API usage is billed by Anthropic to your own account. Check their pricing page for current rates.

## License

MIT: use, modify and share freely.
