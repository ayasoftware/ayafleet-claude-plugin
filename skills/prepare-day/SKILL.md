---
name: prepare-day
description: Get a day's deliveries ready in AyaFleet, usually tomorrow's. Use when the person asks to plan or prepare tomorrow's deliveries, check whether a day is ready, give routes a driver or vehicle, or publish routes to drivers.
---

# Get a day ready

Use the AyaFleet connector's tools. If they ask for a connection, tell the person to connect AyaFleet and
sign in, then stop.

## Steps

1. Work out the date. "Tomorrow" is the day after the `date` that `list_routes` gives for today.
2. Call `list_routes` and `list_delivery_problems` for that date, and `list_fleet`.
3. If orders due that day are on no route, call `plan_day` with the depot. It spreads them over the depot's free
   vehicles. With more than one depot, ask which orders leave from which, and give their ids.
   - Orders without a delivery window are planned only when you give their ids. `find_orders` with the status
     unplanned lists them; ask before adding them to the day.
   - To plan existing drafts again too, set `includeDrafts`. Ask first: it changes routes someone made.
   - Say which orders the plan left out, and why.
4. After the person confirms the plan, call `list_routes` again. Suggest a driver for each route that has none,
   and a vehicle where one is missing. Use only active drivers, and active vehicles at the route's depot that
   are not in maintenance. Do not give one driver or vehicle two routes that day unless the person asks.
5. Once the person agrees, call `assign_route` for each route. After they confirm it, call `publish_route` for
   each route they want to send to its driver. They confirm it in AyaFleet, which then shows a message with the
   route's link to share with the driver. You never see that link, so do not offer to show or send it.
   - If the driver has no link or lost it, `share_route` prepares a new one. The earlier link stops working.
6. Finish with what is ready and what still waits.

When the person already says which orders go with which driver and vehicle, use `create_routes` instead
of steps 3 to 5: one change for up to 20 routes, over one or several days, all saved or none. Set `publish`
only when they asked for the routes to go to their drivers; they then confirm in AyaFleet, which shows each
route's link to share. Give one driver or vehicle one route a day.

For a smaller change, use `create_route` for one route, `change_route_stops` to add or remove orders,
`optimize_route` for a better stop order, and `delete_route` for a draft nobody needs.

## Rules that always hold

- These tools only prepare a change. Nothing is saved until the person confirms it on
  the card or at its link. Never say that it is done before `get_change` says `done`.
- Publish a route only when the person asked for it. It goes to its driver.
- Distances, driving times and arrivals are estimates; say so.
- If AyaFleet says that the plan does not include changes, pass that on with its link, and offer to go on
  with reading.
