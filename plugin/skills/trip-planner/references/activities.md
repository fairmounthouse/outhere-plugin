# Things to book: tours, tickets, transfers, passes, eSIMs

Contents:
- Platforms and routes
- Browser rules
- Workflow: Attraction tickets
- Workflow: Activity search
- Workflow: Klook
- Workflow: KKday
- Workflow: Compare activities
- Evidence

Search every platform that covers the destination, then compare like for like. Each option you show carries its platform, price, what the price covers, when you checked it and a link. No platform pays us for placement, so rank by the traveller's criteria (price, rating, reviews, cancellation, time), never by platform. Show each platform's result as it is; never hide or rank down an option because of who earns from the booking.

## Platforms and routes

Tested 1 Dec 2026 on Taipei.

| Platform | Strongest in | How to search | Tested |
|---|---|---|---|
| Viator, Civitatis | Global | Outhere `search_activities` (one list, free); or the traveller's own Viator connector (`search_experiences` needs `searchTerm`, `startDate`, `endDate`) or Civitatis connector (`search-activities` needs `destination`, `startDate`, `days`, `travelers`) | Works |
| TourRadar | Multi-day group tours | Outhere `search_multiday_tours`, or the TourRadar connector | Works |
| Klook | Asia (Taiwan, Japan, Korea, HK, SE Asia) | Outhere `compare_ticket_sellers` for one attraction (paid); the traveller's browser, or paid `search_activities_klook` | Works without login |
| KKday | Asia, especially Taiwan | Outhere `compare_ticket_sellers` for one attraction (paid); the traveller's browser for search; paid `search_activities_kkday` for dated prices | Works without login |
| GetYourGuide | Global, thin in Taiwan | GetYourGuide connector in Claude (no sign-in) | Not tested |
| Trip.com | Asia; rail, attractions | The traveller's browser: "Attractions & Tours" search | Not tested |
| 12Go, Airalo and other rail or eSIM sellers | Trains, buses, eSIMs | [transport.md](transport.md) | 12Go blocks servers; Airalo readable (1 Dec 2026) |

A connector that would help but is not installed: say once "The free <platform> connector would add <platform>'s own prices; in Claude it's under Settings, Connectors." In Claude Code: `claude mcp add --transport http viator https://exp-app-mcp.prod.ep.viator.com/mcp` and `claude mcp add --transport http civitatis https://civitatis-claude-app.civitatis.com/mcp`. Then carry on with what you can reach.

## Browser rules

The same rules as [sources.md](sources.md), "Rules for route 1": one tab, read only, stop on a challenge or error page, never read cookies. Never add to cart, log in or check out.

*   **Consent banners:** choose the option that declines non-essential cookies. If there is none (KKday has only "Cookie Settings", which opens a policy page), leave the banner alone and keep reading; do not click accept. Say once: "KKday's cookie banner has no reject button, so I left it unanswered."
*   **Wait for results.** Results render about 1.5 seconds after the page loads.
*   **Read the page text, two or three cards at a time** if your browser tool cuts long script output. Avoid the word "cookie" in page scripts; some tools block that output.
*   **Note the currency** shown in the site header. Both sites showed US$ by default in the test.
*   **Links:** canonical form, tracking removed: Klook `https://www.klook.com/activity/<id>-<slug>/`; KKday the URL the product page names as canonical (`/en/product/<id>` redirects to it).

## Workflow: Attraction tickets

### When
A ticketed attraction (museum, aquarium, observatory, theme park, show) in a day plan ([plan.md](plan.md), "Workflow: Check a day plan" step 6) or a question ("tickets for Singapore Oceanarium?"). Report #53 (8 Dec 2026): an agent quoted the official S$55 when Klook sold the same ticket for S$47.

### Check first
C1 for `compare_ticket_sellers`. Fallback: C2 and "Workflow: Klook" and "Workflow: KKday"; with neither, the search links and "resellers not checked".

### Inputs
The attraction as its sign names it; its city; the day; the party (`travellers`, adults); the official price and page if you read them.

### Steps
1.  `compare_ticket_sellers(attraction=<name>, city=<city>, date=<YYYY-MM-DD>, travellers=<n>, currency=<code>)`. It compares Klook, KKday, Viator and Civitatis by default; `sellers=[...]` narrows it (a retry of one seller).
2.  Official price: read the attraction's own ticket page and pass `official_price` and `official_url` so it is ranked with the sellers; otherwise say "official price not read".
3.  Show `cheapest` first, then each row: seller · title · price per person on the date (`price_basis`) · total · what it covers (`includes`, `other_tickets`) · cancellation · link · checked. A "from" price is not for the date: say so.
4.  Repeat every `sellers` note that says "not listed" or "not checked", with its `search_links` link; say once that Trip.com and Pelago are not read (`not_covered`). Say what the call cost (`cost`).
5.  Follow `next` when the traveller picks, or to retry a seller.

### Limits
One call per attraction and day; 20 comparisons per 30 days (Klook and KKday searches), reused free within the hour.

### Verify
Every price names its seller, `price_basis`, link and `checked_at`; the official price is the traveller's or your reading, with its page.

### Output
`cheapest` line, then a table: seller · ticket · price per person on <date> · total for <n> · covers · cancellation · link · checked; then the not-listed and not-checked sellers with links.

### If it fails
A seller "not checked: ALLOWANCE" or "BUDGET": say so, give its search link; the other rows stand. `INVALID` (past date, official price without its page): fix.

### Cost and time
Up to about US$0.16 (Klook US$0.05 + US$0.06 dated, KKday US$0.025 + US$0.012 a product); Viator and Civitatis free; 20 to 60 s.

## Workflow: Activity search

### When
The traveller asks for tours, tickets, day trips, classes or transfers in a city ("food tour in Taipei", "day trip to Jiufen").

### Check first
C1 for `search_activities` and `search_multiday_tours`. Fallback: the traveller's own Viator or Civitatis connector if you have it; otherwise C2 and "Workflow: Klook" and "Workflow: KKday"; with neither, links to each platform's search page and every price "not checked".

### Inputs
*   `destination`: one city; search each city of the trip separately.
*   `start_date`, `end_date`: the days in that city (YYYY-MM-DD); `travellers` (1 to 20): the party.
*   `query`: the traveller's words, up to 4 words ("food tour", "Jiufen day trip"); leave out for everything.
*   The traveller's criteria: if they compare and named none, ask "What matters most: price, rating, free cancellation or duration?"

### Steps
1.  `search_activities(destination=<city>, start_date=<s>, end_date=<e>, travellers=<n>, query=<words>, currency=<code>)`.
2.  Read `platforms`: one note per platform (how many kept, "query not supported" on Civitatis, "over 85 days away: prices are for research" on Viator). Repeat any note that limits the result.
3.  Drop rows that are off topic or whose `location` is outside the trip's cities; a `location` of "not confirmed" may be another city: say so.
4.  Once the traveller picks a day for a shortlisted activity: `search_activities(destination=<city>, start_date=<that day>, end_date=<that day>, travellers=<n>, query=<words from that activity's title>, confirm_on_start_date=true)`. It checks the first 5 rows, Civitatis first (price and availability on that day), then Viator (group size, `fits_party`); the `confirmed` line says how many were checked. The activity not among them: "not confirmed for <date>". A checked Civitatis row has `sessions`: each time, its modality and every ticket type's price (child tickets too), and `spots` when Civitatis gives them. A checked Viator row has `includes`, `excludes`, `meeting_point` (start, end, pickup), `cancellation` (the policy text), `languages`, `options`, `operator`, `age_bands` and `notes` (the operator's notes): answer "what's included", "where do we meet" and "can we cancel" from them, not by calling again.
5.  Multi-day group tours, only when the traveller asks for a multi-day or package tour: `search_multiday_tours(query="<country> <n>-day tour")`; rows: tour · operator · days · price · rating · link · checked. `rating_parts` breaks the rating down (guide, food, transport, accommodation, itinerary, operator); `discount` (percent and amount off) means the price is already discounted.
6.  In East or South-East Asia (Taiwan, Japan, Korea, Hong Kong, Macau, mainland China, South-East Asia), also run "Workflow: Klook" and "Workflow: KKday" (for one attraction's tickets, "Workflow: Attraction tickets" does both); then "Workflow: Compare activities".
7.  The traveller picks an activity or asks how to book it: put it on the board with its price and page link ([board.md](board.md), "Workflow: Budget"), then `ready_to_book(trip_id=<t>, place_id=<id>)` and show its card; they pick the date and travellers on the platform's page.

### Limits
One call per city and query; up to 10 options shown per city (the top by the traveller's criteria, else by price, and say so).

### Verify
Each row shown has platform, price, `price_basis`, rating with `rating_scale`, cancellation, link, `checked_at`. A "from" price is "from US$<x>, not confirmed for your dates" until step 4 or a product page confirms it.

### Output
A table: activity · platform · price (per person or group, with `price_basis`) · rating (scale) · reviews · duration · cancellation · link · checked.

### If it fails
*   `UNAVAILABLE` naming Viator and Civitatis: both failed; retry once after 60 s, then the traveller's connectors or the browser platforms. One platform "failed" in `platforms`: "<platform> didn't answer; these are from <other>."
*   `message` "No results for that search.": run once without `query`; still none, "Viator and Civitatis list nothing for <city> on these dates."
*   `UNAVAILABLE` "TourRadar: failed": say so; use the TourRadar connector if you have it.
*   `INVALID` (a past date, travellers 1 to 20, end before start): fix.

### Cost and time
Free; about 5 to 15 s a call (estimate).

## Workflow: Klook

### When
Activities in East or South-East Asia (the list in "Workflow: Activity search" step 6), or the traveller names Klook.

### Check first
C2 for the free browser route. Fallback: C1 and C5 for `search_activities_klook`; with neither, give `https://www.klook.com/en-US/search/result/?query=<words>` and "prices not checked".

### Inputs
Search words: "<city> <thing>" (URL-encoded); the day for the product page: the day the traveller picked, else ask "Which day would you do it?"; the party.

### Steps
1.  Browser: open `https://www.klook.com/en-US/search/result/?query=<city>%20<thing>`, wait 1.5 s, read the first 20 cards: title, "from" price, rating and review count, booked count, cancellation tag, link. Labels such as "Klook's choice" are promotion: ignore them for ranking.
2.  Drop off-topic results (a Jiufen tour in a food-tour search) and results outside the trip's cities.
3.  Product page for each option you will show: up to 3, the best by the traveller's criteria, else the 3 cheapest on-topic cards: open the availability calendar on the day, pick the package for the party (the standard adult ticket unless the traveller said otherwise), and read the price under the date, the package name, what the price covers (per person or per group) and the cancellation terms. Sold out or no price that day: "not available on <date>".
4.  Paid route (no browser): `search_activities_klook(query="<city> <thing>", date=<YYYY-MM-DD>, currency=<code>)`. `date` prices only the first 3 rows (`date_prices`), so make the words specific. Pick the ticket in `date_prices` that matches the party; the cheapest may be a student or private-group ticket. Each ticket's `seats_by_time` gives the seats left at each time slot. No day yet: leave out `date`; prices stay "from". Every row also has `booked` (Klook's booked count), `earliest_start`, and `was_price` when Klook crosses out a higher price.

### Limits
Browser: the first 20 cards, then product pages for up to 3 options. Paid: 10 searches and 10 dated lookups per 30 days.

### Verify
A price you compare is from the product page (or `date_prices`) for the trip date and party; a results-card price is "from, not confirmed". A missing cancellation tag on a card means "not shown", not "no".

### Output
Rows for "Workflow: Compare activities": title · Klook · price on <date> for <ticket> (or "from US$<x>, not confirmed") · covers · rating (Klook's 5-point scale) · reviews · cancellation · canonical link · checked.

### If it fails
Browser: a stop page, the stop sentence in [sources.md](sources.md), "Rules for route 1"; then the paid route. Paid: `BUDGET`, `ALLOWANCE`, `FAILED_PAID`, `PAUSED`, `NOT_CONFIGURED`, `UNAVAILABLE` "busy: Apify ... lookups at once": [board.md](board.md), "Error codes".

### Cost and time
Browser free, about 2 minutes for a search and 1 minute a product page (estimate). Paid US$0.05 a search, plus US$0.06 with `date`; 10 to 40 s.

## Workflow: KKday

### When
Activities in East or South-East Asia (as Klook), especially Taiwan, or the traveller names KKday.

### Check first
C2 to search (Outhere has no KKday search). C1 and C5 for dated prices. Fallback: no browser means no KKday search: give `https://www.kkday.com/en/product/productlist?keyword=<words>` and "not checked".

### Inputs
Search words "<city> <thing>"; the day, as for Klook (asked if not picked); `travellers` (1 to 20).

### Steps
1.  Browser: open `https://www.kkday.com/en/product/productlist?keyword=<city>%20<thing>`, wait 1.5 s, read the first 20 cards as for Klook; collect product links (`/product/<id>`) for up to 3, chosen as in Klook step 3.
2.  Product page in the browser first (as Klook step 3: calendar, package, price under the day, covers, cancellation). The paid lookup only for product links the traveller pastes (no browser), or when the traveller wants prices for several dates: `search_activities_kkday(product_urls=[<1 to 3 links or ids>], date_from=<d>, date_to=<d>, travellers=<n>, currency=<code>)`. `date_from` and `date_to` both the day (at most 7 days apart).
3.  Read per package: the adult price on each date, the total for the travellers, and `slots`: every time slot with its seats left (`stock`) and each ticket's price (child and toddler tickets too). Products under `not_priced` had nothing on sale on those dates.

### Limits
Browser: the first 20 cards, up to 3 product pages. Paid: 1 to 3 products a call, 20 products per 30 days. Links without the browser: `https://www.kkday.com/en/product/<id>`.

### Verify
The package name and date match what you show; the total assumes adult tickets: say so for a party with children.

### Output
Rows for "Workflow: Compare activities", with KKday's 5-point rating scale and the package name.

### If it fails
`INVALID` "Each product_urls entry must be a kkday.com product link (…/product/772385) or its number" or "product_urls must hold 1 to 3 links": fix. Paid codes: [board.md](board.md), "Error codes". Browser stop page: as for Klook.

### Cost and time
Browser free (estimate as Klook). Paid US$0.012 a product; 10 to 20 s.

## Workflow: Compare activities

### When
The traveller is choosing between activities found on two or more platforms.

### Check first
None beyond the searches that found the options. `convert_currency` needs C1; without it, show each price in its own currency.

### Inputs
The options from "Workflow: Activity search", "Workflow: Klook", "Workflow: KKday" and the traveller's connectors; the date; the party; the traveller's criteria.

### Steps
1.  One currency: the traveller's. A price from a tool already has it; others: `convert_currency(amount=<x>, from_currency=<code>, to_currency=<theirs>)`, and give its `rate_note` and `sources` (source and `rate_date`) once under the table.
2.  Per person: a group price divided by the travellers, with the formula.
3.  Same product on two platforms only when the stops or venue, duration and what is included match, read from both product pages; say what matched. A similar title alone is "possibly the same, not confirmed". (Test: the Ningxia Night Market tour cost US$42.89 on Klook and US$60 on KKday; title was the only signal checked.)
4.  Suspect: with 3 or more options of the same kind, a price under half their median is suspect (the test found a US$4.19 night market tour against US$21 to 58). Open it and say what it includes. With 2 options, do not judge.
5.  Order by the traveller's criteria; without any, by price per person, and say so. Without `convert_currency`, order within each currency and say "not converted".

### Limits
Up to 3 options per platform and 10 in all: the top 10 by the traveller's criteria (else price per person), keeping at least the best one from each platform that had a match.

### Verify
Every row has a price for the same date and party, or is marked "from, not confirmed"; every row has its link and check time.

### Output
A table: activity · platform · price per person on <date> · covers · rating (scale) · reviews · cancellation · duration · link · checked · evidence ("listing only", or the sources of a board place, from `list_places`, whose `name` appears in the activity's title or is its venue). Close with what each of the top 3 gives up; never pick for them.

### If it fails
`UNAVAILABLE` from `convert_currency`: show each price in its own currency and say "no exchange rate right now".

### Cost and time
Free beyond the searches; about 1 minute to assemble.

## Evidence

A platform listing proves the activity exists and what it costs. It is not evidence that the activity is good: that comes from organic sources ([research.md](research.md)). Say which is which.
