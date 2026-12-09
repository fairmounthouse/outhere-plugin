# Reminders: dates the traveller should not miss

Contents:
- When to suggest one
- Working out the date
- Workflow: Price watch
- Workflow: Reminder
- Workflow: Manage watches and reminders

Suggest a reminder when a date matters and a source states it. Create it only after the traveller says yes. Never invent a window: if no page states one, say "booking window not stated on <link>, checked <date>" and offer a reminder to check again instead.

## When to suggest one

| Trigger | Where the date comes from | Reminder date |
|---|---|---|
| A restaurant or venue opens bookings N days ahead or on a set day | The venue's own page or its booking platform page, opened today: inline or EZTABLE (Taiwan), TableCheck or OMAKASE (Japan), the official ticket page for timed entry | The opening day and time, in the venue's time zone |
| Rail booking opens | THSR: 29 days ahead, extended to the Sunday when that day is a Friday or Saturday ([transport.md](transport.md)) | The first day the travel date can be booked |
| Free cancellation ends on a booked hotel or tour | The booking's own terms; with the connector, `get_hotel_details` shows "free until <date>" per rate | 2 days before the deadline |
| Pre-trip admin | [checklist.md](checklist.md): arrival card window (Taiwan TWAC: from arrival minus 6 days), eSIM install (the day before the flight), rail pass pickup | The first day it can be done |
| Weather | Open-Meteo gives 16 days counting today ([checklist.md](checklist.md)) | 15 days before arrival: "first forecast available" |
| Price after booking | A refundable booking | Not a reminder: "Workflow: Price watch" on that hotel with the booked nightly price, in USD, as the target |

Seen on 1 Dec 2026 (re-read before use): Ghibli Museum "10 a.m. (JST) on the 10th of each month for the subsequent month"; TableCheck's Maguro Mart "up to 30 days in advance … open at 12:00 PM (noon)"; THSR 29 days. inline and OMAKASE pages block servers and inline forbids crawlers: read them in the traveller's browser, once, for the venue they named; without a browser say "not confirmed: <venue>'s booking page needs your browser" and give the link. EZTABLE shows only a last bookable date: say the rule is inferred from it.

## Working out the date

Count back from the date the traveller wants, in the venue's time zone, and show the arithmetic: "Dinner 15 Apr 2027; '30 days in advance', opens at noon: bookings open 15 Mar 2027 12:00 JST (read tablecheck.com/…, 2026-12-01)". A monthly release: "Ghibli visit 12 May 2027; tickets for May go on sale 10 Apr 2027 10:00 JST". If the rule is ambiguous (rolling days or a monthly release), say so and use the earlier date. No window stated: a reminder to check the page again 30 days before the wanted date (our default).

## Workflow: Price watch

### When
The traveller says yes to a watch offer, or asks "tell me if it drops". Offer one after a flight or hotel search they liked, after booking a refundable hotel, or from a recent search in `get_profile` ("You looked at HKG-TPE for 10 April; want me to watch it?"). At most one offer per search; never create one unasked.

### Check first
C1. Fallback: "Outhere isn't connected here. Google Flights can track this route for you: open the search and turn on 'Track prices' (it needs your Google account)." For hotels: "Google Hotels has the same 'Track prices' switch."

### Inputs
*   Which watch: exact dates for a flight, `watch_flight`; a window of up to 31 days with a target, `watch_flexible_flight` (economy, 1 adult); one hotel and dates, `watch_hotel` (its `entity_key` from `search_hotels`, run with the hotel's name and city if this chat has none, and its name). `watch_hotel` takes at most 9 guests a room; a bigger room cannot be watched: say so.
*   `target_price_usd`: ask "Email you on any new low, or only under a price?" A price in another currency: `convert_currency(amount=<x>, from_currency=<code>, to_currency="USD")` and say the rate and its date. A flexible watch needs one: if `search_dates` ran in this chat, offer its cheapest price as the reference; otherwise ask "Alert you under what price?" After booking, the booked nightly price in USD. `watch_hotel`'s target is the room's nightly price: a per-person cap times the guests in the room. `watch_flight`'s target is the price for all `adults` together: a per-person figure times the adults. `watch_flexible_flight` prices 1 adult. Suggest a target under today's price. A target at or above today's price is met already: the watch then treats today's price as the low and emails only a lower one.
*   `adults`: the party (flights 1 to 9; hotels the guests in one room, 1 to 9). `cabin`: as searched.

### Steps
1.  Unless the traveller's yes already named the route or hotel, dates and target, say what will be created and wait for yes: "Watch <route or hotel>, <dates>, <party>? It's checked daily, and you get an email at the address you signed in to Outhere with when there's a new low<, at or under US$<target>>."
2.  `watch_flight(origin=<o>, destination=<d>, departure_date=<d1>, return_date=<d2>, cabin=<c>, adults=<n>, target_price_usd=<t>)`, or `watch_flexible_flight(origin=<o>, destination=<d>, start_date=<s>, end_date=<e>, target_price_usd=<t>, trip_nights=<n>)`, or `watch_hotel(entity_key=<k>, hotel_name=<name>, check_in=<d>, check_out=<d>, adults=<n>, target_price_usd=<t>)`. Each prices once now. When the watch is for a trip on the board (this chat's `create_trip`, or a trip in `get_profile`), add `trip_id=<id>`, as `add_reminder` takes it: the trip page then shows the watch.
3.  Give the current price from the answer.

### Limits
10 active watches, of which at most 2 flexible. Watches and alerts are in USD; the saved currency is shown beside it.

### Verify
The answer has a `watch_id` and a current price for the dates and party you sent.

### Output
"Watching <label>: now US$<current_price_usd> (<your currency> <x>). Checked daily; an email to your Outhere sign-in address on a new low<, at or under US$<target>>." No current price in the answer: "not priced yet; the first daily check prices it". `target_met_now: true`: add "Today's US$<current_price_usd> already meets your US$<target> target, so you get an email only if it drops below US$<current_price_usd>. Want a lower target?"

### If it fails
*   `WATCH_LIMIT` or `FLEX_LIMIT`: `list_watches`, show them, and ask "You have 10 watches (2 flexible at most). Stop or pause one of these to add this?"; then "Workflow: Manage watches and reminders".
*   `INVALID`: a past date, more than 31 days, a missing flexible target, a non-IATA code: fix as the message says.
*   `UNAVAILABLE` "Try again after ...": the watch was not created; offer to create it after that time.

### Cost and time
Free; about 5 to 30 s (it prices once).

## Workflow: Reminder

### When
A date from "When to suggest one" matters for this trip and a source states it; the traveller says yes to "Want a reminder on <date>?".

### Check first
C1. Fallback: list the reminders in the chat and write `reminders.md` in the working folder as a table (date · what · link · source · read date), and offer them as calendar lines the traveller adds: "<date>: <what> <link>".

### Inputs
*   The rule and its page: read today ("Working out the date"); never from memory.
*   `due_on`: a UTC date; the digest goes out at 08:00 UTC that day. Use the table's "Reminder date" as it stands, except that a booking that opens at a set time (a venue, THSR) uses the day before its opening day, so the email arrives first.
*   `note`: what to do, in the traveller's words, plus the quoted rule and where it was read: "Book Maguro Mart for 15 Apr: 'up to 30 days in advance … noon' (tablecheck.com, read 2026-12-01)". Up to 500 characters.
*   `link`: the booking or official page. `trip_id`: the board's, when there is one.

### Steps
1.  `list_reminders()`; one whose `note` names the same venue with the same `due_on` already exists: say "You already have that reminder: <note>." and stop.
2.  Offer it with the arithmetic, "Want a reminder on <due_on> (<arithmetic>)?", and wait for yes; a yes to this offer is the only one needed.
3.  `add_reminder(due_on=<YYYY-MM-DD>, note=<text>, link=<url>, trip_id=<id>)`.

### Limits
50 open reminders; `due_on` within 730 days. One reminder per venue and date.

### Verify
The answer's `due_on` and `note` match what you showed.

### Output
"Reminder set for <due_on>: <note>. It arrives in the 08:00 UTC email that day (<that time in the destination's time zone>)."

### If it fails
*   `REMINDER_LIMIT`: `list_reminders`, show them, ask which to stop.
*   `INVALID` "due_on ... is in the past": the window has opened; tell the traveller to book now with the link. `INVALID` "due_on must be within 730 days": set a reminder to re-check the page closer to the trip.
*   `NOT_FOUND` (trip): leave out `trip_id`.

### Cost and time
Free; about 1 s.

## Workflow: Manage watches and reminders

### When
The traveller asks what they are watching, wants a target changed, a watch paused or stopped, or a reminder removed; or a limit was hit.

### Check first
C1. Fallback: "Outhere isn't connected here; you can see and stop your watches on plan.outhere.com. Reminders keep emailing until stopped with Outhere connected."

### Inputs
`watch_id` from `list_watches` or `get_profile`; `reminder_id` from `list_reminders`.

### Steps
1.  `list_watches()` and `list_reminders()`; show them.
2.  Change a target: `change_watch(watch_id=<id>, target_price_usd=<t>)` (convert from their currency first).
3.  Change a reminder's date or note: there is no edit tool; stop it (step 5) and add a new one ("Workflow: Reminder"), saying so.
4.  Pause or resume: `change_watch(watch_id=<id>, active=false)` or `active=true`. Pausing needs no confirmation.
5.  Stop for good (a watch or a reminder): ask "Stop <label> for good? It won't check or email again. Say pause instead to keep it." and on yes `stop_watch(watch_id=<id or reminder_id>)`.

### Limits
Resuming counts toward the 10 watches.

### Verify
List again after a change and confirm the row changed.

### Output
Watches: "<label> · now US$<price> (checked <time>) · target <t or none> · <active | paused>". Reminders: "<due_on> · <note> · <link>".

### If it fails
`NOT_FOUND`: re-read ids with `list_watches` or `list_reminders`. `INVALID` "give target_price_usd or active": pass one. `WATCH_LIMIT` on resume: stop another first.

### Cost and time
Free; about 1 s a call.
