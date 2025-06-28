# n8n Automation

A collection of n8n workflows I built in 2025 to automate daily tasks. The main workflow monitors an RSS feed, summarizes new articles with an LLM and posts updates to Slack.

## Workflows

- `workflows/rss-to-slack.json` - RSS feed -> OpenAI summary -> Slack message

## How to import

1. Open your n8n instance.
2. Go to Workflows -> Import from File.
3. Select the JSON file.
4. Add your credentials for RSS, OpenAI and Slack.

## Future expansion

See `future-expansion.md`.
