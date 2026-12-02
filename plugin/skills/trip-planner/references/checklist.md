# Pre-trip checklist: entry, cards, money, weather

Entry rules, fees and windows change. Every line you give comes from the official page below, opened today, with its link and the date you read it. If the page would not open, say "not confirmed: <page> did not open" and give the link; never fill the gap from memory.

## Official pages (checked 1 Dec 2026)

The right column is what each page said on 1 Dec 2026, so you know what to look for. It is not a source: re-read the page today and give what it says now.

| Item | Official page | Said on 1 Dec 2026 |
|---|---|---|
| Taiwan arrival card (TWAC) | [twac.immigration.gov.tw](https://twac.immigration.gov.tw/) (National Immigration Agency; a JavaScript app: read it in the browser) | Free; one per person, children too; submit "within 7 days prior to your arrival date" |
| Taiwan visa-free stay | [BOCA visa-exempt entry](https://www.boca.gov.tw/cp-149-4486-7785a-2.html) | US, UK (British Citizen), EU: 90 days; confirmed onward ticket; US passport valid for the stay, others 6 months |
| Japan entry | [MOFA visa exemptions](https://www.mofa.go.jp/j_info/visit/visa/short/novisa.html) (blocks servers: use the browser) | US and most others: 90 days |
| Japan arrival QR | [Visit Japan Web](https://services.digital.go.jp/en/visit-japan-web/) (Digital Agency) | Immigration and customs QR, tax-free use. No registration window stated: say so |
| Korea K-ETA | [k-eta.go.kr](https://www.k-eta.go.kr/) notices; country list on [VisitKorea](https://english.visitkorea.or.kr/svc/contents/contentsView.do?vcontsId=1596082) | Exemption for 22 listed countries until 31 Dec 2027; fee KRW 10,000 if applying anyway |
| Travel advisory | [US State Dept advisories](https://cadataapi.state.gov/api/TravelAdvisories) (JSON, no key; each entry's title starts with the country and names its level) | Taiwan and Japan Level 1. For other passports use their own foreign ministry's advisory page |
| Taiwan transit card | [iPASS](https://www.i-pass.com.tw/en/Page/StandardAdult), [EasyCard](https://www.easycard.com.tw/en/use-range) (issuers) | iPASS: no deposit, sold at Taoyuan airport and convenience stores, works on Taichung MRT. EasyCard: MRT, buses, TRA, THSR. Current EasyCard price not stated |
| Japan transit card | [JR East Suica](https://www.jreast.co.jp/en/multi/pass/suica.html) (blocks servers); [JNTO IC cards](https://www.japan.travel/en/plan/ic-card/) | Suica ¥500 deposit, cash top-up; Welcome Suica no deposit, 28 days |
| Taiwan money, tipping | [Taiwan Tourism Administration tips](https://eng.taiwan.net.tw/m1.aspx?sNo=0002064) (quoting needs their consent: link and paraphrase) | 10% service charge in hotels and restaurants; major cards accepted. The page says nothing on tipping |
| Japan money, tipping | [JNTO tipping](https://www.japan.travel/en/plan/tipping-in-japan/) (no copying: link and paraphrase) | No tipping culture; still a cash culture in small shops |
| eSIM | [transport.md](transport.md), "Workflow: eSIM" | |

## Weather and typhoons

*   **Coordinates:** `https://geocoding-api.open-meteo.com/v1/search?name=<city>&count=1` gives `latitude`, `longitude` and `timezone`.
*   **Forecast:** `https://api.open-meteo.com/v1/forecast?latitude=<lat>&longitude=<lon>&daily=temperature_2m_max,temperature_2m_min,precipitation_probability_max&timezone=<tz>&forecast_days=16` per base city: 16 days counting today, so a date first appears 15 days before it (1 Dec 2026 returned 1 to 16 Dec). Credit "Weather data by Open-Meteo.com" with a link.
*   **Same dates last year:** `https://archive-api.open-meteo.com/v1/archive?latitude=<lat>&longitude=<lon>&start_date=<first day, a year earlier>&end_date=<last day, a year earlier>&daily=temperature_2m_max,temperature_2m_min,precipitation_sum&timezone=<tz>`. A rain day has `precipitation_sum` of 1 mm or more. Say it is one past year, not a forecast. The archive lags a few days; dates it lacks are "not in the archive yet".
*   **Typhoons, Taiwan:** season from the [CWA statistics](https://www.cwa.gov.tw/V8/C/K/Encyclopedia/typhoon/typhoon.pdf) ("July to September"; 1 April typhoon in 1911 to 2025). Live warnings on the [CWA typhoon page](https://www.cwa.gov.tw/V8/E/P/Typhoon/TY_NEWS.html); its track data can be weeks old, so read its date. **Japan:** [JMA typhoon map](https://www.jma.go.jp/bosai/map.html#contents=typhoon&lang=en).

## Workflow: Pre-trip checklist

### When
The traveller asks about entry rules, visas, arrival cards, transit cards, money, tipping or weather, or asks "what do I need before I go?".

### Check first
None required: plain web fetch first. C2 for the pages marked "use the browser", "blocks servers" or "JavaScript app" above (TWAC, MOFA, JR East Suica). Fallback without a browser: those items are "not confirmed: <page> needs your browser", with the link.

### Inputs
*   Destinations, base cities, arrival and departure dates, and the number of travellers: from the chat or the trip (`get_profile`, `trips`); missing dates: ask "When do you arrive and leave?"
*   Passports: ask "Which passports are you travelling on, and when does each expire?" With no answer, give everything except entry rules and say "Entry rules depend on your passport: tell me which one."
*   How they get around: public transport unless they say they drive.

### Steps
1.  For each destination, open each applicable page in the table, in this order: entry (visa-free stay), arrival card, advisory, transit card, money, weather, typhoon or rainy season. eSIM is one line offering "Workflow: eSIM" ([transport.md](transport.md)).
2.  Destinations or passports not in the table: web search "<destination> <item> <passport country>" (item: visa-free entry, arrival card, transit card, tipping; the advisory: "<passport country> foreign ministry travel advice <destination>"), and use only a page on a government or issuer's own domain (`gov.<country code>`, `go.jp`, the ministry or card issuer's site named on it); none found: "not confirmed: no official page found".
3.  Read each page today. Quote at most one sentence (25 words) per page; pages marked "link and paraphrase" get one sentence in your own words and the link.
4.  Work out each deadline for their dates and check passport validity against the rule. TWAC's "within 7 days prior" is read as arrival minus 6 days (the safe day either way the 7 are counted): 10 Apr arrival, from 4 Apr.
5.  Weather, per base city: the forecast for the days within the 16-day window and last year's archive for the rest (each line says which); a trip wholly beyond it: the arrival-to-departure dates one year earlier, and "the first forecast will exist on <arrival minus 15 days>".
6.  Season: Taiwan, quote the CWA season line ("July to September") and say whether the dates fall in it; Japan, JMA's typhoon and rainy-season statements (web search on jma.go.jp), the live map only within 2 weeks of arrival; other countries "season not confirmed: no official page found".
7.  Leave out what does not apply and say why ("K-ETA: not going to Korea"; "transit card: you're driving").

### Limits
One read per page per day. Visa letters, packing lists and insurance are out of scope.

### Verify
Each line has its page, read date and, for a deadline, the arithmetic. A page that now says something different from the 1 Dec column: give today's text and say "changed since 1 Dec 2026".

### Output
One line per item, in the order of step 1, then one reminder offer for all dated items ([reminders.md](reminders.md)):

```
☐ Visa: none for US passports, 90 days (BOCA, read 2026-12-01) · onward ticket needed
☐ TWAC, each of 3 travellers: from 4 Apr 2027 (arrival 10 Apr; "within 7 days prior", NIA, read 2026-12-01) · twac.immigration.gov.tw
☐ Advisory: Taiwan Level 1 (US State Dept, read 2026-12-01)
☐ Transit card: iPASS or EasyCard; EasyCard price not stated on its page (read 2026-12-01)
☐ Money: 10% service charge in hotels and restaurants; cards widely accepted (Taiwan Tourism Administration, read 2026-12-01)
☐ eSIM: want me to compare plans for your <n> days?
☐ Weather, Taipei, same dates last year (10 to 17 Apr 2026): <min> to <max> °C, <n> rain days (Open-Meteo archive, one past year)
Want reminders for the dated items?
```

### If it fails
A page does not open, or says nothing on the item: "not confirmed: <page> <did not open | does not say>", with the link. Open-Meteo errors: retry once; then "weather not confirmed".

### Cost and time
Free. About 1 minute a page, 5 to 10 minutes for a two-country trip (estimate).

Sources: `docs/research/2026-12-01-feature-data-sources.md`.
