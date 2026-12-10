# Flights

Contents:
- Before any flight workflow
- Workflow: Flight search
- Workflow: Cheapest dates
- Workflow: Explore destinations
- Workflow: Skyscanner sellers

## Before any flight workflow

*   **Airports.** Every flight tool takes 3-letter IATA codes. A city or airport name: `find_airports(query=<name>)` returns up to 10 with codes. A city with several airports (Tokyo: HND, NRT): search each, one at a time, and say which you searched. Default origin: the saved `home_airports` once confirmed ([profile.md](profile.md)); else ask "Which airport do you fly from?"
*   **Google searches run one at a time**, and the same search within 15 minutes returns the stored result with its first `checked_at` ([board.md](board.md)).
*   **Page loads.** Each traveller has 150 Google page loads a day (reset 00:00 UTC): a one-way `search_flights` is 1, a round trip 1 + `outbounds`, `search_dates` 1 per day in the window, `search_explore` 1. A search answered from a stored read (the same search within 15 minutes, another `offset`, `detail="full"`) uses none.
*   **Browser fallback** without the connector: Google Flights at `https://www.google.com/travel/flights?q=flights+from+<ORIG>+to+<DEST>+on+<YYYY-MM-DD>+through+<YYYY-MM-DD>`, read only. Set the page's own travellers, cabin and currency controls before reading; a link's values can be ignored (as in [hotels.md](hotels.md), "Reading Google Hotels in the browser"). Without a browser: give that link and "prices not checked".
*   **Saving a flight** to the board ([board.md](board.md), "Workflow: Budget") only after the traveller picks it: `kind` `flight`, `maps_query` like `HKG-TPE 2027-04-10 BR 856`, the price with `per: group` and the result's `price_basis`.

## Workflow: Flight search

### When
The traveller has set dates and wants flights ("flights from Hong Kong to Taipei on 10 April, back 17th").

### Check first
C1. Fallback: the browser route above (C2), else the Google Flights link.

### Inputs
*   `origin`, `destination`: IATA codes (see Airports).
*   `departure_date`, `return_date` (YYYY-MM-DD; leave out `return_date` for one way).
*   `adults` (1 to 9): the trip's travellers, else ask "How many adults are flying?"
*   `cabin`: `ECONOMY` unless they say `PREMIUM_ECONOMY`, `BUSINESS` or `FIRST`. `max_stops`: `ANY` unless they say `NON_STOP`, `ONE_STOP` or `TWO_PLUS_STOPS`.
*   `currency`: theirs. Leave `outbounds` at 5, `limit` at 15, `detail` at `summary` unless a step below says otherwise.
*   Children and infants: the tools price adults only. Count each child aged 2 or over in `adults` (infants under 2 are left out) and say "children priced as adults; child and infant fares not checked". The same `adults` goes to Skyscanner and `watch_flight`.
*   Flying into one city and home from another: two one-way searches, and say "priced as two one-ways".
*   More than 9 adults: "Google Flights prices up to 9 travellers at once; I'll price 9 and the rest book the same flight separately."

### Steps
1.  `search_flights(origin=<o>, destination=<d>, departure_date=<d1>, return_date=<d2>, adults=<n>, cabin=<c>, max_stops=<s>, currency=<code>)`.
2.  Read `summary`: count, price range, cheapest nonstop, cheapest per airline.
3.  Round trip: the cheapest outbounds are often one airline, and `summary`'s `coverage` names the airlines priced. To price the others (the traveller named one, or a one-way search for the same date lists more), search once per airline with `airlines=[<code>]` and `outbounds=1`: that airline's cheapest round trip, 2 page loads. One call with several codes can come back as one airline again.
4.  More itineraries: `offset=15`, then 30, while the traveller asks. `detail="full"` only when they ask about aircraft, legroom, amenities or each leg's CO2.
5.  Read the rest from the rows, not a new search. Legs give airport codes (`from`, `to`); `airports` names each code once. Per itinerary: `duration` (total minutes with connections), `layovers` (airport, minutes, `overnight`, `change_of_airport`), `self_transfer` (separate tickets: the traveller rechecks bags and misses a connection at their own risk), `mixed_cabin`, and Google's CO2 for all adults (`co2_g`, `co2_delta_pct` against the route's `co2_typical_g` in `summary`, `co2_tag` lower, typical or higher). Per leg: `operated_by` (a codeshare's operating airline code), `overnight`, `cabin` when it differs from the one searched. On a round trip these describe the outbound; `return` holds the return's, its legs from `first_leg` (0-based) on, and `summary` has `return_co2_typical_g`.
6.  Price level: `price_insights`, when present, is Google's for this search, in the same currency and party as `price_basis`: its `price`, the `usual_range` for similar trips, Google's `level` word when it gives one, and `history` (this search's lowest price by day: the first day, each change, the last). When the traveller asks whether to book now or wait, answer from `history` (its low, its high, the last few weeks' direction) and `usual_range`, and offer a watch with the target at the low end of `usual_range` ([reminders.md](reminders.md), "Workflow: Price watch"). Without `price_insights`, and only when they ask whether a fare is good: read the Google Flights page (the browser-fallback URL above) and quote "Prices are currently low | typical | high" with the date, else "Google's price level not confirmed". Never call a fare cheap yourself: say what Google's numbers say.
7.  Bags: Google's prices include taxes but not checked bags, and `baggage_pages` gives each airline's own baggage rules page (code to link, from Google). When the traveller compares airlines on price, or a low-cost airline (HK Express, Peach, Scoot, AirAsia, Jetstar, ...) is the cheapest shown, read each shown airline's page (web fetch, else the browser) and take, for the fare shown: free carry-on, free checked allowance, and the price of one checked bag on this route. Google doesn't say which fare brand a price is: give each brand's allowance in one line, or say "fare brand not confirmed". A link that doesn't open, or a page with no bag price (airlines move these pages and put prices on a sub-page): web search "<airline> checked baggage price" and open the airline's own page from the results, not a blog's, and cite the page you read. A fee in another currency: `convert_currency(amount=<fee>, from_currency=<its code>, to_currency=<the fare's>)` and show the rate with its date; without that tool, give the fee in its own currency and no all-in total. Quote the page and its read date; what it doesn't state is "not stated on <airline>'s page".
8.  Before the traveller books the itinerary they picked, and only if `confirm_flight` is in your tool list (Outhere lists it only where it works; without it, never offer it): `confirm_flight(origin=<o>, destination=<d>, departure_date=<d1>, return_date=<d2>, flights=[<outbound flight numbers>], return_flights=[<return flight numbers>], adults=<n>, cabin=<c>, currency=<code>)`, flight numbers as its legs show them. Say "Confirming the fare with the airline's own content, up to 20 seconds." Show each of `fares`: fare brand, exact price, bags per passenger (`baggage`; "not stated" is not zero), refund and change rules with penalties, and `expires_at`. Empty `fares`: "<airline> isn't sold through Duffel, so its bags and rules aren't confirmed here", name `airlines_returned`, and point to the airline's own site. A test-mode `note`: say these are test fares.
9.  The traveller picks an itinerary or asks how to book it: put it on the board with its price and `booking_url` ([board.md](board.md), "Workflow: Budget"), then `ready_to_book(trip_id=<t>, place_id=<id>, bag_fee={airline, amount, currency, url, checked_at})` with the one-bag, one-way fee read in step 7 (leave `bag_fee` out when not read). Show its card: each fact with its source and time, the `all_in` line, `check_at_checkout` and the link. Outhere never books; the traveller does, on that page.

### Limits
One search per route and date pair; then up to 5 per-airline calls (step 3) and 2 `offset` pages per question unless the traveller asks. A round trip uses 6 page loads with the default `outbounds`. One `confirm_flight` per itinerary the traveller is about to book (40 per 30 days). Baggage pages: up to 4 reads per airline shown (the linked page; if it fails, one web search and the airline's own pages it finds), free.

### Verify
`price_basis` names the party ("total for <n> adults, round trip"): `n` is the traveller's count. Each itinerary you show has a `booking_url`. Each airline you show has its bags line. `market` says which country Google priced for: repeat it.

### Output
With `price_insights`, first one line: "<price> <price_basis>. Google: similar trips usually cost <usual_range><; prices are currently <level>>. This search: <lowest>–<highest> since <first history date>, now <price> (Google Flights, read <checked_at>)." Then `summary`'s count and price range, then the 5 cheapest itineraries (plus the cheapest nonstop if it is not among them): airline and flight numbers (and "operated by" for a codeshare) · depart and arrive (local times, airports) · stops with each layover's airport and length (say overnight or change of airport) · duration · price (currency, `price_usd`) and `price_basis` · `[Book](<booking_url>)` on that row · checked `checked_at`. Then one row per other airline priced in step 3, with its `[Book](<booking_url>)`. Above the table: "Prices include taxes; checked bags are not included unless a fare says so". Under it, one line per airline shown: "<airline> bags: <free carry-on>, <checked allowance>, <checked bag price> ([<airline>'s baggage rules](<baggage_pages link>), read <date>)", or just the link when step 7 didn't read the page. With the fees read, add the all-in row the traveller can compare: "<airline> with 1 checked bag each: <fare + n × bag price>, worked out". Never an all-in from a fee you didn't read. Say "self transfer: separate tickets" on any itinerary with `self_transfer`. CO2 when the traveller asks or compares flights: "<co2_g / 1000> kg CO2e for <n> adults, <co2_delta_pct>% against typical (Google's estimate)". Then "Prices as offered in <market>." Saved answers: `member` and `preferred` on their rows, each `applied` line once under the table, and in `confirm_flight` each fare's `your_bags` beside its bags ([profile.md](profile.md), "Showing what saved answers changed").

### If it fails
*   `UNAVAILABLE` "Google Flights is rate-limiting ... Try again after <time>": no Google search before then; offer `search_flights_skyscanner` (paid) for this route and date, or wait.
*   `INVALID`: a non-IATA code (use `find_airports`), a past date, `return_date` before `departure_date`, more than 10 `airlines`: fix as the message says.
*   `PAGE_LOADS`: the browser route, or lower `outbounds` tomorrow.
*   `NO_RESULTS`: say "Google Flights shows no flights for this route and date"; offer nearby airports or dates.
*   `confirm_flight` `NOT_CONFIGURED`, `ALLOWANCE`, `BUDGET`, `UNAVAILABLE`: [board.md](board.md), "Error codes"; the Google Flights price and link stand, and bags and rules are "not confirmed: check the airline's site".

### Cost and time
Free. About 5 s a page: one way about 5 s, a round trip with 5 outbounds about 30 s. `confirm_flight` US$0.005 a check; the same route, dates and party within the hour is free.

## Workflow: Cheapest dates

### When
The traveller's dates are flexible ("cheapest week in April", "when is it cheapest to fly?").

### Check first
C1. Fallback: Google Flights' date grid in the browser (click the departure date field, then "Date grid"), else the link.

### Inputs
*   `origin`, `destination`; `start_date` and `end_date`: the first and last departure dates to price, `end_date` at most 30 days after `start_date` (31 dates). A whole month: the 1st to the last day. A longer window: split it into parts of 31 dates, one call each, at most 3 (the 3 months nearest the traveller's preferred dates), and say so. Economy only: for another cabin say "cheapest dates are for economy; I'll price <cabin> for the date you pick".
*   Round trip or one way, and nights away: from the chat, else ask "Round trip? How many nights away?"
*   `trip_nights` (1 to 30) for a round trip; for a range ("5 to 7 nights"), the middle value, rounded down, and say so; leave it out for one way.

### Steps
1.  `search_dates(origin=<o>, destination=<d>, start_date=<s>, end_date=<e>, trip_nights=<n>, currency=<code>)`.
2.  Take the 3 cheapest dates, plus any date the traveller named.
3.  For each, show its `options`: every airline's cheapest flight that day (up to 10, cheapest first) with flight numbers, departure and arrival times, stops (with `layovers`) and duration, and `options_count`, the number of flights Google showed. Never show only the price when options came back. Options carry the same fields as `search_flights` itineraries at `detail="summary"` (airport codes named once in `airports`, `self_transfer`, CO2 with the route's `co2_typical_g` at the top). On a round trip the options are outbound flights priced as the whole trip; the return is picked later.
4.  Before anything is booked or saved, run "Workflow: Flight search" for the date the traveller picks: it lists every flight that day (paged), the returns and the party's price. Dates are economy for 1 adult, and baggage is not in this data.

### Limits
31 days a call; each day in the window is a page load (a full month is 31 of the 150 a day). At most 3 windows (about 3 months) per question.

### Verify
Each date's price is economy, 1 adult; say so for a larger party.

### Output
"Cheapest departures <window>, economy, 1 adult, <trip_nights> nights (Google Flights, read <checked_at>)", then per date a table: airline, flight numbers, departs, arrives, stops, price, `[Book](<booking_url>)` (the option's, else the date's), and "<options_count> flights that day". Then the offer to search the chosen date for every flight and the party.

### If it fails
As "Workflow: Flight search"; `INVALID` "covers <n> days; the limit is 31": split the window.

### Cost and time
Free. About 1 s per day in the window (estimate): 31 days about 30 to 60 s.

## Workflow: Explore destinations

### When
The traveller has no destination yet ("where can I fly from HKG on 10 April?"), or a compare needs candidates ([compare.md](compare.md)).

### Check first
C1. Fallback: Google Flights Explore in the browser (`https://www.google.com/travel/explore`): type the origin in "Where from?", set the date and trip length, and read the list beside the map; else ask for 2 or 3 candidates.

### Inputs
`origin`; `departure_date` (a range: its first day, and say so); `trip_nights` (1 to 23; longer stays: use 23 and say so); not given: ask "How many nights away?", and "one way" leaves it out.

### Steps
1.  `search_explore(origin=<o>, departure_date=<d>, trip_nights=<n>, currency=<code>)`.
2.  Show the list as returned, cheapest first. Rank nothing beyond price; entry rules and seasons are for [compare.md](compare.md).
3.  `count` is every destination Google showed; 20 come per page. More: `offset=20`, then 40, while the traveller asks. Within 15 minutes a page comes from the same Google read and uses no page load. Each row also has `arrival_date`, `duration` and `layover_duration` (minutes), `lat`, `lng`, `image_url` (Google's photo) and `flights_url`; rows without a price come last.

### Limits
One search; further pages of the same search only when the traveller asks.

### Verify
Each row has a destination, country and price; prices are per Google Flights Explore for 1 adult (say so). A row with no price: "no fare shown".

### Output
"From <origin> on <date>, <n> nights, 1 adult (Google Flights Explore, read <checked_at>):" then one line per destination: name, country, price, stops, flight time and `[Flights](<flights_url>)`. "<count> destinations; showing <showing>." Then "Pick 2 or 3 to compare?"

### If it fails
As "Workflow: Flight search".

### Cost and time
Free; one page load, about 5 s.

## Workflow: Skyscanner sellers

### When
The traveller wants each booking site's price for a flight, or Google Flights is rate-limited and its message names this tool.

### Check first
C1 and C5 (one search). Fallback: Skyscanner in the browser, read only, Rules for route 1 ([sources.md](sources.md)): `https://www.skyscanner.com/transport/flights/<orig>/<dest>/<yymmdd>/<yymmdd>/?adultsv2=<n>`; read the first 5 results and each one's "View deal" sellers. One way: `https://www.skyscanner.com/transport/flights/<orig>/<dest>/<yymmdd>/?adultsv2=<n>`. Else Google Flights.

### Inputs
`origin`, `destination` (airport or city code, e.g. `TYO`), dates, `adults`, `max_results` 10.

### Steps
1.  `search_flights_skyscanner(origin=<o>, destination=<d>, departure_date=<d1>, return_date=<d2>, adults=<n>, max_results=10, currency=<code>)`. Say "Checking Skyscanner's sellers: about 20 to 40 seconds."
2.  For each itinerary read its sellers (seller, price, link). Match an itinerary to a Google Flights one only when the flight numbers and times match.
3.  A seller under half the median of that itinerary's sellers is unconfirmed: say so.

### Limits
One search per question; 10 searches per 30 days.

### Verify
Prices are economy for all adults from the Hong Kong point of sale (`market`), in USD with your currency beside them; `price_basis` names the party. Another cabin: say "Skyscanner here prices economy only".

### Output
The 5 cheapest itineraries; per itinerary: flights and times, then a table: seller · price (USD and the traveller's currency) · link · checked. Note "Skyscanner, sold from <market>".

### If it fails
`BUDGET`, `ALLOWANCE`, `FAILED_PAID`, `PAUSED`, `NOT_CONFIGURED`, `UNAVAILABLE` "busy: Apify ... lookups at once": [board.md](board.md), "Error codes"; then Google Flights.

### Cost and time
Up to US$0.03 a search; 20 to 40 s.
