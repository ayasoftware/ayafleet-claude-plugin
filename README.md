# AyaFleet plugin for Claude

Manage deliveries with your own drivers and vehicles by chatting in Claude. [AyaFleet](https://ayafleet.com) is
a delivery and fleet platform with a dispatcher web app and a driver app.

The plugin bundles the AyaFleet connector (`https://api.ayafleet.com/mcp`) with four skills:

| Skill | Use it to | Account |
| --- | --- | --- |
| `/ayafleet:delivery-status` | See how today's routes are going and what needs attention | Yes |
| `/ayafleet:prepare-day` | Plan tomorrow's orders as routes, set drivers and vehicles, and publish | Yes |
| `/ayafleet:rescue-route` | Move a route's unfinished stops to another driver after a breakdown | Yes |
| `/ayafleet:check-delivery-list` | Check a list of deliveries, then get a file ready to import, or add the orders with an account | No |

Claude also uses the skills on its own when you ask about your deliveries.

## Setup

1. Install the plugin, then connect AyaFleet when Claude asks.
2. Sign in to AyaFleet on the page that opens, or create an account there, and approve the connection.

Reading works on every AyaFleet plan. Changes need a plan with Claude, and the free trial includes them.
Company settings, people, billing and driver codes stay in AyaFleet itself.

## You confirm every change

Claude prepares a change and shows what it will do. Nothing is saved until you confirm it, in Claude or on the
AyaFleet page it links to. Claude works with your own role and sees only your company.

## Data

The plugin holds no data and runs no code on your computer. Your requests, and any delivery list you ask Claude
to check, go to `api.ayafleet.com`. A checked list is not stored. The connector leaves out customers' phone
numbers, emails and notes when it reads your orders. What Claude reads is covered by your own agreement with
Anthropic. You can disconnect at any time, in Claude or on the Claude page in AyaFleet.

- How it works: https://ayafleet.com/claude
- Privacy policy: https://ayafleet.com/privacy
- Terms: https://ayafleet.com/terms
- Support: support@ayafleet.com
