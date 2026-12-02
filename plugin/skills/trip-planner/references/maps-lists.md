# Google Maps saved lists

Contents:
- Saved lists first, My Maps as the fallback
- Setup, per app
- Never
- Workflow: Google Maps saved lists
- Workflow: Share the Google Maps lists
- Without the connector
- Steps in Google Maps
- The page script
- Pacing and checking
- Time and cost

How to put the trip's places in the traveller's Google Maps saved lists (the **Saved** tab in the Google Maps app), with a sourced note on each place, in the traveller's own signed-in browser. Google has no API for saved lists, so their browser does the clicks the way they would by hand. Outhere's server never touches Google Maps.

The numbers come from one run, one traveller's Taiwan trip (26 to 30 Nov 2026, 1,062 places in 6 lists, Claude Code with Claude in Chrome), done before these steps existed. The steps with `maps_lists_plan` ran twice on 2 Dec 2026: 5 Taipei places by clicks, then 4 more with the page script ("Time and cost"). After both runs, the traveller's other lists kept their place counts.

## Saved lists first, My Maps as the fallback

"Put this in Google Maps" means saved lists. They show in the Maps app on the traveller's phone, offline too, and can be shared by link.

*   **Agent with browser control** (check C2 in [capabilities.md](capabilities.md)): build saved lists. Tell the traveller the time first ("Time and cost").
*   **No browser control here**, or the traveller asks for a file: export for Google My Maps. Call `export_trip` with `format` `mymaps` (a link valid 24 hours, up to 2,000 rows). The traveller opens `https://www.google.com/mymaps`, creates a map, imports the file, picks Latitude and Longitude (or "Address or Query" where those are empty) for the position and Name for the title. No import into My Maps has been run yet, so say the column choice is untested. Without the connector, use the CSV in [board.md](board.md). Then say in one line where saved lists work: "Saved lists need control of your browser: Claude desktop or Claude Code with the Claude in Chrome extension can do it."

## Setup, per app

What the traveller needs, checked against vendor docs on 1 and 2 Dec 2026. Only the first row has a run behind it. Give the traveller the row for their app; never ask them to debug it.

| App | What it needs | Status |
|---|---|---|
| Claude Code, or Claude desktop, with the Claude in Chrome extension | A paid Claude plan; the extension installed in Chrome and connected; Chrome signed into their Google account | Works in Claude Code (Taiwan run, and the two runs of 2 Dec); Claude desktop untested |
| Claude mobile | Cannot drive a browser. It can steer a Claude desktop session on a computer that is on and online | Untested |
| ChatGPT desktop | The ChatGPT Chrome extension, called with @Chrome in Work. The connector's custom-server mode on Pro is read-only: `maps_lists_plan` works, `maps_lists_mark` (a write) does not, so keep progress in the chat ("Without the connector") | Untested |
| Gemini | Task auto browse in desktop Chrome (US, English) | Untested |
| Meta Muse, Grok, OpenAI dots, Instinct | No control of the traveller's own browser documented (cloud browsers only, or unknown) | Not possible or untested: use the My Maps export |

A cloud browser on a vendor's servers is never the traveller's browser: do not sign into Google there.

## Never

*   Use any account other than the one the traveller confirmed. Never sign in, switch accounts or create an account.
*   Read, print or send cookies, tokens, local storage or request headers.
*   Leave anything in the site's storage. Keep the queue in Outhere (`maps_lists_mark`), the trip folder or the chat.
*   Touch a list that is not in this run's plan: the lists `maps_lists_plan` names (prefix plus category), or the ones the traveller agreed to without the connector. Never tick or untick it for a place, never edit a note in it, and never rename, delete, share, unshare or reshare it. The traveller's other lists hold their own places and notes.
*   Click **Save** or **Follow** on someone else's shared list. On 28 Nov that made the traveller's account follow a friend's list, and it had to be undone ("No longer following"). Read a friend's list; never save it.
*   Delete places or lists, or change a planned list's sharing, unless the traveller asked for that exact change.
*   Share anything before the traveller confirmed who gets it ("Workflow: Share the Google Maps lists").
*   Work in parallel tabs. Use one new tab and leave their other tabs alone.
*   Rewrite a note `maps_lists_plan` gave. Type it exactly as given.
*   Carry on past a sign-in page, a "confirm it's you" check, a CAPTCHA, an "unusual traffic" page, a rate-limit message or an error page. Stop, tell the traveller what the page shows, and wait for them. Never retry, slow down to slip past it, reload in a loop or try another route around it.

## Workflow: Google Maps saved lists

### When
The traveller asks to put the trip's places in Google Maps, or to add new places or sources to lists made before. Run it in a fresh session or a helper agent that holds only this workflow: a long conversation re-read on every step is what made the Taiwan run cost 0.43 million tokens a place.

### Check first
C2 (control of their own browser) and C3 (their own Google account), [capabilities.md](capabilities.md). Open `https://www.google.com/maps`, open the avatar menu, read the name and email, and ask "Signed in as <name> (<email>): is that your account?" Go on only after they say yes. C1 for `maps_lists_plan` and `maps_lists_mark`; without the connector, see "Without the connector". Fallback without C2: the My Maps export ("Saved lists first, My Maps as the fallback").

### Inputs
*   `trip_id` of the board. `list_prefix` only before the first list exists (default: the prefix this trip's lists already use, else the trip's name). `only_lists` to work on some lists, `batch_size` up to 50 (default 20).
*   The traveller's yes, in this chat, to the list names and counts `maps_lists_plan` gives, to the time and Claude usage ("Time and cost"), and to Google's terms: "Google has no tool for this, so I'll click through your browser. Google's terms limit automated use of its services, so this runs on your account, at your request."

### Steps
1.  **Plan.** `maps_lists_plan(trip_id=<id>)`. It returns `lists` (one with every place, "<prefix>: all places", plus one per board category, each with `places`, `added`, `verified` and `share_url`) and `batch`: the next places, each with `url` (the Google Maps page; it carries the place id when `check_places` confirmed one), `expect_title` (the title that page must show: Google's own name for a confirmed pin, else the place's name), `lists`, `todo` (per list: `add`, `rewrite_note` when new sources came in, or `verify`) and `note` (`note_by_list` when one list needs a different note). The names in `lists` are the only lists this run may touch.
2.  **Snapshot the traveller's lists, read only.** On the first place's page click **Save**, read every list name in the menu and the place count it shows, and press Escape without ticking anything. If the menu shows no counts, read them from **Saved**, then **Lists**. Keep the names and counts in the chat.
3.  **Create missing lists once**, at the start, by clicks on the first place that needs them ("Create a list" in "Steps in Google Maps").
4.  **Do the batch** in one tab:
    *   `add`, when your browser tool runs JavaScript in the page (Claude in Chrome's `javascript_tool`): the page script, up to 10 places in one `browser_batch` ("The page script"). Other agents' script tools are untested; use the clicks there.
    *   `add` by clicks: open `url` and compare the page title with `expect_title` (case, spacing and the same name in another language aside). If it names another place (a mall, a station, another branch), do not save: record `not_found` with `error` "title mismatch: <the title you saw>" and tell the traveller. On 2 Dec the stored pin for "Taipei 101" opened "Taipei 101 Shopping center". If the title matches, click **Save**, tick each list in `todo` and nothing else, then type `note` into each of those lists' note fields ("Write a note"). One model turn per place or fewer: send each place as one `browser_batch` (open, Save, tick, note, Tab, wait 2 s, screenshot), then chain 2 to 5 places once the layout is known.
    *   `rewrite_note`: the place is already in that list; replace its note with `note` (select all, type), by clicks; the page script never overwrites a note. One edit, then reload and check ("Pacing and checking").
    *   `verify`: nothing to do on the place page; it is checked in step 5.
5.  **Check.** Reload each planned list's page, scroll to the end, read the places and notes, and compare with the batch's notes.
6.  **Mark.** `maps_lists_mark(trip_id=<id>, results=[...])` with one row per place and list: `added` (saved, note typed), `note_verified` (read back after the reload and it matches), `failed` (with `error`) or `not_found` (with `error`). Mark after step 4 and again after step 5, so an interruption loses at most one batch.
7.  **Next.** `maps_lists_plan(trip_id=<id>)` again; it skips what is done. Repeat steps 4 to 6 until `left.places` is 0. A place that failed 3 rounds stops being offered and shows in `not_placed`.
8.  **Snapshot again**, as in step 2, after the last batch.

**Resuming**, after an interruption, a lost browser connection, or in another chat, app or device: run "Check first" again (the same account), then step 1. Never run writes again blindly: Google Maps is the record, not Outhere. On 28 Nov a deleted place came back after a reload, and edits can revert. Reload the lists `maps_lists_plan` says have places, read their "N places" and the notes of the batch you were on, mark anything missing `failed`, and redo only that.

### Limits
Batches of at most 20 places from `maps_lists_plan` (10 per `browser_batch` with the page script). Notes up to 3,800 characters. One tab. A place stops after 3 failed rounds.

### Verify
*   Every planned list's page shows the places and notes `maps_lists_mark` counts as verified; "verified" only for notes read back after a reload.
*   The snapshot of step 8 matches step 2 for every list outside the plan: the same names and the same counts. Any difference is a failure: stop, tell the traveller which list changed and how, and do nothing more in Google Maps until they say what to do.
*   Places in a category list but missing from the main list, and duplicates: fix by clicks, then check again.

### Output
`summary` from the last `maps_lists_mark` as it is, then one line per list, for example:

> Google Maps: 1,048 of 1,062 places in 6 lists; notes verified 1,048; 14 not found (listed below).
> all places 1,048 of 1,048 · food 437 of 437 · sights & activities 232 of 232 · shopping 107 of 107 · nightlife 288 of 288 · fine dining 84 of 84

Then every place not placed, with why, and "Your other lists are unchanged (<n> lists checked)." The traveller sees the same line on their trip page on the Outhere website.

### If it fails
*   Sign-in page, "confirm it's you", CAPTCHA, "unusual traffic", rate limit or an error page: stop ("Never").
*   The page script returns `title_mismatch`, `not_planned`, `save_button`, `list_item` or `note_box`: as "The page script" says.
*   Edits revert: one edit per page load, reload and check; if they keep reverting, stop for a few minutes and tell the traveller.
*   The browser connection drops: "Resuming" above.
*   `maps_lists_mark` refuses a row (`INVALID`: a list the place is not on, a link that is not Google Maps): fix the row as the message says; nothing in that call was written.
*   The snapshot shows a change outside the plan: stop (Verify).

### Cost and time
Free in Outhere; it uses the traveller's Claude plan. Measured on 2 Dec: about 45 s a place by clicks, and about 6 to 8 s a place inside a page-script batch of 4 ("Time and cost").

## Workflow: Share the Google Maps lists

### When
The trip is shared with people (`share_trip`, or `invite_group` members in `get_group_inputs`), or the traveller names people to share with. Offer: "Your group should see the same lists. Share these 6 lists by link with Amy and Ben?"

### Check first
C2 and C3 as in "Workflow: Google Maps saved lists". The lists exist and are in this trip's plan (`maps_lists_plan` names them). C1 to record the links.

### Inputs
*   Which planned lists, and who gets them, confirmed by the traveller.
*   Their yes to what Google's **Send link to view** dialog says: "Anyone with the link can see this list, and your Google Account name and picture. They can also pass the link on. Share it?" No yes, no link.

### Steps
1.  Open the list. Its header says "Private · N places".
2.  Click **Share** in the list header.
3.  Choose **Send link to view** (view only, the default), then confirm creating the link in the dialog that follows. **Invite to edit** only when the traveller asks for it, for the people they name; confirm each name or address before sending.
4.  The dialog shows the link (`https://maps.app.goo.gl/<code>`) in a text box. Read it, then press Escape. The header now says "Shared · N places".
5.  Record the links: `maps_lists_mark(trip_id=<id>, shared=[{"list": "<list name>", "share_url": "<link>"}])`. The trip page on the website shows them.

### Limits
Only lists in this trip's plan. Never share, unshare or reshare any other list. Edit rights only when the traveller asks for exactly that.

### Verify
Open each link in the tab: it shows the right list name and count.

### Output
The links with a short message the traveller can paste into their group chat. Never message anyone yourself.

### If it fails
*   No **Send link to view** in the menu, or a different dialog: take a screenshot, describe it to the traveller, and share nothing until they choose.
*   A link opens another list or the wrong count: do not hand it out; tell the traveller.
*   `maps_lists_mark` refuses `share_url` (`INVALID`: not an `https://` Google Maps link): read the link again from the dialog.

### Cost and time
Free. Not timed on its own: the 2 Dec run created, checked and shared one list within its 304 s.

## Without the connector

*   **Inputs.** `places.json` with `"approved": true` ([board.md](board.md)); each place's `name`, `maps_query`, `lists` and `sources`. Lists: "<trip>: all places" plus one per category. A place goes in the main list and in each of its `lists`. These list names are the plan: the same "Never" rules apply to every other list.
*   **Links.** `https://www.google.com/maps/search/?api=1&query=<maps_query>`, URL-encoded. If a list of results shows, open the one whose name and area match the source, skipping Sponsored ones; if none match, or several do, put the place in "not placed" with the reason ([sources.md](sources.md), "Finding the map pin"). On 2 Dec this search link for 象山 opened the right place directly. Add with the page script ("The page script") when your browser tool runs JavaScript, with the place's name as `EXPECT_TITLE` and the planned list names as `PLANNED_LISTS`.
*   **The note** is the sources' own words, attributed, dated and linked, one block per kind of source:

    ```
    INSTAGRAM (2 posts)
    • @account (2026-05-31, reel 0:18): "if you're looking for the best scallion pancake, we had them from this specific shop"
    ▶ instagram.com/p/XXXX
    • @other (2026-04-02, image 3): "go before 11am"
    ▶ instagram.com/p/YYYY
    ```

    Each line: who, the date, where in the post (timestamp, image number, caption), the quote, then the link. A chain with no branch named says the branch is Google Maps' top result in the trip's city. A place with no source says "not confirmed: no source". New sources for a place already in a list go at the end as `INSTAGRAM UPDATE <date> (1 post)`; never a second pin. Notes stay under 3,800 characters: shorten quotes before you drop a link.
*   **Progress.** Keep `maps_lists.json` in the trip folder (or a running table in the chat): each list's name and link, and per place and list `saved`, `noted` and `checked_at` once a reload showed it. Write it after every batch.

## Steps in Google Maps

Seen on desktop Google Maps in English, 26 to 30 Nov 2026. Labels can change; when the page differs, take a screenshot and describe it to the traveller instead of guessing.

**Open the place.** Open the place's link. Before saving, check that the page's title is that place (`expect_title` with the connector). A name can open something else: the bar 三藩市 ("San Francisco") opened directions from San Francisco to Taipei (27 Nov), and the pin stored for "Taipei 101" opened the mall in the tower (2 Dec).

**Create a list.** On the first place's page click **Save**. The menu lists the traveller's lists and **New list**. Click **New list**, select the default name, type the list name and confirm. That place is saved to the new list.

**Save a place to a list.** Click **Save** (it reads **Saved** and names the list when the place is already in one) and pick the planned list in the menu, nothing else. A ticked list in the menu is one the place is already in: clicking it again unticks it, so never click a ticked list.

**Write a note.**

1.  After saving, the place page shows a note field for each list the place is in, under "Saved in <list>". Use only the planned list's field. On the list's own page, each place has **Add note** (no note yet) or a **Note** field.
2.  Click into the field, select all (Cmd+A on a Mac, Ctrl+A elsewhere), type the whole note, press Tab to leave the field, and wait 2 seconds.
3.  Type with the browser tool's keystrokes, or insert the text as the page script does. On 27 Nov, notes set by assigning the field's value from a script sent no save request, so Maps never stored them. On 2 Dec, notes inserted with `document.execCommand` and `insertText` were all still there after a reload.
4.  Check where the cursor is before typing. On 27 Nov the focus jumped to the Maps search box and the note text landed there.
5.  Google's help says a note holds up to 4,000 characters, and on 27 Nov about 13 notes near that length lost their newest section. Outhere's notes stop at 3,800.

**Open a list.** From **Saved** in the Maps side menu, or the list's link. The list header shows "Private · N places" or "Shared · N places". Scroll the list pane until no more places load.

**Rename a list.** Only a planned list, and only when the traveller asks: open the list, select its title, type the new name and press Enter.

## The page script

The default for `add` when your browser tool can run JavaScript in the page: Claude in Chrome's `javascript_tool`, inside a `browser_batch`. Other agents' equivalents are untested; use the clicks there. On 2 Dec 2026 one `browser_batch` added 4 places to "Outhere test: all places" with their notes. After a reload, all 10 notes in the list were intact.

1.  **The list exists first.** Create a new list once by clicks. The script only picks lists that are already there.
2.  **One `browser_batch` for up to 10 places:** for each place, navigate to its `url`, wait 3 seconds, then run the script once per list in its `todo` that says `add`. Each place takes about 6 to 8 seconds. Two lists on one page load is untested; check it on the list pages after the first batch.
3.  **Fill in the four values as JSON literals** (the note has line breaks and quotes): `LIST_NAME` the full list name, `NOTE` the place's `note` (or its `note_by_list` entry), `EXPECT_TITLE` its `expect_title`, `PLANNED_LISTS` the names in `maps_lists_plan`'s `lists`, as an array.
4.  **Keep the leading `await`.** Without it the tool returns `{}` at once and the next navigation kills the script: the first try added 0 of 4.
5.  **Read each result:**
    *   `done`: saved (`added` true) or already in the list, and the note inserted.
    *   `note_exists`: the list's note box already had text. The script left it alone. If `todo` said `add`, read the box and compare it with `note`; replacing it is `rewrite_note`, by clicks.
    *   `title_mismatch`: the page is not `expect_title`; nothing was clicked. If `title` is the same place under another name (another language), run the script again with that title as `EXPECT_TITLE`. Otherwise record `not_found` with `error` "title mismatch: <title>" and tell the traveller.
    *   `not_planned`: `LIST_NAME` is not in `PLANNED_LISTS`; nothing was clicked. Fix the value from `maps_lists_plan`; never add a list to `PLANNED_LISTS` by hand.
    *   `save_button`, `list_item`, `note_box`: that step was not found, or the note box was not certainly the list's. Take a screenshot, record `failed` with the step, and do that place by clicks.
6.  **After each batch,** open the list page, check the count and the notes, then call `maps_lists_mark` ("Pacing and checking").
7.  **If the browser connection drops mid-batch, do not run the writes again blindly.** Read the state first: the list page's "N places", and each place's note box. Redo only what is missing.

What the script never does, whatever the page shows:

*   It clicks only the Save button and the one menu item whose text lines include `LIST_NAME` exactly, and only when that name is in `PLANNED_LISTS`.
*   It never clicks a menu item whose `aria-checked` is "true": a second click would untick the place from that list.
*   It writes only into the note box of `LIST_NAME`: the `textarea` whose nearest block with a "Saved in" line, within 6 levels up, has exactly one such line and names the list. When that block holds more than one list, or the box is not focused, it writes nothing. It writes only when that box is empty.

`server/tests/test_maps_page_script.py` runs this block against a stub page in Node: with the traveller's own lists ticked and holding notes, they are never clicked, never unticked and their notes never change. What it relies on, as seen on 2 Dec 2026: the Save button is the `button[data-value]` whose value starts with "Save" ("Saved (2)" when the place is in other lists). Each list in the menu is a `[role=menuitemradio]` whose text starts with an icon glyph, so it matches by lines, not by prefix. The note goes in with `document.execCommand` and `insertText`, which Maps saves as it does typing.

```js
await (async (listName, note, expectTitle, plannedLists) => {
  const sleep = ms => new Promise(r => setTimeout(r, ms));
  const waitFor = async (fn, t = 8000) => { const end = Date.now() + t; while (Date.now() < end) { const v = fn(); if (v) return v; await sleep(200); } return null; };
  const lines = e => (e?.innerText || '').split('\n').map(s => s.trim()).filter(Boolean);
  const key = s => (s || '').normalize('NFKC').toLowerCase().replace(/[^\p{L}\p{N}]/gu, '');
  const title = document.querySelector('h1')?.innerText || null;
  if (!plannedLists.includes(listName)) return { ok: false, step: 'not_planned', title };
  if (expectTitle && key(title) !== key(expectTitle)) return { ok: false, step: 'title_mismatch', title };
  const findItem = () => [...document.querySelectorAll('[role=menuitemradio]')].find(e => lines(e).includes(listName));
  const sectionOf = t => { for (let n = t.parentElement, i = 0; n && i < 6; n = n.parentElement, i++) { const saved = lines(n).filter(x => x.startsWith('Saved in')); if (saved.length) return saved.length === 1 ? n : null; } return null; };
  const ownBox = t => { const s = lines(sectionOf(t)); return s.includes(listName) || s.includes('Saved in' + listName) || s.includes('Saved in ' + listName); };
  const findBox = () => [...document.querySelectorAll('textarea')].find(ownBox);
  let added = false;
  if (!findBox()) {
    if (!document.querySelector('[role=menu]')) {
      const save = [...document.querySelectorAll('button[data-value]')].find(b => /^Save/.test(b.dataset.value));
      if (!save) return { ok: false, step: 'save_button', title };
      save.click();
    }
    const item = await waitFor(findItem);
    if (!item) return { ok: false, step: 'list_item', title };
    if (item.getAttribute('aria-checked') !== 'true') { item.click(); added = true; }
  }
  const box = await waitFor(findBox);
  if (!box) return { ok: false, step: 'note_box', title, added };
  if (box.value.trim()) return { ok: true, step: 'note_exists', title, added };
  box.focus();
  if (document.activeElement !== box) return { ok: false, step: 'note_box', title, added };
  document.execCommand('insertText', false, note);
  box.blur();
  await sleep(1500);
  return { ok: true, step: 'done', title, added, note: box.value.slice(0, 40) };
})(LIST_NAME, NOTE, EXPECT_TITLE, PLANNED_LISTS)
```

The 2 Dec run used this script without the `PLANNED_LISTS`, title and one-list-per-block checks; those were added afterwards and have not run on Google Maps yet.

## Pacing and checking

What happened in the Taiwan run:

*   **New places with new notes held.** All 170 notes of the first batch were still there after a reload (26 Nov).
*   **Edits to existing notes did not.** Notes added to 13 existing places were gone after a reload (27 Nov). Edits seemed to stick only once per page load, and at times one list rejected every edit until after a break. Even 15 seconds between edits lost about 1 in 2 (30 Nov).
*   **A third of the work was fixing and checking.** Of 829 browser calls on Maps, 113 (14%) were retries and 166 (20%) were re-checks.

So:

1.  **Batches of at most 20 places**, then check.
2.  **Existing notes (`rewrite_note`): one edit, then reload and check**, then the next. If edits keep reverting, stop for a few minutes and tell the traveller.
3.  **Check after every batch**: missing places, empty notes, missing or cut text. Redo only what failed, reload, and check again.
4.  **Stop a place after 3 failed rounds** (`maps_lists_mark` counts them) and list it for the traveller with what failed. Never loop without end.

The reload-and-check loop fixes edits Maps dropped. It is not a way around a block: a challenge or a rate-limit page still means stop (see "Never").

## Time and cost

The Taiwan run, before the plan tool (`docs/research/2026-12-01-taiwan-cost-per-task.md`), 1,062 places in 6 lists:

| | |
|---|---|
| Time | 10.14 hours of session time, about 35 seconds a place |
| Model responses | 973, about 0.92 a place |
| Tokens | 458.5 million, about 0.43 million a place, because every step re-read a 468,000-token conversation |
| Paid lookups | None; `maps_lists_plan` and `maps_lists_mark` are free |

The first run with `maps_lists_plan` (2 Dec 2026, 5 Taipei places into one list, Claude in Chrome in the traveller's browser):

| | |
|---|---|
| Time | 304 seconds for 5 places, including creating the list, re-checking and sharing it |
| Steady state | About 45 seconds and 3 browser round trips a place. Google Maps gives its page elements new ids on every page load, so each step needs a fresh lookup before the click |
| Notes | 5 of 5 new notes still there after a reload |
| Links | 5 of 5 `query_place_id` links opened the stored pin's page directly, with no results list. One stored pin was the wrong place (Taipei 101's mall), which the title check now catches |

The second run the same day used the page script on 4 more places, with the list already there:

| | |
|---|---|
| Browser round trips | 1 for the batch of 4 (one `browser_batch` of navigate, wait 3 seconds, script, per place), against 3 a place by clicks |
| Time | About 6 to 8 seconds a place inside the batch |
| Notes | 4 of 4 added and noted; all 10 notes in the list intact after a reload |
| Links | The search link with no place id, for 象山, opened the right place directly |
| Other lists | The traveller's other lists kept their place counts afterwards |

Tell the traveller the time before you start, and that it uses their Claude plan. With the page script, about 10 seconds a place is a fair guess once the list exists, so 100 places takes about 20 minutes. Only 4 places have been measured, so say it is a guess. By clicks it is about 45 seconds a place, so 100 places takes about 75 minutes.
