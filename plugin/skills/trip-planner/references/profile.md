# The traveller's profile

Contents:
- Workflow: Load the profile
- Workflow: Answer a question
- Workflow: Save a preference
- Workflow: Forget a preference

The profile is shared with the Outhere website: a change on either side shows on the other at the next read. The chat wins: what the traveller says now overrides a saved value for this trip; the saved one changes only when they ask.

**Currency and market.** Price tools use the saved currency when you pass none; Google Flights and Google Hotels price in it directly, other prices are converted with the rate, its date and source in `fx_shown` or `fx_to_usd`. Show the traveller's currency and keep the USD figure beside it. Google prices differ by the country they are offered in: they are read for the saved `home_country`, else the country of the saved currency when it has only one, else the server's default; `market` on each answer says which. Watches and alerts stay in USD and are priced in the server's default market.

## Workflow: Load the profile

### When
Once at the start of every trip chat (it is also check C1), and whenever the traveller asks what is saved. When a chat starts with another tool, its answer carries `traveller`: the saved preferences, `ask` and `onboarding_offer`. Use them for steps 2, 4 and 7 at once; call `get_profile` for the trips, watches and recent searches.

### Check first
None: this call is C1. If it fails, use the C1 lines in [capabilities.md](capabilities.md), "When a check fails", and plan with what the traveller says.

### Inputs
`agent_surface` and `capabilities` as in [capabilities.md](capabilities.md), "Before a workflow".

### Steps
1.  `get_profile(agent_surface=<surface>, capabilities=[...], agent_model=<model>, app_plan=<plan>)`, leaving out what you do not know ([capabilities.md](capabilities.md), "Before a workflow").
2.  Preferences: if any are saved, name them all in one question: "Use your saved preferences: <key value, ...>? Say which to skip." Apply only the ones they approve. None saved: say nothing about preferences, except as in step 3.
3.  Loyalty programs, booking-site levels, airlines and hotel chains: don't ask up front. A search's `ask` raises each one when a row in that answer would change ("Workflow: Answer a question"). When the traveller states one anyway, offer to save it under its key ("Workflow: Save a preference").
4.  Stale ones (`stale: true`, set over 6 months ago): ask in the same message "Your <key> (<value>) was saved in <month year>. Still right?" A no: do not apply it, and offer "Update it, or delete it?" ("Workflow: Save a preference" or "Workflow: Forget a preference").
5.  Trips: if the destination is known and trips match it (as in [board.md](board.md), "Workflow: Create a trip board", Inputs), say "You have a board '<name>' (<dates>, <places> places). Use it?", or with several "Which board: <names with dates>, or a new one?"
6.  Recent searches: in the same message, offer at most one watch, for the newest search with a future date: "You looked at <route or hotel> for <date>; want me to watch the price?" Create it only on yes ([reminders.md](reminders.md), "Workflow: Price watch").
7.  `ask` and `onboarding_offer` in the answer: in the same message ("Workflow: Answer a question").

### Limits
One call at the start of a chat (it is C1 for every later workflow), plus one when the traveller asks what is saved, one to confirm a deletion, and one to re-read an id after `NOT_FOUND`.

### Verify
Every value you apply was approved in this chat.

### Output
The one-message question in steps 2 to 7; after the answer, one line: "Using: <approved values>."

### If it fails
`UNAUTHORIZED` or no such tool: C1 failure lines. `UNAVAILABLE`: retry once after 60 s; then plan without the profile and say "I couldn't read your Outhere profile, so I'll ask instead."

### Cost and time
Free; about 1 s.

## Showing what saved answers changed

The server applies saved answers itself: it leaves out avoided airlines and hotel chains, applies the saved stops limit, and marks rows. Show the traveller what changed, so they can see their answers were used.

*   **`applied`.** One line per answer that changed this result, such as "Left out 3 itineraries on CX (you said avoid CX)". Show each line once, under the results, as it is.
*   **`member` on a row.** The traveller's program and tier apply there (`Cathay Gold (oneworld Sapphire)`, `Marriott Bonvoy Gold Elite`). Say it on that row. The benefits are in `applied`, quoted from the program's own page: quote them with the link and read date it gives. On a `compare_hotel_sellers` row, `member` is the site level's discount as a condition: show it on that row with "sign in to see your price". Never work out a member price, and never state one you didn't read.
*   **`preferred` on a row.** Mark the row "your preferred airline" or "your preferred chain".
*   **`your_bags` on a fare** (`confirm_flight`). Show it beside that fare's bags.
*   **Notes.** Use each one where it fits: a filter on the search, a row you drop, a warning you add. Say it on the row or in the count line: "Dropped 2 hostels (your note: no hostels)." A note you can't act on with the tools: say so once ("I can't filter by seat, so check aisle seats when you book").

## Workflow: Answer a question

### When
A tool's answer has `ask` (`get_profile`, `create_trip`, `search_flights`, `search_hotels`, `hotel_shortlist`, `compare_hotel_sellers`), `onboarding_offer` or `no_board`. The server lists only questions with no answer and no "no" saved, at most 2. A loyalty or site-level question comes only when a row in that answer would change.

### Check first
None: the answer that carries the question is the check.

### Inputs
Each `ask` has `question`, the words to show the traveller; `why`, what the answer changes; `kept`, what is stored and what never is; and `save`, the `set_answers` call that stores the answer: replace the example value with theirs and `said` with their own words, quoted from the chat (1 to 200 characters). Trip values:

| Slot | Value |
|---|---|
| `sources` | 1 to 10 links or short texts: `["https://maps.app.goo.gl/..."]` |
| `budget_per_person` | `{"amount": 1500, "currency": "USD"}` |
| `room_setup` | a short text: `"2 rooms, twin beds"` |
| `must_haves` | 1 to 10 short texts: `["free cancellation", "breakfast"]` |
| `checked_bags` | 0 to 3 per person |
| `max_stops` | 0 to 2 |

Profile values are in "Workflow: Save a preference".

### Steps
1.  Show the results as usual, then each ask in one short message: its `question` as it is, then its `why` and `kept`, once in this chat. Never hold results back for an answer.
2.  They answer: call its `save` with their value and words. They already said it earlier in this chat: save it with those words instead of asking.
3.  They decline ("no", "just search"): save `{"declined": true, "said": "<their words>"}` for that slot; it is not asked again on that profile or trip.
4.  `onboarding_offer`: do what it says in the same message, and save only after an explicit yes.
5.  `no_board`: offer once to start a board for those dates (board.md, "Workflow: Create a trip board").

### Limits
One `set_answers` call per scope can carry every answer.

### Verify
`saved` holds each value and `said` you sent.

### Output
"Saved <slot>." or, for a no, "Okay, I won't ask again."

### If it fails
`INVALID` names the slot and the rule, and nothing was saved: fix that answer and send them all again.

### Cost and time
Free; about 1 s.

## Workflow: Save a preference

### When
The traveller asks to save something ("remember I fly from HKG"), or states a lasting preference ("we're always 3 adults"): offer to save it once per value. Never save a guess, a default, or something read from their searches or bookings.

### Check first
C1. Fallback: "Outhere isn't connected here, so I can't save it for next time; I'll use it in this chat."

### Inputs
`key` and `value` in the tool's format:

| Key | Value |
|---|---|
| `currency` | ISO 4217 code with a published rate: `"HKD"` |
| `home_airports` | 1 to 5 IATA codes: `["HKG"]` (look up names with `find_airports`) |
| `passport_country` | ISO 3166 two-letter code: `"HK"` |
| `home_country` | ISO 3166 two-letter code of the country they book from (not their passport): `"HK"`. Offer to save it when they say where they book from |
| `travellers` | 1 to 30 |
| `rooms` | 1 to 10 |
| `budget_per_person_night` | `{"amount": 600, "currency": "HKD"}` |
| `pace` | `relaxed`, `moderate` or `packed` |
| `dietary`, `interests` | lists of short texts: `["vegetarian"]`; the value replaces the saved list, so send the saved items plus the new one |
| `mobility` | a short text |
| `hotel_loyalty` | 1 to 10 `[{"program": "Marriott Bonvoy", "tier": "Gold Elite"}]`, tier optional. Program and tier only: the server refuses any number, and Outhere never needs one |
| `airline_loyalty` | 1 to 10 `[{"program": "Cathay", "tier": "Gold"}]`, as `hotel_loyalty` |
| `ota_levels` | 1 to 3 `[{"site": "booking", "level": "Level 2"}]`; site `booking`, `agoda` or `trip`; an unknown level is refused with the site's levels |
| `preferred_airlines`, `avoid_airlines` | 1 to 10 IATA airline codes: `["CX"]` |
| `preferred_hotel_chains`, `avoid_hotel_chains` | 1 to 10 short texts, a program, brand or name word: `["Hyatt"]` |
| `checked_bags` | 0 to 3 per person, for every trip |
| `max_stops` | 0 to 2, for every trip |
| `memberships` | the website's older list: `[{"program": "Asia Miles", "tier": "Gold"}]`. A program it names counts as `hotel_loyalty` or `airline_loyalty` until that key is answered; save new ones there |
| `notes` | unstructured: the traveller's own words, 1 to 30 texts of up to 200 characters: `["aisle seat", "no hostels"]`. Save their wording, not your summary of it |

### Steps
1.  Show exactly what will be saved, with the old value when it replaces one: "Save <key> = <value> to your Outhere profile (replacing <old>)? It also shows on the website." Wait for yes.
2.  `set_answers("profile", {<key>: {"value": <value>, "said": "<their words>"}})`, several keys in one call. `said` is required: the traveller's own words. `set_preference(key, value, said)` saves one key the same way.

### Limits
Up to 15 keys per call.

### Verify
The answer's `saved` holds the key and value you showed; if not, show what was saved and ask "Should I correct it to <value>?"

### Output
"Saved <key>. It shows on the website too."

### If it fails
`INVALID` names the rule (a currency with no published rate, an unknown airport code, a 3-letter country code, a number out of range, a pace not in the list): fix the value as the message says, show it again and ask. `UNAVAILABLE` "Exchange rates can't be read right now": try once more after 60 s; then say "I couldn't save the currency right now; I'll use it in this chat."

### Cost and time
Free; about 1 s.

## Workflow: Forget a preference

### When
The traveller asks to remove something from their profile, or to clear their recent searches.

### Check first
C1. Fallback: "Outhere isn't connected here; you can delete it on plan.outhere.com."

### Inputs
`what`: a preference key, or `searches` for the recent searches. "Forget everything": every saved key plus `searches`.

### Steps
1.  Ask: "Delete <key> (<value>) from your Outhere profile?" For searches: "Clear your <n> recent searches?" (the count from `get_profile`). For everything: list them all in one question. Wait for yes.
2.  `forget_preference(what=<key>)`, one call per key.
3.  Stop using that value in this chat.
4.  Trips, watches and reminders are not preferences: stop watches and reminders with [reminders.md](reminders.md), "Workflow: Manage watches and reminders"; Outhere has no tool to delete one trip; the website's Delete account removes the account and everything in it.

### Limits
One key per call.

### Verify
`get_profile` afterwards no longer lists the key (for `searches`: no recent searches).

### Output
"Deleted <key> from your profile."

### If it fails
`INVALID` "what must be one of ...": use a key from the table in "Workflow: Save a preference" or `searches`. The key still listed after the call: call once more; still there, tell the traveller and file `report_issue(reporter="agent", kind="tool_error", tool="forget_preference", what="key still listed after delete")`.

### Cost and time
Free; about 1 s.
