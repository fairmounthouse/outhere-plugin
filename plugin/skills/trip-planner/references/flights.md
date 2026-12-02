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
3.  Round trip: the cheapest outbounds are often one airline. If the traveller named an airline, or `summary` shows other airlines flying the route that are missing from the itineraries, run once more with `airlines=[<codes>]` (2-letter IATA codes).
4.  More itineraries: `offset=15`, then 30, while the traveller asks. `detail="full"` only when they ask about aircraft, legroom, amenities or each leg's CO2.
5.  Read the rest from the rows, not a new search. Legs give airport codes (`from`, `to`); `airports` names each code once. Per itinerary: `duration` (total minutes with connections), `layovers` (airport, minutes, `overnight`, `change_of_airport`), `self_transfer` (separate tickets: the traveller rechecks bags and misses a connection at their own risk), `mixed_cabin`, and Google's CO2 for all adults (`co2_g`, `co2_delta_pct` against the route's `co2_typical_g` in `summary`, `co2_tag` lower, typical or higher). Per leg: `operated_by` (a codeshare's operating airline code), `overnight`, `cabin` when it differs from the one searched. On a round trip these describe the outbound; `return` holds the return's, its legs from `first_leg` (0-based) on, and `summary` has `return_co2_typical_g`.
6.  Only when the traveller asks whether a fare is good: read the Google Flights page (the browser-fallback URL above) with web fetch, else in the browser, and quote "Prices are currently low | typical | high" with the date. Neither works: "Google's price level not confirmed". Never call a fare cheap yourself.

### Limits
One search per route and date pair; at most 2 extra calls (`airlines`, `offset`) per question unless the traveller asks. A round trip uses 6 page loads with the default `outbounds`.

### Verify
`price_basis` names the party ("total for <n> adults, round trip"): `n` is the traveller's count. Each itinerary you show has a `booking_url`. `market` says which country Google priced for: repeat it.

### Output
`summary`'s count and price range, then the 5 cheapest itineraries (plus the cheapest nonstop if it is not among them): airline and flight numbers (and "operated by" for a codeshare) · depart and arrive (local times, airports) · stops with each layover's airport and length (say overnight or change of airport) · duration · price (currency, `price_usd`) and `price_basis` · booking link · checked `checked_at`. Say "self transfer: separate tickets" on any itinerary with `self_transfer`. CO2 when the traveller asks or compares flights: "<co2_g / 1000> kg CO2e for <n> adults, <co2_delta_pct>% against typical (Google's estimate)". Then "Prices as offered in <market>."

### If it fails
*   `UNAVAILABLE` "Google Flights is rate-limiting ... Try again after <time>": no Google search before then; offer `search_flights_skyscanner` (paid) for this route and date, or wait.
*   `INVALID`: a non-IATA code (use `find_airports`), a past date, `return_date` before `departure_date`, more than 10 `airlines`: fix as the message says.
*   `PAGE_LOADS`: the browser route, or lower `outbounds` tomorrow.
*   `NO_RESULTS`: say "Google Flights shows no flights for this route and date"; offer nearby airports or dates.

### Cost and time
Free. About 5 s a page: one way about 5 s, a round trip with 5 outbounds about 30 s.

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
"Cheapest departures <window>, economy, 1 adult, <trip_nights> nights (Google Flights, read <checked_at>)", then per date a table: airline, flight numbers, departs, arrives, stops, price, and "<options_count> flights that day". Each date's `booking_url`, and the offer to search the chosen date for every flight and the party.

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
"From <origin> on <date>, <n> nights, 1 adult (Google Flights Explore, read <checked_at>):" then one line per destination: name, country, price, stops and flight time. "<count> destinations; showing <showing>." Then "Pick 2 or 3 to compare?"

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
`BUDGET`, `ALLOWANCE`, `FAILED_PAID`, `PAUSED`, `NOT_CONFIGURED`, `UNAVAILABLE` "Apify ... 5 lookups at once": [board.md](board.md), "Error codes"; then Google Flights.

### Cost and time
Up to US$0.03 a search; 20 to 40 s.
