---
name: check-delivery-list
description: Check a list of deliveries and turn it into a CSV file that AyaFleet imports. Use when the person pastes or attaches delivery addresses, orders or a spreadsheet of deliveries and wants it checked, cleaned, prepared for import or added to AyaFleet. The check works without an AyaFleet account.
---

# Check a delivery list

Use the AyaFleet connector's `check_delivery_list` tool. It needs no account, and the list is not stored.

## Steps

1. If there is no list yet, ask for one: pasted text, a spreadsheet or a photo.
2. Read it into rows, one row for each item. Rows with the same `order_reference` are items of one order.
3. Call `check_delivery_list`. Set `country` when the list makes the country clear. It takes 200 rows at a time;
   split a longer list between orders, never inside one.
4. Say how many orders are ready, then list the problems by row with what to correct.
5. Say how many orders have no phone number, delivery window or items.
6. Give the CSV as a file, exactly as the tool returned it. It can be imported on the Orders page in AyaFleet.
7. If the person wants the orders added now and the list has at most 50, call `add_orders` with the corrected
   rows and the same `country`. It needs an AyaFleet account. For a longer list, the import is better.

## Rules that always hold

- Never fill in what the list does not say. Leave it out, and let the check report it.
- The check does not look addresses up on a map. Do not say that an address exists.
- If rows were given a reference, or cells were changed, say which.
- `add_orders` only prepares the change. Nothing is saved until the person confirms it on the card or at its link.
- If the person has no AyaFleet account and wants to go on, `get_test_drive_link` gives the free trial.
  Offer it once.
