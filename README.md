# eventfirst

Ask Claude about the events you plan with [eventfirst](https://www.eventfirst.com). The plugin connects Claude to eventfirst's MCP server, which reads your events, event plans, suppliers and quotes. It can't change anything.

## What you can ask

- "Which events do I have coming up, and what step is each one at?"
- "Compare the suppliers for our summer party and show me their photos."
- "Which quotes for the offsite are still open, and what do they add up to?"

## Tools

All tools only read.

| Tool | What it returns |
| --- | --- |
| List events | Your events, newest first |
| Get event | One event: details, planning step, contact persons, event plans and their requirements with budgets |
| List suppliers | An event's suppliers with status, whether they were asked for a quote, and suitability score |
| Get supplier details | Description, capacity, why a supplier suits the event, and links to its images |
| Get supplier images | A supplier's images as files, up to 10 per call, where your Claude plan and organization allow files from connectors |
| List quotes | Quotes with status, totals with and without VAT, expiry and line items |
| Get link to change an event | The link to the event in eventfirst, where you make changes yourself |

## Who can use it

You need an eventfirst account that is a member of a company workspace, with a role that may connect AI apps. Ask your workspace admin if the sign-in says you can't connect.

## Connect

1. Add the plugin in Claude.
2. Connect the eventfirst connector on the plugin's page. Claude opens eventfirst's sign-in.
3. Sign in and allow access. If you are a member of several company workspaces, pick the one Claude should read.

A connection reads one workspace. To read another one, connect again and pick it.

## Disconnect

In eventfirst, open Account settings and find "MCP server". Every connected app is listed there with a Disconnect button. Disconnecting stops the app's access at once.

## What the plugin runs, sends and fetches

- The plugin contains no code, skills or hooks. It holds one reference to the remote MCP server at `https://app.eventfirst.com/api/mcp`.
- Claude sends each tool call, with the ids it names, to that server. The server answers with data from the workspace you connected.
- Supplier images are served from the same host, under `https://app.eventfirst.com/api/mcp/supplier-images`. Each link works for 1 hour. When Claude gets images as files, Anthropic's servers fetch them from there.
- Sign-in uses OAuth with PKCE. The plugin stores no credentials and asks for none.
- Nothing is sent to any other service.

## Privacy and support

- Privacy policy: https://www.eventfirst.com/en-us/privacy-policy
- Support: support@eventfirst.com

eventfirst is a product of Taskwise GmbH, Berlin.
