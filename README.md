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

## What the connector's tools can do

**Read only:** routes and their stops, orders and their history, problems, arrival accuracy, and your depots,
vehicles and drivers. Without an account: help articles, plans and prices, the trial link, and the check of a
delivery list.

**Change your company's data in AyaFleet, only after you confirm:**

| Kind | What the tools do |
| --- | --- |
| Add | Add one order or up to 50 (`add_order`, `add_orders`), a driver (`add_driver`) or a vehicle (`add_vehicle`). Plan a day's orders as draft routes (`plan_day`), create one draft route (`create_route`), or up to 20 routes at once, each with its driver, vehicle and orders (`create_routes`) |
| Change | Edit an order's customer details, address, delivery window, priority, notes or items (`edit_order`); while it is on a route, only the customer's phone and email and the notes. Add or remove a route's stops (`change_route_stops`), improve their order (`optimize_route`), move unfinished stops to another route (`move_stops`), and set a route's driver or vehicle (`assign_route`). Edit a driver or vehicle (`update_driver`, `update_vehicle`). Close a driver's incident (`resolve_incident`), and mark a customer's answer as handled (`handle_customer_answer`) |
| Publish | Publish a route to its driver (`publish_route`), who can then see its stops in the driver app. `create_routes` can also publish every route it creates, under the same one confirmation |
| Delete or cancel | Delete a route that is not published (`delete_route`); its orders become unplanned again. Cancel an order (`cancel_order`); this cannot be undone |
| Change access | Make a driver active or inactive (`update_driver`); an inactive driver is signed out of the driver app. Adding a driver creates a code for the driver app, and `share_route` creates a new link to a published route and stops the earlier one. You see the code or link in AyaFleet, not in Claude, and send it yourself |

**Never:** the tools do not pay, charge or change your plan, and they send no emails or messages. If your company
has turned on tracking emails, AyaFleet itself emails customers their tracking link when a driver starts a
published route.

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
