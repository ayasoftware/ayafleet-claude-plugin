---
name: rescue-route
description: Move a route's unfinished stops to another route in AyaFleet. Use when a vehicle breaks down, a driver is sick, stuck or running very late, or the person asks to move stops from one driver to another.
---

# Move stops to another route

Use the AyaFleet connector's tools. If they ask for a connection, tell the person to connect AyaFleet and
sign in, then stop.

## Steps

1. Call `list_routes` for the day and find the route in trouble. If more than one fits, ask which one.
2. Call `get_route` for it, to see which stops are unfinished and their delivery windows.
3. Call `suggest_recovery` for it. It says which of the day's other routes can take the stops, how much driving
   that adds, which stops would be late, and which stops no route can take.
4. Give the suggestion in a few sentences. Name the stops that would be late and those left without a route.
5. Once the person agrees, call `move_stops` for each route that takes stops, with their `orderIds` and the
   reason the person gave. Without `orderIds`, every unfinished stop moves to one route.
6. After they confirm, call `get_change`. When it says `done`, call `get_route` for the new route and report the
   stops now expected late.
7. If `list_delivery_problems` shows the driver's incident as open, offer to close it with `resolve_incident`. If the
   vehicle cannot drive, offer to put it in maintenance with `update_vehicle`.

## Rules that always hold

- These tools only prepare a change. Nothing moves until the person confirms it on the card or at its link.
- The suggestion uses straight-line estimates. You do not know traffic, what is on board, or whether the goods can be handed over. Ask the person to check
  that the other driver can collect them.
- If someone may be hurt, tell the person to deal with that first.
