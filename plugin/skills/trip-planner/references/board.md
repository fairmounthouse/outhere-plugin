# The trip board

Profile: [profile.md](profile.md). Re-sync: [sources.md](sources.md), Instagram step 10.

A place record, the same with or without the connector:

```json
{"name": "Tian Jin Onion Pancake", "maps_query": "天津蔥抓餅 永康街 台北", "lists": ["food"],
 "note": "@account (2026-05-31, reel 0:18): \"the best scallion pancake\"",
 "sources": [{"url": "https://www.instagram.com/p/XXXX/", "author": "@account", "date": "2026-05-31", "quote": "the best scallion pancake", "kind": "speech", "timestamp_s": 18}]}
```

`kind` is where the claim sits ([research.md](research.md)): `caption`, `speech`, `on_screen`, `image` (a still image), `visual`, `page` or `review`. `"image": 3` marks a carousel image, `"sponsored": true` a sponsored source. Every source needs a canonical `url` ([sources.md](sources.md)); a place with none is "not confirmed: no source". `date` is the date the source shows; none shown, no `date`, never today's. `picture_url` only when you already have it from reading the source (its schema says which); spend no calls looking.

## Without the connector

Files go in the working folder. Keep `breakdown.md` and `read_links.json` with the connector too.

* `breakdown.md`: the breakdown ([research.md](research.md)), the route used at the top, the not-placed list.
* `places.json`: `{"approved": false, "places": [...], "not_placed": [{"name": "...", "source": "<url>", "reason": "..."}]}`. `approved` turns `true` only on the traveller's yes. A place checked in their browser adds `"status": "open" | "closed" | "not confirmed"`, `"hours": "<as shown>"`, `"status_checked_at": "<ISO 8601>"`. Labels: "sourced and open" (a source link, `open` checked in the last 7 days); "closed"; else "not confirmed" with the reasons ("no source"; "status not checked", or "status not checked in 7 days").
* `read_links.json`, one entry per collection: `[{"platform": "instagram", "collection": "Tw", "listed_at": "2026-12-01", "listed": ["<canonical url>", ...], "read": [{"url": "<url>", "read_at": "2026-12-01", "pass": "full", "type": "reel", "speech": "not read"}], "not_read": [{"url": "<url>", "reason": "deleted or private"}]}]`. A post in `listed` but not in `read` or `not_read` is still to read.
* `<trip name>-mymaps.csv`: a row per place, columns `Name,Address or Query,List,Note,Sources`; lists joined with `; `, links with ` | `.

**Google searches** (flight, hotel, watch tools) run one at a time: Google throttles bursts. A repeat within 15 minutes returns the stored result; give its `checked_at`, not "just now".

## Workflow: Create a trip board
### When
Places or items approved to save and no `trip_id` in the chat, or asked for a board.
### Check first
C1. Fallback: "Outhere isn't connected in this chat, so I'll keep the board as files: places.json and a My Maps CSV."
### Inputs
* `trips` from `get_profile` match when `name` holds the destination, city or country and the dates overlap (either undated: name alone). One: "Add these to your board '<name>' (<dates>), or start a new one?"; several: "Which board: <names with dates>, or a new one?" On a board, use its `trip_id`; no `create_trip`.
* `name`: "<destination in their words>, <Month YYYY>" of the start (multi-city: the country); undated, the destination.
* `start_date`, `end_date` (no year: the next occurrence), `travellers`, `rooms`: only what they said here or approved from their profile.
* `budget_per_person_usd`: only from a per-person total they gave; another currency via `convert_currency` to USD first, saying the rate and its date (`sources[0].rate_date`); `UNAVAILABLE`: leave it out, say so.
### Steps
1. `get_profile` once per chat; match the trip.

2. `create_trip(name=<name>, start_date=<d>, end_date=<d>, travellers=<n>, rooms=<text>, budget_per_person_usd=<x>)` without unknowns.
3. Keep `trip_id` for every board call. `existing: true`: "You already have the board '<name>'; I'll keep adding to it." `overlapping_trips`: ask once if they meant that board; yes, use its `trip_id`.
4. The answer's `ask`: its questions go in your next message ([profile.md](profile.md), "Workflow: Answer a question").
### Limits
One board per trip.
### Verify
The answer has a `trip_id` and your `name`.
### Output
"Started the board '<name>'." Approving places covers creating their board.
### If it fails
A past date from the traveller: ask for the right one. Else "Error codes", then the fallback.
### Cost and time
Free; about 1 s.

## Workflow: Save places
### When
The traveller approved places from the breakdown ([research.md](research.md), "Put a summary on top") or items (stay, flight, activity, transport) to keep.
### Check first
C1. Fallback: `places.json` with `approved: true`.
### Inputs
* Places: `maps_query` from the map result you matched ([sources.md](sources.md), "Finding the map pin"); `lists` from `food`, `sights & activities`, `shopping`, `nightlife`, `stays`, plus a themed list only when asked, in their words (never `all places`); `note` (flags then claims, [research.md](research.md)); `sources` as above; `price` only per "Workflow: Budget". No `chosen`: picks go through `choose_item`.
* Items (`kind` `stay`, `flight`, `activity`, `transport`, `other`): `lists` `stays` for a stay, `sights & activities` for an activity, else `flights & transport`; one source: the price's page, `kind` `page`, no `date`. `maps_query`: a stay or activity's local-language name and district; else a unique label: flight `<ORIG>-<DEST> <YYYY-MM-DD> <flight numbers joined by +>` (round trip `<ORIG>-<DEST> <out date>/<back date> <flight numbers>`), leg `<from> to <to> <YYYY-MM-DD> <mode>`, pass or eSIM `<product name> <seller>`.
### Steps
1. First save to an existing board: `list_places(trip_id=<id>)`; a place there under another spelling (same name and district) takes the board's `maps_query`, so it merges.
2. `save_places(trip_id=<id>, places=[...])`, up to 50, one call at a time.
3. `INVALID`: fix the place it names and resend. One you cannot fix (no source link or date, no pin) goes on the not-placed list in `breakdown.md` with the reason, no board row. Third refusal: the whole batch goes there with the message; tell the traveller; file a `tool_error` report.
4. Offer the check for saved `place` and `stay` rows: "Check which of these <n> places are open on Google Maps? About US$<n × 0.00023>." Yes: "Workflow: Check places".
### Limits
50 a call; 20 sources a place; `name` 200 characters, `maps_query` 300, `note` 2,000, `lists` 10 of 60.

### Verify
`saved` ("<c> created, <m> merged") adds up to the batch and each place has a `place_id`; else resend the missing ones (`list_places`) once. "not confirmed: no source": add the link ("Workflow: Update a place").
### Output
"Saved <c> new places and added sources to <m> already on '<trip>'. Not placed: <k> (<name>: <reason>; ...). New places are 'not confirmed: status not checked' until checked."
### If it fails
`INVALID`: step 3. `UNAVAILABLE` twice: also write the batch to `places.json`; tell the traveller.
### Cost and time
Free; 1 to 2 s a call.

## Workflow: Check places
### When
Never call a place open without it. After a save, on a yes; before a day plan; "is <place> still open?"; offered for the whole plan when they leave within 7 days (labels go stale after 7).
### Check first
C1; C5, asking first over 50 places, else say count and cost and go. Fallback: with C2, step 3; else all stay "not confirmed: status not checked".
### Inputs
`place_ids`; else `places` (names as typed in Google Maps) and one `location` ("Taipei, Taiwan") per call. Skip a `status_checked_at` under 7 days old unless asked again.
### Steps
1. `check_places(place_ids=[...])` or `check_places(places=[...], location=<city>)`, one call at a time.
2. `reason` "pin may be <title> (<category>)": ask "Google Maps found <title> (<category>), <address>. Is that <place>?" Yes: `update_place(place_id=<id>, name=<title>)`; no: `update_place(place_id=<id>, maps_query=<local-language name and district from the map>)`; then check again (free after a yes). Still not: leave it "not confirmed", say so.
3. Browser, read only: open `https://www.google.com/maps/search/<maps_query, URL-encoded>`, match as in [sources.md](sources.md), "Finding the map pin" (none or several: "not confirmed"). "Permanently closed" or "Temporarily closed" in red under the name: `closed`; else `open`. Copy the hours. No connector: record it in `places.json`. Connector: tell the traveller only; the board stays "not confirmed" until `check_places` runs.
### Limits
50 a call; 1,500 per 30 days.
### Verify
* Each row has a `google_place_id` or "pin may be ...". Confirmed rows also have `rating`, `review_count`, `phone`, `website` (may be null); "not confirmed" rows none.
* `name` and `address` are the place you meant; a title only containing its name is not. A wrong confirmed pin: ask as in step 2 and file a `tool_error` report ("<place> pinned to <name>").
* `open` only when `google_status` is `operational`, or a zh-TW row (`source` "DataForSEO, Google Maps in zh-TW") showed it open. "closed" in it (`closed_temporarily`, `closed_permanently`): say "closed (Google Maps: <value>)"; the label stays "not confirmed". Else "not confirmed", quoting `google_status`.
### Output
Up to 30: a line each, "<name>: <open | not confirmed: <reason> | closed>, hours <hours or 'not shown'>, Google Maps read <checked_at>". More: those not open, then the `count` line from `list_places`.
### If it fails
A row `error` leaves only that place unchecked.
* `NO_RESULTS`: once more with a better `maps_query`; then "not confirmed: not found on Google Maps".
* `source` "fallback: it does not report open or closed": stays "not confirmed"; "<k> places couldn't be checked today; ask me again tomorrow."
* `BUDGET`, `ALLOWANCE`: "Error codes"; meanwhile step 3 if C2 passes.
* `FAILED_PAID` on 5 or more rows: stop, file a `tool_error` report ("FAILED_PAID on <n> of <m> places"), then step 3.
* `UNAVAILABLE` "took longer than 120 s": resend in batches of 20.
### Cost and time
About US$0.00075 a place with zh-TW lookups (US$0.80 for 1,062); 30 to 60 s for 50 (not timed).

## Workflow: List places
### When
After a save or check, when asked what is on the board, and before tiers, a budget or a day plan.
### Check first
C1. Fallback: `places.json`.
### Inputs
`trip_id`; `list` only when asked about one list.
### Steps
1. `list_places(trip_id=<id>, limit=50, offset=0)`, then `offset` + 50 while below `total`.
2. The `count` line first, word for word.
3. Skip the `removed` list: "<k> removed places not shown". Up to 50 places, a row each; more: the count per list (all pages), then "Which list should I show: <lists>?"
### Limits
50 a page.
### Verify
Rows shown, removed places and unshown lists add up to `total`. Never re-label a place.
### Output
The `count` line, then "<name> · <label>[: <reason>] · <lists> · <first source link> (<date>) · hours <hours> · checked <status_checked_at>".
### If it fails
"Error codes"; the fallback is `places.json`.
### Cost and time
Free; about 1 s a page.

## Workflow: Update a place
### When
A correction (name, pin, lists, note), a wrong pin from a check, a source to add, an agreed tier ([tiers.md](tiers.md)), or a removal.
### Check first
C1. Fallback: edit `places.json`.
### Inputs
`place_id` and current values from `list_places`; the new value.
### Steps
1. Your proposal (tier, merge, removal): "Change <field> of <name> from <old> to <new>?", wait for yes. Their own request, or a pin fix after a check: no second ask.
2. `update_place(place_id=<id>)` with only changed fields; for `lists`, `note`, `sources` send current values plus the change. A tier, up to 40 characters: `tier="A: 4 independent, newest 2026-05"`.
3. A new `maps_query`: `check_places(place_ids=[<id>])`; the old status was the old pin's.
4. Remove (no delete tool): say Outhere can't delete a place yet, so it goes on a list called 'removed', still in exports and counting toward the 2,000-place limit. `lists=["removed"]`; if chosen, `choose_item(place_id=<id>, chosen=false)`. Once per chat, file a `missing_capability` report: "no way to delete a saved place".
### Limits
One place a call; "Workflow: Save places" limits.
### Verify
The returned place shows the new value and its `label`.
### Output
"Updated <name>: <field> is now <value>." and the label.
### If it fails
`INVALID` "another place in this trip already has that maps_query": one pin. `save_places` with the other's `name`, `maps_query`, `lists` and this one's `sources`, `note` (merged in), then step 4 on this one.
### Cost and time
Free; step 3 US$0.00023.

## Workflow: Export the board
### When
Places wanted on a map or in a spreadsheet, or in Google Maps with no browser control ([maps-lists.md](maps-lists.md)).
### Check first
C1. Fallback: the CSV in "Without the connector", then step 2 or 3.
### Inputs
`trip_id`; `format` `mymaps` (default) or `sheets` (Sheets, Excel). Ask "For Google My Maps, or a spreadsheet?" only if unsaid.
### Steps
1. `export_trip(trip_id=<id>, format=<format>)`; give `url` and `expires_at`.
2. My Maps: "Open https://www.google.com/maps/d/, Create a new map, Import in the first layer, pick the file. Latitude and Longitude for position ('Address or Query' where empty), Name for title." Say the column choice is untested. Over 2,000 rows: filter the List column in Google Sheets and download each list as a CSV for its own layer.
3. Sheets: "Open https://sheets.new, then File, Import, Upload, and pick the file."
4. A code block, not a file: "Save the block as a file ending in .csv first."
### Limits
24 hours a link; 2,000 rows a My Maps layer.
### Verify
`url`, `expires_at` and the `count` line are there.
### Output
"Your board as a <My Maps | spreadsheet> file: <url> (link works until <expires_at>). <count line>." Closed and not confirmed places are in it too.
### If it fails
"Error codes", then the CSV fallback.
### Cost and time
Free; about 1 s, plus a minute for the import.

## Workflow: Budget
### When
Asked what the trip costs, a priced option to keep, or a pick ("we'll take the second hotel").
### Check first
C1. Fallback: sum this chat's prices by hand, each formula shown, labelled "worked out by hand, not checked by Outhere".
### Inputs
* Prices read on a site in this chat, an Outhere result included (its seller or platform as `site`, its link, its `checked_at`). Never a typical or remembered price.
* `travellers`: the trip's, else "How many people share these costs?"
* `currency`: saved or stated; neither, leave it out and say "in US dollars; tell me if you want another currency".
### Steps
1. Each `price` per its schema. 2 rooms at a per-room nightly rate: `quantity` nights × 2, "2 rooms" in `basis`. A flight's `price_basis` total: `per: group`. "from" prices say "from" in `basis`. `checked_at` has a time zone or `Z`.

2. New items: "Save <k> priced items to the board so I can total them?"; yes, `save_places` with `kind` and `price`. Saved ones: `set_item_price(place_id=<id>, price={...})`; `price=null` clears.
3. A pick: `choose_item(place_id=<id>, chosen=true)`; the option it replaces for that slot gets `chosen=false` in the same turn, said aloud. Never choose for them.
4. `trip_budget(trip_id=<id>, currency=<code>)`, `travellers` if the trip has none. `typical` (with `site`, `url`, `date`) only when they ask if the total is normal and you read a dated typical cost.
5. `recheck` items (over 48 hours): "These <k> prices are over 2 days old. Re-read them?"; yes, re-read each at its source, then `set_item_price`.
6. With `budget_per_person_usd`: "US$<per person> per person against your US$<budget> budget", plus "plus <currency> <x> not in the USD total" for items without USD (never convert those yourself).
### Limits
One `set_item_price` per item per read.
### Verify
Each chosen item has site, link and check time; per person matches `quantity` and `per`.
### Output
Items by kind as returned (title, price and basis, site, link, checked, per person, group), then `totals.line` word for word.
### If it fails
`INVALID` "price needs site, url and checked_at": save it unpriced. `UNAVAILABLE` on a currency: own currencies, "no exchange rate right now".
### Cost and time
Free; about 1 s a call.

## Error codes

Say the message in one line, then do "Then"; a workflow's "If it fails" wins where more specific.

| Code | Meaning | Then |
|---|---|---|
| `BUDGET` | Research limit: daily resets 00:00 UTC; 30-day names a date | Stop paid calls, go on free; offer the paid step after then |
| `ALLOWANCE` | The tool's 30-day units left are fewer than asked (used, left, date) | Ask for at most what is left, or go on free till then |
| `PAUSED`, `NOT_CONFIGURED` | Paid research off today | Go on free; say which paid step was skipped |
| `COST_HIGH` | Costlier than expected; not run or charged | No retry today; a `tool_error` report with `context` "COST_HIGH" |
| `FAILED_PAID` | Lookup failed; charged as it says | Retry once; again: "not read: lookup failed", `tool_error` report |
| `PAGE_LOADS` | 150 Google page loads used today; resets 00:00 UTC | No Google search till then; browser routes or no-search work |
| `WATCH_LIMIT`, `FLEX_LIMIT`, `REMINDER_LIMIT` | 10 watches, 2 flexible, 50 reminders | `list_watches` or `list_reminders`; ask which to stop |
| `PLACE_LIMIT` | 2,000 places on the board | Offer a second board |
| `ISSUE_LIMIT` | 20 traveller or 50 agent reports today | No reports till tomorrow; go on |
| `RATE_LIMITED` | 60 calls in a minute | Wait the seconds named; then one call at a time |
| `UNAVAILABLE` "Try again after HH:MM:SS UTC" | Google rate-limits us | No Google search till then (each prolongs it); say the time; the paid tool named, or no-search work; then search once |
| `UNAVAILABLE` "failed on our side", or "Apify is running its limit of 5 lookups at once" | A logged server error, or our queue | Retry once after 60 s; a second server error: `tool_error` report, the workflow's fallback |
| `UNAVAILABLE` "took longer than 120 s" | Answer dropped; paid parts may be charged | Retry once with fewer items |
| `UNAVAILABLE`, other | The source did not answer | Never invent values; retry once after 60 s, then the fallback |
| `INVALID` | An input broke the named rule | Fix it per the message, retry once; never resend unchanged |
| `NOT_FOUND` | No such trip, place, watch or shortlist | Re-read the id (`get_profile` or the `list_` tool); a shortlist over 24 hours old: new `hotel_shortlist` |
| `UNAUTHORIZED` | Sign-in expired | The C1 sign-in line, [capabilities.md](capabilities.md) |
| `NO_RESULTS` | Nothing found | Once more with other words (local name, wider area); then "not found" |

## Workflow: Report a problem
### When
The traveller says an Outhere result is wrong. Unasked, as agent, per the agent `kind`s (`bad_flow`: 3 or more calls or another tool for one step; not one retry that worked).

### Check first
C1. Fallback: "Outhere isn't connected here, so I can't send the report; you can tell them at plan.outhere.com."
### Inputs
Per `report_issue`; you pick `tool` from this chat (none for `missing_capability` without a close one); `evidence_url` and `expected` when the traveller has them.
### Steps
1. Traveller: "I'll report this to Outhere: <tool> showed <x>; you saw <y>. Do you have a link that shows the right one?" Then `report_issue`.
2. Agent: `report_issue(reporter="agent")`, carry on, end the reply with "I reported an Outhere tool problem: <kind>, <tool>."
3. Fix pins and closed places ("Workflow: Update a place", "Workflow: Check places") and prices (`set_item_price`, only one read on the site).
### Limits
One report per problem per chat; daily caps in `ISSUE_LIMIT`.
### Verify
`what` has no email address or phone number.
### Output
Traveller: "Sent. Outhere checks each report and turns it into a test." Agent: step 2's line.
### If it fails
`INVALID`: fix the field named, once. Anything else: carry on.
### Cost and time
Free; about 1 s.
