# Route, options and the group summary

Contents:
- Workflow: Check a day plan
- Workflow: Route and city split
- Workflow: Group summary

Many travellers enjoy building their own days, and over-scheduled AI itineraries are a common complaint (research, 1 Dec 2026). By default, check the traveller's plan; write a full day-by-day itinerary only when they ask for one, and still mark each stop with its source. Facts that change (entry rules, passes, festival dates, opening days) come from an official page opened today, with the date; otherwise "not confirmed".

Keep an index: `index.md` in the working folder ([capabilities.md](capabilities.md), "Before a workflow") lists every file you wrote (breakdown, places, hotel shortlist, options) with one line each and, with the connector, the board's name and `trip_id`. Update it when you add a file.

## Workflow: Check a day plan

### When
The traveller shares a day-by-day plan and asks you to check it, or asks you to write one (then step 1 first).

### Check first
C1 for the board, `check_places` and `compare_ticket_sellers`; C2 for travel times and booking pages. Fallback: without C1, hours from each place's Google Maps page in the browser; without C2, travel times "not confirmed: needs your browser".

### Inputs
*   The plan: pasted in the chat or in a file the traveller names; ask "Paste your plan, or tell me which file it's in."
*   Dates: "Day N" is the trip's `start_date` plus N - 1; no start date: ask "Which date is Day 1?"
*   Each stop matched to a board place by name (`list_places`); unmatched: ask once "I couldn't match <stop>; which place is it?" Still not on the board after the answer: "not on the board: no source".
*   Times: as the plan gives them; a plan with no times is checked for closed days only, and travel times use "leave now".

### Steps
1.  **Writing a plan** (only when asked): which days are in which city comes from the chat or "Workflow: Route and city split"; else ask "Which days are in which city?" Read the hours first (step 2). Then take the places of each city from `list_places` that are not closed or removed (chosen items first, then by most independent sources, at most days × 6), group them by district (the word before the city at the end of `maps_query`; a query with only a city: the district in the listing's address on Google Maps), put 4 to 6 stops a day in one district or two within 20 minutes by transit ("Workflow: Between two places"), start at 09:00 and allow 1.5 hours a stop plus travel (our defaults), order them so each stop is open at its time, and mark each stop with its source. Then check it with steps 2 to 8.
2.  **Opening:** each stop's `hours` from `list_places` if `status_checked_at` is within 7 days; otherwise `check_places(place_ids=[...])`, or for a stop not on the board `check_places(places=[<name>], location=<city>)` (paid, ask-first rule over 50). Flag a stop planned outside its hours or on its closed day.
3.  **Travel:** each pair of consecutive stops with [transport.md](transport.md), "Workflow: Between two places", leaving at the time the plan gives for leaving the first stop.
4.  **Load:** flag a day with more than 6 stops, or more than 10 hours from the first stop to the last (our rule of thumb, not measured).
5.  **Booking ahead:** open the stop's Google Maps listing; a "Reserve", "Book" or "Tickets" button, or a source saying to book, means check its booking page ([reminders.md](reminders.md)) and quote the rule; otherwise "booking not checked".
6.  **Tickets:** for a stop that sells admission (museum, aquarium, observatory, theme park, show), `compare_ticket_sellers(attraction=<stop>, city=<city>, date=<that day>, travellers=<n>)`. Show its `cheapest` line with the seller's link, the official price beside it (read the attraction's own ticket page and pass `official_price` and `official_url`, or say "official price not read"), and each seller note that says "not listed" or "not checked". Never quote the official price alone.
7.  **Area:** flag a day that goes from one district to another and back (A, B, A), using each stop's district as in step 1.
8.  Suggest changes as options ("swap Day 2 morning and afternoon: <reason>"); never rewrite the plan unasked.

### Limits
Every stop once; travel times for consecutive pairs only.

### Verify
Each flag cites its source: the hours read time, the Maps read time, the booking page. Each ticket price names its seller, link and check time.

### Output
Per day: each stop with "open <hours> ✓ | closed on <day> ✗ | hours not confirmed" and, for a ticketed stop, "tickets from <price> per person on <seller> (<link>, read <time>); official <price>", each leg "<a> to <b>: <min> min (Google Maps, read <date>)", and the flags; then the suggested swaps.

### If it fails
`check_places` codes: [board.md](board.md), "Workflow: Check places". No browser: travel times and booking "not confirmed". A plan you cannot read: ask for it as a list, one stop a line.

### Cost and time
`check_places` US$0.00023 a stop; `compare_ticket_sellers` up to about US$0.16 a ticketed stop (free when repeated within the hour), 20 to 60 s; about 30 s a leg in the browser, so a 5-stop day takes about 3 minutes (estimate).

## Workflow: Route and city split

### When
An open choice about the route: how many nights in each city, which base, a day trip or not.

### Check first
C1 for hotel prices and the board; C2 for rail fares and times. Fallback: browser prices, else "not priced".

### Inputs
Cities, total nights and dates, arrival and departure airports, party and rooms, and currency, from the chat or the trip.

### Steps
1.  Options: a day trip or not, 2 options (stay over: one night moves from the base city to the day-trip town; its costs change by those hotel nights and by base-to-town plus town-to-next fares instead of a return fare); which base, one option per base the traveller named (2 or 3); a split of nights, 3 options: A, equal (remainders to the first cities); B, A with one night moved from the last city to the first; C, A with one night moved from the first city to the last. The arrival airport fixes the first city and the departure airport the last.
2.  Cost per option, per person: hotel nights at each city's median headline nightly price (as in [compare.md](compare.md) step 3, one `search_hotels` per city for the dates of the option with the most nights there) divided by the guests per room, times the nights; plus intercity fares from [transport.md](transport.md), "Workflow: Rail", plus the airport legs. Chosen board items replace the medians. For base options add each base's travel time to the trip's 3 most-sourced places ("Workflow: Between two places").
3.  Places per city: board places whose `maps_query` has the city's local or English name (`list_places`); a city with none: "no places researched for <city>" and offer [research.md](research.md).
4.  What each option gives up: in a city that loses a night, the places beyond 6 stops a day, fewest independent sources first, or "a shorter stay in <city>". Places outside every option's route stay on the board, unscheduled.
5.  Festival or event dates, only when the traveller names an event: the event's or the tourism board's official page, read today; otherwise "not confirmed".

### Limits
2 or 3 options; one hotel search per city.

### Verify
Each cost has its source and read date; the nights add up to the trip.

### Output
Per option: "<cities and nights>: about <currency> <x> per person (hotels <h> from <source, date>, trains <t> from <source, date>); adds <places>; gives up <places or time>." No pick; for "just pick", ask which matters most.

### If it fails
Hotel and rail codes as in [hotels.md](hotels.md) and [transport.md](transport.md); a cost you could not read is "not priced".

### Cost and time
Free; about 5 to 10 minutes (estimate).

## Workflow: Group summary

### When
The traveller plans with others and wants text to paste, or the group link is not available ([group.md](group.md)).

### Check first
None; C1 only for `convert_currency`. Without it, give each price in its own currency and say "not converted".

### Inputs
*   The plan as it stands (cities, dates) and the open choices: the options the traveller is weighing in this chat, or unchosen board items for the same slot.
*   A share link only if one was made in this chat; never make one for this.
*   Reply-by date: ask "By when should they reply?" (default 3 days from today).

### Steps
1.  Write plain text, no tables, at most 15 lines.
2.  Each price per person for the whole stay or trip (a hotel: nightly × nights ÷ guests per room) in the traveller's currency (`convert_currency` for others), with its site and read date.
3.  Links: each priced option's booking page, and the share link if there is one.

### Limits
15 lines.

### Verify
Every price in the text is on the board or in this chat with its site and date.

### Output
```
<Trip>, <dates>
Plan so far: <cities and nights>
To decide:
1. <option>: <price> per person (<site>, <date>) <link>. <what it gives up>
2. <option>: ...
Board: <share link>
Reply with your pick by <date>.
```
Leave out the "Board:" line when there is no share link.

### If it fails
A choice with no price: write "not priced yet" on it.

### Cost and time
Free; about 1 minute.
