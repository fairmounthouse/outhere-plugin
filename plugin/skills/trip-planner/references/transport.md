# Getting there and around: rail, buses, eSIM, between places

Contents:
- Workflow: Between two places
- Rail pages
- Workflow: Rail
- eSIM sellers
- Workflow: eSIM

Times, fares and plans come from the operator's or seller's own page, or Google Maps, opened today, with the link and the read date. Never a time or fare from memory. If the page did not open, say "not confirmed" and give the link. The 1 Dec 2026 columns below show what to look for; re-read the pages. Outhere has no routing or rail tool: these workflows use the traveller's browser and plain page reads.

## Workflow: Between two places

### When
The traveller asks how to get from one place to another, how long it takes, or a day plan needs travel times ([plan.md](plan.md)); also hotel to station walks ([hotels.md](hotels.md)).

### Check first
C2. Fallback: "I can't open Google Maps in your browser from here, so travel times are not confirmed." A plain fetch of the directions URL returns no route.

### Inputs
*   From and to: the board's `maps_query` for each place (local name plus district), or the names the traveller gave plus the city.
*   Mode: `transit` by default; `walking` for hotel to station or when the traveller asks; `driving` when they drive.
*   Departure: the time the plan says you leave the first place; with only the next stop's start time, use "Arrive by" with that time; none: "leave now", and say so.
*   A place not on the board: its local-language name and district from its Google Maps listing (search it first).
*   Travellers, for the group fare.

### Steps
1.  Open `https://www.google.com/maps/dir/?api=1&origin=<from, URL-encoded>&destination=<to, URL-encoded>&travelmode=<mode>`.
2.  For a trip day: click "Leave now", choose "Depart at", set the date and time (the URL takes no departure time).
3.  Read the first option fully: duration, mode and lines (for example "THSR 643, then MRT Blue Line"), departure and arrival, and the fare when Google shows one. Read options 2 and 3 as one line each (duration, mode).
4.  Check the names in the two fields at the top of the directions panel are the places meant (name and district).

### Limits
One leg per lookup; up to 10 legs per request, then ask before more (a day-plan check runs all its legs without asking).

### Verify
Step 4; a fare is quoted only if Google shows it.

### Output
"<from> to <to>: <duration>, <mode and lines>, <fare per person | fare not shown> (<fare × travellers> for <n>). Google Maps, read <date>, departing <time | now>. <link>", then "Also: <option 2>; <option 3>." Only when the traveller is building a budget or asks to keep the leg (never during a day-plan check), offer "Save this leg to the board?" and on yes save it as a `transport` item ([board.md](board.md), "Workflow: Budget"); for a train, run "Workflow: Rail" then for the fare; Google's fare line only when it is the only source, then `site` is "Google Maps directions" and `basis` says "fare as shown by Google Maps".

### If it fails
No route shown, or a pin in the wrong place: retry once with the local-language name and district; still wrong, "not confirmed: Google Maps could not route <from> to <to>". A time or fare you could not read is "not shown", never filled in.

### Cost and time
Free; about 30 s a leg in the browser. Seen 1 Dec 2026: Taipei 101 to Shilin Night Market 35 min, MRT, NT$30; Taipei Main Station to Taichung HSR 47 min, THSR, NT$700.

## Rail pages

| Need | Page | Readable | 1 Dec 2026 |
|---|---|---|---|
| Taiwan High Speed Rail | [THSR timetable](https://en.thsrc.com.tw/ArticleContent/a3b630bb-1066-4352-a1ef-58c7b4e8ef7c) | Yes, in the browser: pick stations and date, read trains and fares (the page loads them as JSON from `POST /TimeTable/Search`) | Taipei to Taichung: reserved NT$700, non-reserved NT$675, business NT$1,250; 47 to 64 min. Booking opens 29 days ahead (to the Sunday when that day is a Friday or Saturday) |
| Taiwan Railway (TRA) | [TRA query by time](https://www.railway.gov.tw/tra-tip-web/tip/tip001/tip112/gobytime?lang=EN_US) | Yes, in the browser: the form returns HTML | Taipei to Taichung Tze-Chiang NT$500, about 2 h; local NT$322. Dates about 2 months ahead only |
| Japan Shinkansen | [JR Central smartEX fares](https://smart-ex.jp/en/product/plan/service/pdf/service_fares_reserved.pdf) | Yes (PDF) | Tokyo to Kyoto Nozomi reserved ¥13,970 (smartEX price) |
| Japan Rail Pass | [japanrailpass.net prices](https://japanrailpass.net/en/purchase/price/) | Yes | 7-day ordinary ¥50,000 online |
| JR East, Eki-net | jreast.co.jp | Blocks servers: browser only | Not read |
| Trains, buses, ferries in SE Asia | [12Go](https://12go.asia/en) | Blocks servers: browser only | Not tested |

## Workflow: Rail

### When
The traveller asks about trains between cities: times, fares, when booking opens, or whether a pass is worth it.

### Check first
None for the PDF and plain pages; C2 for the THSR, TRA, JR East and 12Go pages. Fallback without a browser: "not confirmed: <operator>'s timetable needs your browser", with the link, and the PDF and plain pages that do open.

### Inputs
From and to: a city name means that city's station on the line (THSR Taichung, TRA Taichung); say which. The travel date; a rough departure time (ask "Roughly what time would you leave?"; default 09:00); travellers (adults; children and seniors: read their fares on the page); class: reserved standard (THSR), Tze-Chiang (TRA long distance), ordinary reserved (Shinkansen), unless they ask for another.

### Steps
1.  Find the operators: the table above (where THSR and TRA both run, give both); another country: web search "<operator or country> rail fares" and use only the operator's own domain; none: "not confirmed".
2.  Open the page, set stations and date, and read the 3 departures nearest the time (departure, arrival, duration) and the fare for the class. Shinkansen: fares from the smartEX PDF, times from "Workflow: Between two places" with `travelmode=transit`.
3.  Booking window: open the operator's booking page (the "Book" or "Online booking" link on its timetable page), read the rule stated there today and quote it. A date past the published timetable: give the fare, the first day booking opens (worked out from the quoted rule, with the arithmetic), say the timetable is not out yet, and offer a reminder ([reminders.md](reminders.md), "Workflow: Reminder").
4.  Passes: only when asked, or when the trip has 3 or more rail legs in the chat or as board `transport` items (then ask once "Price all <k> legs to check a pass?"). Read on the pass page which trains it covers (a JR Pass excludes some Nozomi trains) and price only the legs it covers. Read the pass price on the operator's or pass seller's own page; add up the point-to-point fares for the legs the traveller actually has; show both sums.

### Limits
Up to 3 legs per question, then ask "Want the other <k> legs too?"; one page read per leg.

### Verify
The date on the page is the travel date; the fare is for the class you name.

### Output
"<from> to <to>, <date>: <train> <dep> to <arr> (<duration>), <class> <fare> per person, <fare × n> for <n> (<operator page>, read <date>). Booking opens <date> ('<quoted rule>')." Keep the operator's currency; when it differs from the traveller's, add their currency with `convert_currency` (it covers TWD through ExchangeRate-API), naming its rate, date and source. On the board, a TWD price keeps no USD figure ("USD not converted: no ECB rate for TWD"). Pass lines: "Pass <price> vs legs <sum> (<leg fares>): the pass <costs more | saves <x>>."

### If it fails
A page blocks the read or shows an error: "not confirmed: <page> did not open", with the link. No trains for the date: "No trains shown for <date>; the timetable may not be out yet" and give the booking-window line. A station not found: try the station's local name once. A fare on the page that differs from the 1 Dec column: give today's and say "changed since 1 Dec 2026".

### Cost and time
Free; about 1 to 2 minutes a leg (estimate).

## eSIM sellers

| Seller | How to read | 1 Dec 2026 (USD) |
|---|---|---|
| [Airalo](https://www.airalo.com/taiwan-esim) (`/<country>-esim`, lowercase, spaces as hyphens) | Plain fetch works; every plan is on the country page | Taiwan 5GB/7 days $11.00, 10GB/7 days $17.50, unlimited 7 days $27.00; Japan 5GB/7 days $10.00 |
| Klook | The traveller's browser (`https://www.klook.com/en-US/esim/`, then the country's product) | Listing shows only "from US$1.25"; read the plan on the product page |
| KKday | The traveller's browser (search "<country> eSIM") | Blocks servers |

## Workflow: eSIM

### When
The traveller asks about mobile data, an eSIM or a SIM for the trip.

### Check first
None for Airalo (plain fetch). C2 for Klook and KKday. Fallback without a browser: Airalo only, and "Klook and KKday not read: they need your browser".

### Inputs
*   Days on the ground: arrival day to departure day, both counted (the Taiwan test trip: 8 days, so a 7-day plan is short).
*   Data per day: ask "About how much data a day: light (under 1 GB), normal (1 to 2 GB) or heavy (unlimited)?"; default normal. Data needed: 1 GB (light) or 2 GB (normal) × days; heavy needs unlimited.
*   Phone number: ask "Do you need a local phone number, or is data enough?"; default data only.

### Steps
1.  For each country of the trip, read Airalo's country page, then Klook's and KKday's: the first product whose title names only this country (not a region). A multi-country trip: also, from each seller that sells one, a regional plan covering all of them, as an extra row.
2.  From each seller take the cheapest plan with at least the days and at least the data (and a phone number, if they need one); if none has both, the plan that covers the days with the most data (then the cheaper), flagged "<days or data> short".
3.  Note the country the page priced for when it shows one ("priced for <country>"); otherwise "price country not shown".

### Limits
One plan per seller; three sellers.

### Verify
Each plan's days and data meet the need, or the row carries its "short" flag.

### Output
A table: seller · plan (data, days, phone number yes or no) · price (as shown, and in the traveller's currency by `convert_currency`) · priced for · link · read. Then what each gives up; never pick for them. Offer a reminder to install it the day before the flight ([reminders.md](reminders.md)).

### If it fails
A page does not open: that seller is "not confirmed: did not open", with the link. A stop page in the browser: the stop sentence in [sources.md](sources.md), "Rules for route 1".

### Cost and time
Free; about 3 to 5 minutes for three sellers (estimate).

Sources: `docs/research/2026-12-01-feature-data-sources.md`.
