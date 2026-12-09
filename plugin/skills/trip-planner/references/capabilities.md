# What each workflow needs

Contents:
- Before a workflow
- Checks
- When a check fails
- Paid work: ask first
- Where each workflow's steps are
- Workflows: needs, checks, fallback
- What each surface has
- Where each workflow works
- Evidence

## Before a workflow

1.  **Check your own tools, not the app's name.** Look at the tools you have right now: a browser-control tool, a shell or command tool, file access, the Outhere connector's tools. The same app can have different tools for different people (Claude desktop with or without the Chrome extension), so never guess from the app.
2.  Find the workflow's row below and run its checks. Each check is one step.
3.  Tell the traveller in one line what the workflow needs and what you will do if something is missing. For example: "This reads your Instagram collection Tw in your Chrome, signed in as @name. If Chrome isn't connected, paste the post links and I'll read them for about US$0.003 each."
4.  If it cannot run here, say in one line what it needs and where it works, and offer the fallback. For example: "Adding to your Google Maps lists needs control of your browser: Claude Code, or Claude desktop with the Chrome extension, can do it. Here I can export the board to Google My Maps instead."
5.  Never ask the traveller to debug tools, settings or extensions. Ask only for what only they can do: confirm an account is theirs, sign in themselves, connect the extension, paste links.
6.  Open the workflow's own section ([index below](#where-each-workflows-steps-are)). Every section has the same nine parts: When, Check first, Inputs, Steps, Limits, Verify, Output, If it fails, Cost and time. Do them in that order. An error code a section does not name is in [board.md](board.md), "Error codes".
7.  After the one-line notice, start at once. Wait for a yes only where a step says "wait for yes", and for paid work over the threshold in "Paid work: ask first". One yes covers the step it was asked for; do not ask twice for the same thing.
8.  **A Verify check that fails:** never show the result as checked and never repair a value by hand. Show that row marked "not confirmed: <the check that failed>", or leave it out and count it in the Output's line ("2 left out: no booking link"). A whole result that fails Verify: run the step once more; still failing, say what failed and file `report_issue(reporter="agent", kind="tool_error", tool=<tool>, what=<the check that failed>)`.
9.  **Shown numbers:** totals to 2 decimals in their currency (a total under a cent is "under US$0.01"); a price per unit as the tables give it ("about US$0.003 a post"); durations under 90 minutes in minutes, rounded up, longer ones in hours to the half hour. Dates in what you say as "10 Apr 2027"; dates in evidence and records (read dates, source dates, files) as YYYY-MM-DD. Times with their zone ("08:00 UTC", "12:00 JST").
10. **Files:** the working folder (also called the trip folder) is the current directory in Claude Code (or wherever the traveller says); where you cannot write files, show each file in the chat as a code block.

A workflow marked **untested** on the traveller's surface may still work: run its checks and say "This hasn't been tested in <app> yet; I'll try it and tell you what worked." Never tell the traveller it works there.

`get_profile` takes `agent_surface`: `cli` in Claude Code or another terminal, `desktop` in a desktop app, `web` in a browser tab, `mobile` in a phone app; leave it out when your system prompt does not say. `capabilities` lists what you have of `browser`, `shell`, `files`, `computer_use`. `agent_model` is the model you run on, if your system prompt names it; `app_plan` the traveller's plan in your app (`free`, `plus`, `pro`, `max`, `team`, `business`, `enterprise`, `edu`), if you know it; leave them out otherwise.

## Checks

| Check | One step | Passes when |
|---|---|---|
| C1 Connector | Call `get_profile` once per chat; later workflows reuse that answer | It answers. No such tool, or a sign-in error, fails. |
| C2 Browser route | Public pages (no sign-in): open one new tab with any browser you have (R1, R2 or R4 in [Account routes](#account-routes)); no question. A step that needs the traveller's account: list the routes you have and ask which one, as in [Account routes](#account-routes). None fails at once; do not ask the traveller about it | Public pages: the tab opens. Account steps: the traveller picks a route, or you have exactly one and they accept it (R4 always needs their yes), and its tab or connection opens. |
| C3 The traveller's own account on a site | In that tab open the site and read who is signed in: Instagram `https://www.instagram.com/` (profile link in the side bar), RedNote `https://www.rednote.com` (Me), TikTok `https://www.tiktok.com` (Profile), Google `https://www.google.com/maps` (avatar at the top right; its menu shows the email). Ask "Signed in as <name>: is that your account?" | The traveller says yes. A sign-in page, someone else's account, or no answer fails. Never sign in for them. |
| C4 Shell | If you have a shell tool, run `uvx yt-dlp --version` and `ffmpeg -version` | Both print a version. A workflow that needs only `yt-dlp` (YouTube speech) passes when `yt-dlp` prints one. `ffprobe` ships with `ffmpeg`. |
| C5 Paid budget | Call `get_usage` | Today's room, the 30-day room and the tool's allowance cover the count times the price. Tell the traveller the count and cost before you start ([sources.md](sources.md), "Route 3: paid lookups"). |

C5 in numbers: today's room is `research_budget_usd` minus `research_spend_usd` (resets 00:00 UTC); the 30-day room is `research_budget_30d_usd` minus `research_spend_30d_usd` (US$5); a tool's allowance left is `left` in its `allowances_30d` row, or its full allowance ([sources.md](sources.md), table) when it has no row.

## Account routes

Saved posts, saves and lists are behind the traveller's sign-in. These are every way an assistant can reach them, best first. Before the first step that needs an account, list the routes you have, then ask once, naming the site: "To read your Instagram I can use <the routes you have, in this order, each in a few words>. Which one?" With one route, say it and start (R4 still waits for a yes). Use the chosen route for the rest of the chat. With no answer, use none and take the workflow's fallback. Then run C3 on that route.

| Route | What it is | Signed in? | Say in the question | Rules |
|---|---|---|---|---|
| R1 Their own browser | An extension that drives the traveller's everyday browser: Claude in Chrome; the ChatGPT browser extension (Chrome, Edge, Brave, Opera, Vivaldi) | Where they already use the site | "your own Chrome, where you may already be signed in" | If the tool reaches several browsers, ask "Which one is yours?" and use only that one. |
| R2 Your app's built-in browser | A browser inside the app on their computer, with its own profile: Claude desktop's built-in browser (Cowork only); the ChatGPT desktop app's browser (Work or Codex, ⌘⇧B) | Only after they sign in there, or import that site's cookies from their browser | "my built-in browser, which is separate: you'd sign in there or import Instagram's cookies" | Claude imports site by site ("Stay signed in to your sites", "Import cookies"): from Chrome, Edge, Brave, Chromium or Firefox on macOS and Linux, Firefox only on Windows, never Safari. ChatGPT: Settings → Browser in the desktop app. Tell them to import only the sites the workflow needs. |
| R3 Your platform's own link | The assistant's company owns the site or links the traveller's account to it, for example Meta AI or Muse with Instagram | Through the traveller's own linked account | "your Instagram linked to Meta AI" | Works on Muse: on 4 Dec 2026, after the traveller linked Instagram in Meta Accounts Center (Muse offers the link when it is missing), Muse listed a 165-post collection and read 10 posts in about 3 minutes. Unverified elsewhere. Use it only after a check: list the collection names and the account through it, and ask "Signed in as <name>: is that your account?" If it cannot list saved posts, it cannot do the workflow: say so and offer the next route. |
| R4 A browser or computer on your vendor's servers | A cloud browser or remote computer the assistant controls: ChatGPT's agent or Work cloud browser, Muse's cloud browser, Grok Bot's cloud computer, Instinct's computer | Never with their sessions; they would sign in there themselves | "a browser on <vendor>'s servers: you'd sign in to Instagram there yourself, and Instagram may ask you to confirm a new login" | Wait for a yes. Never type their password or codes; they sign in. Read only, as on every route. Never for Google Maps saved lists ([maps-lists.md](maps-lists.md)). |
| No route | Nothing above | | | The workflow's fallback: pasted links read with `instagram_post`, or pasted text and screenshots. |

## When a check fails

Say the line for the check that failed, fill in the workflow's fallback from its "Check first" part, then do the fallback. Never ask the traveller to fix settings.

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
| C3 | No answer | Do not read anything; the question stays open. |
| C4 | No shell, or a version did not print | "I can't run commands here, so I'll <next route in the workflow>." |
| C5 | Not enough room | "That needs about <n> <tool> calls, about US$<x>. Today <a> is left of US$<research_budget_usd> (resets 00:00 UTC), and <tool> has <b> of <limit> left for 30 days (more on <frees_on>). I can do <k> now and the rest after that date, or carry on with <free fallback>." Then wait for their choice. |

## Paid work: ask first

Before more than 10 paid calls, more than US$0.10 in one job, or `check_places` on more than 50 places, run C5, then say "<n> <what>, about US$<x>; that leaves US$<a> today and <b> <tool> lookups for 30 days. Go ahead?" and wait for yes. Smaller paid jobs: say the count and cost in the one-line notice and go. Count a failed paid call as spent (`FAILED_PAID`).

## Where each workflow's steps are

| Workflow | File, section |
|---|---|
| Saved Instagram collection; Saved RedNote notes; Saved TikTok favourites; YouTube videos; Reel frames and speech | [sources.md](sources.md) |
| Research with nothing saved | [research.md](research.md) |
| Create a trip board; Save places; Check places; List places; Update a place; Export the board; Budget; Report a problem | [board.md](board.md) |
| Hotel shortlist; Hotel search; Hotel details; Hotel sellers | [hotels.md](hotels.md) |
| Flight search; Cheapest dates; Explore destinations; Skyscanner sellers | [flights.md](flights.md) |
| Price watch; Reminder; Manage watches and reminders | [reminders.md](reminders.md) |
| Activity search; Klook; KKday; Compare activities | [activities.md](activities.md) |
| Share the board; Invite the group; Read the group's answers; Publish options; Votes and the decision | [group.md](group.md) |
| Load the profile; Answer a question; Save a preference; Forget a preference | [profile.md](profile.md) |
| Compare destinations | [compare.md](compare.md) |
| Pre-trip checklist | [checklist.md](checklist.md) |
| Between two places; Rail; eSIM | [transport.md](transport.md) |
| Tiers | [tiers.md](tiers.md) |
| Check a day plan; Route and city split; Group summary | [plan.md](plan.md) |
| Google Maps saved lists; Share the Google Maps lists | [maps-lists.md](maps-lists.md) |

Each section's heading is "Workflow: <name>".

## Workflows: needs, checks, fallback

Prices are what Outhere charges the traveller's research budget (a daily and a 30-day limit, plus a 30-day allowance per tool); `get_usage` shows all three. Free means no paid call.

| Workflow | Needs | Checks | If something is missing |
|---|---|---|---|
| Saved Instagram collection | Browser control and the traveller's own Instagram account to list it (free, under a minute). With the connector each post is read by `instagram_post` (about US$0.003, 200 per 30 days, no screenshots); without it, in the browser (a caption pass about 2 s a post, a full read about 45 s a post and a screenshot per image) | C2, C3 (Instagram); C1 and C5 for the reads | Ask for the post links and read them with `instagram_post` (about US$0.0029 a post, 200 per 30 days; C5 first). Without the connector, ask for pasted captions or screenshots and list what was not read |
| Saved RedNote notes | Browser control; the traveller's own RedNote account. Free | C2, C3 (RedNote) | Pasted note text or screenshots. The connector has no RedNote reader: say what was not read |
| Saved TikTok favourites | Browser control and the traveller's own TikTok account to list them (free). With the connector each video is read by `tiktok_post` (about US$0.002, 200 per 30 days, speech included) | C2, C3 (TikTok); C1 and C5 for the reads | Pasted links read with `tiktok_post`; without the connector, pasted text |
| YouTube videos | One of: a shell (`yt-dlp`, free), browser control (the video's "Show transcript", free), or the connector (`youtube_transcript`, about US$0.0017 a page, 80 per 30 days). No account | C4, else C2, else C1 and C5 | Next route in that order. With none: title, description and chapters only, and every video marked "speech not read" |
| Reel speech and frames | Frames: the connector (`post_frames`, at most US$0.0019, often free), else a shell (`yt-dlp` and `ffmpeg`), or browser control (pause, seek, screenshot, as in [sources.md](sources.md)). Speech: the connector (`instagram_post` with `transcript_only`, about US$0.0019) | C1 and C5, else C4 or C2 for frames; C1 and C5 for speech | Mark each post "frames not read" or "speech: not read", and tell the traveller that names shown only on screen or said only out loud are missing |
| Research with nothing saved | Web search (free). Better with browser control and the traveller's RedNote account for native-language search, and the connector (`reddit_search`, about US$0.001; `youtube_transcript`) | C2 and C3 (RedNote) if used; C1 and C5 for paid reads | Web search and pasted links only, and say which sources were not searched |
| Check places (open or closed, hours) | The connector: `check_places`, about US$0.00023 a place, 1,500 per 30 days | C1; C5 for more than 50 places | Read each place's Google Maps page in the traveller's browser (read only, [sources.md](sources.md), "Finding the map pin"). Otherwise every place stays "not confirmed: status not checked" |
| Hotel vetting | The connector: `search_hotels`, `get_hotel_details`, `compare_hotel_sellers` (free); `hotel_shortlist` (up to US$0.06 a run), `place_reviews` (US$0.00014 a place), Agoda, Trip.com and seller lookups (US$0.003 to 0.008 a hotel). Browser control for Booking.com room tables and reviews; no sign-in needed | C1, C5 before paid calls; C2 for room tables | Without the connector: Booking.com and Google Hotels in the browser. Without either: links only, every price "not checked" |
| Flights: search and watch | The connector: `search_flights`, `search_dates`, `search_explore` (free, a daily search limit); `search_flights_skyscanner` (US$0.03); `confirm_flight` (US$0.005: a chosen itinerary's exact fare, bags and rules from Duffel). Watches: `watch_flight`, `watch_flexible_flight`, emailed to the traveller's Outhere sign-in address | C1; C5 for Skyscanner | Google Flights in the browser, read only. Without a browser: the Google Flights link for the route and dates. For alerts, offer Google Flights' own price tracking, which the traveller turns on in their Google account |
| Tours and tickets | The connector: `search_activities` (free); `search_activities_klook` (US$0.05, plus US$0.06 with a date), `search_activities_kkday` (US$0.012 a product). Or browser control on Klook and KKday (free, no sign-in) | C1 and C5, or C2 | The other route. With neither: links to each platform's search page, every price "not checked" |
| Board and export to Google My Maps | The connector: `create_trip`, `save_places`, `export_trip` (free). The import into My Maps is the traveller's own step, in their Google account | C1 | Without the connector: `places.json` and the My Maps CSV from [board.md](board.md) |
| Google Maps saved lists, and sharing them | Browser control; the traveller's own Google account, which they confirm; time (about 35 s a place). The default when they want their places in Google Maps. With the connector, `maps_lists_plan` and `maps_lists_mark` (free) give each batch and keep progress; ChatGPT's read-only custom servers run only the plan. Heavy on the traveller's Claude usage ([maps-lists.md](maps-lists.md)) | C2, C3 (Google); C1 for the plan | `export_trip` with `mymaps`, or the CSV from [board.md](board.md). Never another account, and never a cloud browser |
| Group link | The connector: `share_trip`, `invite_group`, `publish_options` (free). The traveller pastes the message into their group chat | C1 | The group summary from [plan.md](plan.md) as text to paste; no link |
| Reminders and price watches | The connector: `add_reminder`, `watch_flight`, `watch_hotel`, `watch_flexible_flight` (free), emailed to the traveller's Outhere sign-in address | C1 | `reminders.md` in the trip folder and calendar entries the traveller adds ([reminders.md](reminders.md)); Google Flights' own tracking for flight prices |

## What each surface has

From vendor docs read on 1 Dec 2026 and Outhere's own runs ([Evidence](#evidence)). "Untested" means the vendor documents it and nobody at Outhere has run it.

| Surface | Outhere connector | Control of the traveller's own browser | Shell |
|---|---|---|---|
| Claude Code | Works | Works: Claude in Chrome | Works |
| Claude desktop, Chrome extension connected | Works: added and called, 1 Dec | Untested: Claude in Chrome | Not possible |
| Claude desktop, no extension | Works: added and called, 1 Dec | Not possible in a chat. In Cowork: untested, Claude's built-in browser (Pro, Max, Ultra, Team, Enterprise; separate from the traveller's browser, signed in to a site only after they sign in there or import its cookies). Computer use untested | Not possible |
| claude.ai, Chrome extension connected | Untested | Untested: Claude in Chrome | Not possible |
| claude.ai, no extension | Untested | Not possible | Not possible; whether its code sandbox can download media is untested |
| Claude mobile | Untested; Anthropic says remote connectors run on mobile | Not possible | Not possible |
| ChatGPT desktop | Untested: custom connectors; which plans have them is not confirmed | Untested: R1 the ChatGPT browser extension; R2 the app's built-in browser (own profile, Work or Codex); R4 the agent's cloud browser | Not possible |
| ChatGPT web | Untested, as above | Untested: ChatGPT Chrome extension; the cloud browser is not the traveller's | Not possible |
| ChatGPT mobile | Untested: OpenAI's docs say to add custom connectors on the web | Not possible; cloud browser only | Not possible |
| Gemini | Untested: custom apps take a connector URL (US, English, 18+) | Untested: Chrome auto browse (AI Pro or Ultra, US; Android in the US and India) | Not possible |
| Grok | Untested: Grok Bot takes connectors | R4 only: cloud computer, untested | Untested: Grok Bot's cloud computer, or commands on the traveller's machine after approval |
| Meta AI / Muse | Untested. Muse runs Outhere's tools: on 3 Dec 2026 a team account's Muse called `search_flights`, `hotel_shortlist`, `search_hotels` and `check_places` ([Evidence](#evidence)). How a traveller adds a connector is unknown: muse.ai Settings → Connectors had no custom-connector control on 3 Dec 2026 | Works: R3 Instagram linked to Meta (Muse, 4 Dec 2026). Untested: Muse's "Use a browser on another device" (R1-like); R4 Muse's cloud browser | Not possible |
| OpenAI dots | Untested, details unknown | Untested, details unknown | Untested, details unknown |
| Instinct | Not possible: no custom connectors, only its fixed list (Gmail, Calendar, Sheets, Notion, Slack…) | Untested: R4 its own remote browser or computer, details unknown | Untested, details unknown |

## Where each workflow works

Each cell is the best route there. **Works**: a dated run ([Evidence](#evidence)). **Untested: X**: route X exists there per the table above; nobody has run the workflow. **Not possible: X**: X is missing there; take the row's fallback from "Workflows" above. **Unknown**: details of the product unknown, untested.

Short names: CC Claude Code; Desk+ext and Desk: Claude desktop with and without the Chrome extension; Web+ext and Web: claude.ai with and without it; Mob: Claude mobile; GPT-D, GPT-W, GPT-M: ChatGPT desktop, web and mobile; Gem: Gemini; Meta: Meta AI and Muse.

| Workflow | CC | Desk+ext | Desk | Web+ext | Web | Mob | GPT-D | GPT-W | GPT-M | Gem | Grok | Meta | dots | Instinct |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Saved Instagram collection | Works (1 Dec) | Untested: browser | Untested: Cowork's browser | Untested: browser | Not possible: browser | Not possible: browser | Untested: browser | Untested: browser | Untested: cloud browser | Untested: browser | Untested: cloud browser | Untested: R3 linked account or R4 cloud browser | Unknown | Untested: R4 its computer |
| Saved RedNote notes | Works (1 Dec) | Untested: browser | Untested: Cowork's browser | Untested: browser | Not possible: browser | Not possible: browser | Untested: browser | Untested: browser | Untested: cloud browser | Untested: browser | Untested: cloud browser | Untested: R3 linked account or R4 cloud browser | Unknown | Untested: R4 its computer |
| Saved TikTok favourites | Untested: browser | Untested: browser | Untested: Cowork's browser | Untested: browser | Not possible: browser | Not possible: browser | Untested: browser | Untested: browser | Untested: cloud browser | Untested: browser | Untested: cloud browser | Untested: R3 linked account or R4 cloud browser | Unknown | Untested: R4 its computer |
| YouTube videos | Works (1 Dec) | Untested: browser | Untested: connector | Untested: browser | Untested: connector | Untested: connector | Untested: browser | Untested: browser | Untested: connector | Untested: browser | Untested: shell | Untested: cloud browser | Unknown | Unknown |
| Reel speech and frames | Works (26 Nov to 1 Dec) | Untested: browser | Untested: speech only | Untested: browser | Untested: speech only | Untested: speech only | Untested: browser | Untested: browser | Untested: speech only | Untested: browser | Untested: shell | Untested: cloud browser | Unknown | Unknown |
| Research with nothing saved | Works (26 to 30 Nov) | Untested | Untested | Untested | Untested | Untested | Untested | Untested | Untested | Untested | Untested | Untested | Unknown | Unknown |
| Check places | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector or cloud browser | Unknown | Unknown |
| Hotel vetting | Works (29 Nov to 2 Dec) | Untested | Untested: connector | Untested | Untested: connector | Untested: connector | Untested | Untested | Untested: connector | Untested | Untested: connector | Untested: connector or cloud browser | Unknown | Unknown |
| Flights: search and watch | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector or cloud browser | Unknown | Unknown |
| Tours and tickets | Works (1 Dec) | Untested | Untested: connector | Untested | Untested: connector | Untested: connector | Untested | Untested | Untested: connector | Untested | Untested: connector | Untested: connector or cloud browser | Unknown | Unknown |
| Board and export to My Maps | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Unknown | Unknown |
| Google Maps saved lists | Works outside the skill (26 to 30 Nov) | Untested: browser | Untested: Cowork's browser | Untested: browser | Not possible: browser | Not possible: browser | Untested: browser | Untested: browser | Not possible: cloud browser only | Untested: browser | Not possible: cloud browser only | Not possible: cloud browser only | Unknown | Unknown |
| Group link | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Unknown | Unknown |
| Reminders and price watches | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Untested: connector | Unknown | Unknown |

Meta's connector cells are "untested": a team account's Muse called the tools on 3 Dec 2026, but nobody has checked the answer it gave; they become "Works" after a dated run whose answer is read. Google Maps saved lists are "not possible" in a cloud browser by rule: they need the traveller's own browser ([maps-lists.md](maps-lists.md)).

## Evidence

Every "Works" above, with its record in Outhere's repository:

*   **Instagram collection, 1 Dec 2026:** 162 posts listed, 10 read, Claude Code with Claude in Chrome (`docs/research/2026-12-01-coverage-matrix.md`).
*   **RedNote, 1 Dec 2026:** a real account's saves and notes read (`references/sources.md`, coverage matrix).
*   **YouTube, 1 Dec 2026:** `yt-dlp`, 937 timed lines for an 18-minute video (coverage matrix).
*   **Reel frames and speech:** `ffmpeg` frames in the Taiwan run, 26 to 30 Nov 2026; browser frame sampling and a paid transcript, 1 Dec 2026 (`docs/research/2026-12-01-taiwan-cost-per-task.md`, coverage matrix).
*   **Research and hotel vetting, 26 to 30 Nov 2026:** the Taiwan run in Claude Code (`docs/research/2026-12-01-user-journeys.md`); `hotel_shortlist` through Claude Code on 2 Dec 2026 (`docs/research/2026-12-02-complex-scenarios.md`).
*   **Klook and KKday in the browser, 1 Dec 2026** (`docs/research/2026-12-01-klook-kkday-browser-test.md`).
*   **Google Maps saved lists, 26 to 30 Nov 2026:** 1,062 places in 6 lists in the Taiwan run, before this skill had the steps (cost per task file).
*   **Connector on Claude desktop, 1 Dec 2026:** added and called by a traveller (user journeys, Surfaces).
*   **Muse connected, 2 and 3 Dec 2026:** three sign-in registrations named "Muse" from `https://agent.meta.ai/api/hatch/oauth/callback` on 2 Dec; on 3 Dec a team account's Muse planned HKG to Harbin with `search_flights`, `hotel_shortlist`, `search_hotels`, `get_hotel_details` and `check_places` (Outhere's call log). Its answer was not read, so Meta stays "untested" (`docs/research/2026-12-03-agent-comparison/README.md`).
*   **Connector tools at the API, 2 Dec 2026:** about 200 calls against production by a test script, not through any assistant (complex scenarios). They count as "untested" on every surface.
*   **Muse with Instagram linked, 4 Dec 2026:** collection "Tw" listed (165 posts) and 10 posts read in about 3 minutes over WhatsApp; without the link Muse said Instagram wasn't connected and offered "Connect Instagram" (`docs/research/2026-12-04-saved-collection-test/`).
*   **Claude's built-in browser, read 4 Dec 2026:** Cowork only; Preferred browser under Settings > Cowork; cookie import site by site from Chrome, Edge, Brave, Chromium or Firefox on macOS and Linux, Firefox only on Windows, never Safari; owners can turn import off ([Anthropic help](https://support.claude.com/en/articles/16607400-use-the-built-in-browser-in-claude-cowork)).
*   **ChatGPT desktop browser, read 4 Dec 2026:** the built-in browser keeps its own cookies and sign-ins and opens from a Work or Codex chat; the ChatGPT browser extension uses the traveller's existing Chrome, Edge, Brave, Opera or Vivaldi session ([OpenAI help](https://help.openai.com/en/articles/20001277-using-the-built-in-browser-in-the-chatgpt-desktop-app), [Codex browser docs](https://developers.openai.com/codex/app/browser)).
*   **Vendor capabilities:** `docs/research/2026-12-01-agent-ecosystem-browser-control.md`, from vendor docs read on 1 Dec 2026.

Change a cell only with a dated run, and add the run here.

For Outhere's operators: every variable behind these cells (AI app, surface, model, plan, write approvals, market, data sources, limits) with how it is measured and logged is in the repository's `docs/product/experience-variables.md`.
