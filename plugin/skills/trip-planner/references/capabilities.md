# What each workflow needs

## Before a workflow

1.  **Check your own tools, not the app's name** (SKILL.md, "Before any workflow"): one app has different tools for different people (Claude desktop with or without the Chrome extension). Run the checks in the workflow's row below, then give the one-line notice.
2.  Never ask the traveller to debug tools, settings or extensions; ask only what only they can do: confirm an account is theirs, sign in themselves, connect the extension, paste links.
3.  Open the workflow's section ([index below](#where-each-workflows-steps-are)) and do its nine parts in order. An error code a section does not name is in [board.md](board.md), "Error codes".
4.  After the notice, start at once. Wait for a yes only where a step says "wait for yes", and for paid work over the threshold in "Paid work: ask first". One yes covers the step it was asked for; never ask twice for the same thing.
5.  **A failed Verify check:** never show the result as checked or repair a value by hand. Show that row marked "not confirmed: <the check that failed>", or leave it out and count it in the Output's line ("2 left out: no booking link"). A whole result that fails Verify: run the step once more; still failing, say what failed and file `report_issue(reporter="agent", kind="tool_error", tool=<tool>, what=<the check that failed>)`.
6.  **Shown numbers:** totals to 2 decimals in their currency (under a cent: "under US$0.01"); a unit price as the tables give it ("about US$0.003 a post"); durations under 90 minutes in minutes, rounded up, longer ones in hours to the half hour. Dates you say as "10 Apr 2027"; dates in evidence and records (read dates, source dates, files) as YYYY-MM-DD. Times with their zone ("08:00 UTC", "12:00 JST").
7.  **Files:** the working (trip) folder is the current directory in Claude Code, or where the traveller says; where you cannot write files, show each file in the chat as a code block.

`get_profile`'s `agent_surface`: `cli` in Claude Code or another terminal, `desktop` in a desktop app, `web` in a browser tab, `mobile` in a phone app; `capabilities`, `agent_model` and `app_plan` as its schema says. Leave out what your system prompt does not say.

## Checks

| Check | One step | Passes when |
|---|---|---|
| C1 Connector | Call `get_profile` once per chat; later workflows reuse that answer | It answers. No such tool, or a sign-in error, fails. |
| C2 Browser route | Public pages: open one new tab in any browser you have (R1, R2 or R4, [Account routes](#account-routes)); no question. A step needing the traveller's account: ask which of your routes to use (same section). None fails at once; do not ask the traveller about it | Public pages: the tab opens. Account steps: the traveller picks a route, or you have exactly one and they accept it (R4 always needs their yes), and its tab or connection opens. |
| C3 The traveller's own account on a site | In that tab open the site and read who is signed in: Instagram `https://www.instagram.com/` (profile link in the side bar), RedNote `https://www.rednote.com` (Me), TikTok `https://www.tiktok.com` (Profile), Google `https://www.google.com/maps` (avatar at the top right; its menu shows the email). Ask "Signed in as <name>: is that your account?" | The traveller says yes. A sign-in page, someone else's account, or no answer fails. Never sign in for them. |
| C4 Shell | With a shell tool, run `uvx yt-dlp --version` and `ffmpeg -version` | Both print a version (`ffprobe` ships with `ffmpeg`). YouTube speech needs only `yt-dlp`. |
| C5 Paid budget | Call `get_usage` | Today's room, the 30-day room and the tool's allowance cover the count times the price. Tell the traveller the count and cost before you start ([sources.md](sources.md), "Route 3: paid lookups"). |

C5 in numbers: today's room is `research_budget_usd` minus `research_spend_usd` (resets 00:00 UTC); the 30-day room `research_budget_30d_usd` (US$5) minus `research_spend_30d_usd`; a tool's allowance left is `left` in its `allowances_30d` row, else its full allowance ([sources.md](sources.md), table).

## Account routes

Saves and lists are behind the traveller's sign-in. These are every way to reach them, best first. Before the first step that needs an account, ask once, naming the site: "To read your Instagram I can use <the routes you have, in this order, each in a few words>. Which one?" With one route, say it and start (R4 still waits for a yes). Use the chosen route for the rest of the chat. No answer: use none and take the workflow's fallback. Then run C3 on that route.

| Route | What it is | Say in the question | Rules |
|---|---|---|---|
| R1 Their own browser | An extension that drives the traveller's everyday browser: Claude in Chrome; the ChatGPT browser extension (Chrome, Edge, Brave, Opera, Vivaldi) | "your own Chrome, where you may already be signed in" | If the tool reaches several browsers, ask "Which one is yours?" and use only that one. |
| R2 Your app's built-in browser | A browser inside the app with its own profile: Claude desktop's built-in browser (Cowork only); the ChatGPT desktop app's browser (Work or Codex, ⌘⇧B) | "my built-in browser, which is separate: you'd sign in there or import Instagram's cookies" | Claude imports site by site ("Stay signed in to your sites", "Import cookies"): from Chrome, Edge, Brave, Chromium or Firefox on macOS and Linux, Firefox only on Windows, never Safari. ChatGPT: Settings → Browser in the desktop app. Tell them to import only the sites the workflow needs. |
| R3 Your platform's own link | The assistant's company owns the site or links the traveller's account to it, for example Meta AI or Muse with Instagram | "your Instagram linked to Meta AI" | Works on Muse once Instagram is linked in Meta Accounts Center (Muse offers the link when it is missing; [Evidence](#evidence)). Unverified elsewhere. Check first: list the collection names and the account through it, and ask "Signed in as <name>: is that your account?" If it cannot list saved posts, say so and offer the next route. |
| R4 A browser or computer on your vendor's servers | A cloud browser or remote computer the assistant controls: ChatGPT's agent or Work cloud browser, Muse's cloud browser, Grok Bot's cloud computer, Instinct's computer | "a browser on <vendor>'s servers: you'd sign in to Instagram there yourself, and Instagram may ask you to confirm a new login" | Wait for a yes. Never type their password or codes; they sign in. Never for Google Maps saved lists ([maps-lists.md](maps-lists.md)). |
| No route | Nothing above | | The workflow's fallback: pasted links read with `instagram_post`, or pasted text and screenshots. |

## When a check fails

Say the failed check's line, with the fallback from the workflow's "Check first", then do the fallback. Never ask the traveller to fix settings.

| Check | What you saw | Say |
|---|---|---|
| C1 | No Outhere tools | "Outhere isn't connected in this chat, so I'll <fallback>." |
| C1 | `UNAUTHORIZED` or a sign-in error | "Outhere needs you to sign in again: open the Outhere connector in your app's settings and reconnect it. Until then I'll <fallback>." |
| C2 | No route | "I can't reach your <site> from this app, so I'll <fallback>. Claude Code, Claude desktop with the Chrome extension or its built-in browser, and the ChatGPT desktop app with its extension or built-in browser can read it directly." |
| C2 | They decline R4 | "Then I won't use a browser on <vendor>'s servers. I'll <fallback>." |
| C2 | The tool errors or the tab does not open | "Your browser didn't respond to me. If the Chrome extension shows as disconnected, reconnect it and tell me; meanwhile I'll <fallback>." |
| C3 | A sign-in page | "Your browser shows the <site> sign-in page. Sign in yourself in that tab and tell me when you're done; I never sign in for you." Wait for their reply, then run C3 again once. |
| C3 | A sign-in page on R2 or R4 | "This browser isn't signed in to <site>. Sign in yourself there, or (R2) import <site>'s cookies from your own browser, ticking only <site>. Or pick another route." Wait for their reply, then run C3 again once. Never sign in or import for them. |
| C3 | They say the account is not theirs | "Then I won't read this account. Switch to yours in that tab and tell me, or I'll <fallback>." |
| C3 | No answer | Read nothing; the question stays open. |
| C4 | No shell, or a version did not print | "I can't run commands here, so I'll <next route in the workflow>." |
| C5 | Not enough room | "That needs about <n> <tool> calls, about US$<x>. Today <a> is left of US$<research_budget_usd> (resets 00:00 UTC), and <tool> has <b> of <limit> left for 30 days (more on <frees_on>). I can do <k> now and the rest after that date, or carry on with <free fallback>." Then wait for their choice. |

## Paid work: ask first

Before more than 10 paid calls, more than US$0.10 in one job, or `check_places` on more than 50 places, run C5, then say "<n> <what>, about US$<x>; that leaves US$<a> today and <b> <tool> lookups for 30 days. Go ahead?" and wait for yes. Smaller paid jobs: say the count and cost in the one-line notice and go. Count a failed paid call as spent (`FAILED_PAID`).

## Where each workflow's steps are

| Workflow | File |
|---|---|
| Saved Instagram collection; Saved RedNote notes | [sources.md](sources.md) |
| Saved TikTok favourites; YouTube videos; Reel frames and speech | [videos.md](videos.md) |
| Research with nothing saved | [research.md](research.md) |
| Create a trip board; Save places; Check places; List places; Update a place; Export the board; Budget; Report a problem | [board.md](board.md) |
| Hotel shortlist; Hotel search; Hotel details; Hotel sellers | [hotels.md](hotels.md) |
| Flight search; Cheapest dates; Explore destinations; Skyscanner sellers | [flights.md](flights.md) |
| Price watch; Reminder; Manage watches and reminders | [reminders.md](reminders.md) |
| Attraction tickets; Activity search; Klook; KKday; Compare activities | [activities.md](activities.md) |
| Share the board; Invite the group; Read the group's answers; Publish options; Votes and the decision | [group.md](group.md) |
| Load the profile; Answer a question; Save a preference; Forget a preference | [profile.md](profile.md) |
| Compare destinations | [compare.md](compare.md) |
| Pre-trip checklist | [checklist.md](checklist.md) |
| Between two places; Rail; eSIM | [transport.md](transport.md) |
| Tiers | [tiers.md](tiers.md) |
| Check a day plan; Route and city split; Group summary | [plan.md](plan.md) |
| Google Maps saved lists; Share the Google Maps lists | [maps-lists.md](maps-lists.md) |

## Workflows: needs, checks, fallback

Prices come out of the traveller's research budget (`get_usage`); free means no paid call.

| Workflow | Needs | Checks | If something is missing |
|---|---|---|---|
| Saved Instagram collection | Browser control and their own Instagram account to list it (free, under a minute). Reads: `instagram_post` (about US$0.003 a post, 150 per 30 days, no screenshots); else the browser (captions about 2 s a post; a full read about 45 s and a screenshot per image) | C2, C3 (Instagram); C1 and C5 for the reads | Post links read with `instagram_post` (C5 first). Without the connector, pasted captions or screenshots; list what was not read |
| Saved RedNote notes | Browser control and their own RedNote account (free). The connector reads public notes (`xhs_note`, US$0.01 a note), not their saves | C2, C3 (RedNote) | Pasted note links read with `xhs_note`; without the connector, pasted text or screenshots. Say what was not read |
| Saved TikTok favourites | Browser control and their own TikTok account to list them (free). Reads: `tiktok_post` (about US$0.002 a video, 100 per 30 days, speech included) | C2, C3 (TikTok); C1 and C5 for the reads | Pasted links read with `tiktok_post`; without the connector, pasted text |
| YouTube videos | One of: a shell (`yt-dlp`, free), browser control ("Show transcript", free), or the connector (`youtube_transcript`, about US$0.0017 a page, 40 per 30 days). No account | C4, else C2, else C1 and C5 | The next route in that order. With none: title, description and chapters only, every video "speech not read" |
| Reel speech and frames | Frames: the connector (`post_frames`, at most US$0.0019, often free), else a shell (`yt-dlp` and `ffmpeg`), or browser control (pause, seek, screenshot, [videos.md](videos.md)). Speech: the connector (`instagram_post` with `transcript_only`, about US$0.0019) | C1 and C5, else C4 or C2 for frames; C1 and C5 for speech | Mark each post "frames not read" or "speech: not read", and say names shown only on screen or said only out loud are missing |
| Research with nothing saved | Web search (free). Better with the connector's paid tools (prices in [research.md](research.md)): `xhs_search` and `xhs_note` for RedNote in Chinese, `instagram_search` and `tiktok_search` to find posts, `reddit_search`, `youtube_transcript`. Without it, browser control and their RedNote account | C1 and C5 for paid searches and reads; C2 and C3 (RedNote) for the browser route | Web search and pasted links only; say which sources were not searched |
| Check places (open or closed, hours) | The connector: `check_places`, about US$0.00023 a place, 1,500 per 30 days | C1; C5 for more than 50 places | Each place's Google Maps page in their browser, read only ([sources.md](sources.md), "Finding the map pin"); else every place stays "not confirmed: status not checked" |
| Hotel vetting | The connector: `search_hotels`, `get_hotel_details`, `compare_hotel_sellers` (free); `hotel_shortlist` (up to US$0.06 a run), `place_reviews` (US$0.00014 a place), Agoda, Trip.com and seller lookups (US$0.003 to 0.008 a hotel). Browser control for Booking.com room tables and reviews; no sign-in | C1, C5 before paid calls; C2 for room tables | Without the connector: Booking.com and Google Hotels in the browser. Without either: links only, every price "not checked" |
| Flights: search and watch | The connector: `search_flights`, `search_dates`, `search_explore` (free, a daily search limit); `search_flights_skyscanner` (US$0.03); `confirm_flight` (US$0.005, a chosen flight's exact fare, bags and rules). Watches: `watch_flight`, `watch_flexible_flight`, emailed to their Outhere sign-in address | C1; C5 for Skyscanner | Google Flights in the browser, read only. Without a browser: the Google Flights link for the route and dates. Alerts: Google Flights' own price tracking, which the traveller turns on |
| Tours and tickets | The connector: `search_activities` (free); `compare_ticket_sellers` for one attraction (up to US$0.16); `search_activities_klook` (US$0.05, plus US$0.06 with a date), `search_activities_kkday` (US$0.012 a product). Or browser control on Klook and KKday (free, no sign-in) | C1 and C5, or C2 | The other route. With neither: links to each platform's search page, every price "not checked" |
| Board and export to Google My Maps | The connector: `create_trip`, `save_places`, `export_trip` (free). The traveller does the My Maps import in their Google account | C1 | `places.json` and the My Maps CSV from [board.md](board.md) |
| Google Maps saved lists, and sharing them | Browser control; their own Google account, which they confirm; about 35 s a place. With the connector, `maps_lists_plan` and `maps_lists_mark` (free) give each batch and keep progress; ChatGPT's read-only custom servers run only the plan. Heavy on their Claude usage ([maps-lists.md](maps-lists.md)) | C2, C3 (Google); C1 for the plan | `export_trip` with `mymaps`, or the CSV from [board.md](board.md). Never another account, never a cloud browser |
| Group link | The connector: `share_trip`, `invite_group`, `publish_options` (free) | C1 | The group summary from [plan.md](plan.md) as text to paste; no link |
| Reminders and price watches | The connector: `add_reminder`, `watch_flight`, `watch_hotel`, `watch_flexible_flight` (free), emailed to their Outhere sign-in address | C1 | `reminders.md` in the trip folder and calendar entries the traveller adds ([reminders.md](reminders.md)); Google Flights' own tracking for flight prices |

## What each surface has

From vendor docs read on 1 Dec 2026 and Outhere's runs ([Evidence](#evidence)). "Untested": documented by the vendor, never run by Outhere.

| Surface | Outhere connector | Control of the traveller's own browser | Shell |
|---|---|---|---|
| Claude Code | Works | Works: Claude in Chrome | Works |
| Claude desktop, Chrome extension connected | Works (1 Dec) | Untested: Claude in Chrome | Not possible |
| Claude desktop, no extension | Works (1 Dec) | Not possible in a chat. Cowork: untested, R2 Claude's built-in browser (Pro, Max, Ultra, Team, Enterprise). Computer use untested | Not possible |
| claude.ai, Chrome extension connected | Untested | Untested: Claude in Chrome | Not possible |
| claude.ai, no extension | Untested | Not possible | Not possible; whether its code sandbox can download media is untested |
| Claude mobile | Untested; Anthropic says remote connectors run on mobile | Not possible | Not possible |
| ChatGPT desktop | Untested: custom connectors; which plans have them is not confirmed | Untested: R1 the ChatGPT browser extension; R2 the app's built-in browser (Work or Codex); R4 the agent's cloud browser | Not possible |
| ChatGPT web | Untested, as above | Untested: ChatGPT Chrome extension; the cloud browser is not the traveller's | Not possible |
| ChatGPT mobile | Untested: OpenAI's docs say to add custom connectors on the web | Not possible; cloud browser only | Not possible |
| Gemini | Untested: custom apps take a connector URL (US, English, 18+) | Untested: Chrome auto browse (AI Pro or Ultra, US; Android in the US and India) | Not possible |
| Grok | Untested: Grok Bot takes connectors | R4 only: cloud computer, untested | Untested: Grok Bot's cloud computer, or commands on the traveller's machine after approval |
| Meta AI / Muse | Untested: Muse runs Outhere's tools (3 Dec 2026); how a traveller adds a connector is unknown (no custom-connector control in Settings → Connectors, 3 Dec 2026) | Works: R3 Instagram linked to Meta (Muse, 4 Dec 2026). Untested: Muse's "Use a browser on another device" (R1-like); R4 Muse's cloud browser | Not possible |
| OpenAI dots | Untested, details unknown | Untested, details unknown | Untested, details unknown |
| Instinct | Not possible: only its fixed connector list | Untested: R4 its own remote browser or computer, details unknown | Untested, details unknown |

## Where each workflow works

**Works** needs a dated run of that workflow on that surface ([Evidence](#evidence)). So far: in Claude Code, Saved Instagram collection and Saved RedNote notes (1 Dec 2026), YouTube videos (1 Dec), Reel speech and frames (26 Nov to 1 Dec), Research with nothing saved (26 to 30 Nov), Hotel vetting (29 Nov to 2 Dec), Tours and tickets (1 Dec), Google Maps saved lists outside the skill (26 to 30 Nov); on Muse, Saved Instagram collection through R3 (4 Dec). A connector run counts once its answer is read (Muse's tool calls on 3 Dec 2026 were not).

Elsewhere the best route is the first in the workflow's Checks order that the surface has (table above). With one, the workflow is **untested** there; with none, **not possible** (take the row's fallback); on OpenAI dots and Instinct, **unknown** (saved collections on Instinct: untested, R4 its computer). Where only the connector reaches, reels get speech only. Google Maps saved lists are never possible in a cloud browser: they need the traveller's own browser ([maps-lists.md](maps-lists.md)).

Untested may still work: run the checks and say "This hasn't been tested in <app> yet; I'll try it and tell you what worked." Never tell the traveller it works there.

## Evidence

Each run behind a Works, and the rule for changing one: `docs/product/surface-evidence.md` in Outhere's repository.
