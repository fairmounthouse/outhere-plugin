# Comparing 2 or 3 destinations

The traveller chooses the destination. You put the candidates side by side and never pick one.

## Workflow: Compare destinations

### When
"Taiwan or Japan in April?", "Taipei or Seoul?", "where should I go?".

### Check first
C1 for the fare and hotel rows. C2 for Google's fare level when a plain fetch does not show it, and for the getting-around row. Fallback without C1: Google Flights and Google Hotels in the browser ([flights.md](flights.md), [hotels.md](hotels.md)); without either, those cells say "not confirmed: needs Outhere or your browser".

### Inputs
*   Candidates: 2 or 3, from the chat; none named: ask "Which 2 or 3 places are you choosing between?"; "give me ideas": "Workflow: Explore destinations" in [flights.md](flights.md) and let them pick.
*   One city per candidate: for a country, use its capital and say "Using <capital>; tell me if you'd fly in elsewhere." (do not wait).
*   Airports: origin, the first of the confirmed `home_airports`, else ask "Which airport do you fly from?"; destination from `find_airports(query=<city>)`: the first result whose name has "International", else the first result.
*   Nights: from the chat; missing, ask "How many nights?" with the other questions.
*   Dates: fixed dates from the chat; or a window ("April, a week": 1 to 30 Apr of the next April to come, `trip_nights` 7). Hotel dates, the same for every candidate: the fixed dates; with a window ask "Which dates should I price hotels for?" (default: the window's first Friday plus the nights).
*   Party: adults and rooms (`adults` on hotel tools is per room, [hotels.md](hotels.md)). Passports: ask "Which passports are you travelling on?" with the other questions; unknown, the entry row says "tell me your passport".
*   Criteria: what the traveller said matters; none: ask in the closing line. Currency: the saved or stated one; neither: US dollars, and say so.

### Steps
Run every candidate with the same dates, party and rooms, one Google search at a time.
1.  **Cheapest fare:** with a window, `search_dates(origin=<o>, destination=<d>, start_date=<s>, end_date=<e>, trip_nights=<n>, currency=<code>)`, the lowest fare, its date and `booking_url` (economy, 1 adult: say so). With fixed dates, `search_flights(...)` for those dates ([flights.md](flights.md)), the cheapest itinerary for the party.
2.  **Fare level:** read the Google Flights page for that date (flights.md browser-fallback URL) with web fetch, else in the browser, and quote "Prices are currently low | typical | high" with the date. Click "View price history" and quote the range only if the page shows it. Neither: "not confirmed: Google's level not shown". Never call a fare cheap yourself.
3.  **Hotel night:** `search_hotels(query=<city>, check_in=<d>, check_out=<d>, adults=<n>, currency=<code>)`; the median headline nightly price of the rows with `stars` (per room for `adults` guests; also show it per person), with their count and range. One call per candidate; prices move between calls (Tokyo, 10 to 12 Apr 2027, 3 guests: US$125, 113, 109 in three calls within 3 minutes on 1 Dec 2026), so say it is one reading.
4.  **Things to do:** if a board's `name` names the candidate's city or country, its `list_places` total and the 5 places with the most independent sources ([tiers.md](tiers.md), "Inputs", its Independent sources row); none: "not researched" and offer [research.md](research.md).
5.  **Getting around:** the airport to the station named after the city in Google Maps (Taipei Main Station, Tokyo Station, Seoul Station) with "Workflow: Between two places", and, if the traveller plans a second city there, that leg with "Workflow: Rail" ([transport.md](transport.md)).
6.  **Weather:** coordinates and time zone from `https://geocoding-api.open-meteo.com/v1/search?name=<city>&count=1`, then the hotel dates one year earlier from the Open-Meteo archive ([checklist.md](checklist.md)); a rain day has `precipitation_sum` of 1 mm or more. Season: Taiwan, the CWA typhoon statistics' season line, and whether the dates fall in it; Japan, JMA's rainy-season and typhoon-season statements (web search on jma.go.jp; the live typhoon map only for trips within 2 weeks); other countries: "season not confirmed: no official page found".
7.  **Entry:** visa-free stay and arrival form for their passports, from [checklist.md](checklist.md).
8.  **One currency:** tool prices come in the traveller's currency; others with `convert_currency(amount=<x>, from_currency=<code>, to_currency=<theirs>)` (free), giving `rate_note` and the rate date once.

### Limits
3 candidates at most; one fare search (up to 31 page loads), one hotel search and one weather read per candidate.

### Verify
Each cell carries its source, link and read date; the same dates, party and rooms in every column.

### Output
A table with the candidates as columns and these rows: cheapest fare (date, price, link) · fare level (Google's words, date) · hotel night (median, count, range) · sourced places (count, top 5) · getting around ("<from> to <to>: <time>, <fare> (<source>, <date>)") · rain days last year · season statement · entry. A cell you could not fill says "not confirmed" and why. Close with one line per criterion the traveller named: "Cheapest fare: <A> (US$<x> vs US$<y>, read <date>). Hotel night: <B>. Rain days on those dates last year: <A> <n>, <B> <m>." No criteria named: give where each row lands and ask "Which of these decides it for you?" No overall winner, no "I'd go with". "Just pick": give each candidate with what it wins and what it gives up (as SKILL.md, "Plan it all"), then ask which criterion decides.

### If it fails
*   Flight and hotel codes: as in [flights.md](flights.md) and [hotels.md](hotels.md); a Google `UNAVAILABLE` "Try again after <time>": finish the rows that need no Google search, then say "ask me again after <time> for the rest".
*   `PAGE_LOADS`: shorten the fare window to the 14 days around the traveller's preferred date.
*   Open-Meteo or an official page will not open: that cell is "not confirmed: <page> did not open", with the link.

### Cost and time
Free with the connector (Google page loads: up to 31 a candidate for fares, 1 for hotels). About 3 to 5 minutes a candidate, browser reads included (estimate).

Tested on 1 Dec 2026: Google Flights SFO to TPE, 9 to 17 Apr 2027, read by a plain page fetch: "Prices are currently typical", lowest round trip US$935 (STARLUX, nonstop). The range was not in the page. Source list: `docs/research/2026-12-01-feature-data-sources.md`.
