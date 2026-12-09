# Google Maps saved lists

How to put the trip's places in the traveller's Google Maps saved lists (the **Saved** tab of the Maps app), each with a sourced note, in their own signed-in browser. Google has no API for saved lists, so their browser does the clicks they would do by hand. Outhere's server never touches Google Maps.

Evidence: a Taiwan run (26 to 30 Nov 2026, 1,062 places, Claude Code with Claude in Chrome) before these steps, and two `maps_lists_plan` runs on 2 Dec 2026 (5 places by clicks, 4 by script) that left the traveller's other lists' counts unchanged.

## Saved lists first, My Maps as the fallback

"Put this in Google Maps" means saved lists: they show in the traveller's Maps app, offline too, and can be shared by link.

* **Browser control** (C2 in [capabilities.md](capabilities.md)): build saved lists. Say the time first ("Time and cost").
* **No browser control**, or they ask for a file: the My Maps export, [board.md](board.md), "Workflow: Export the board" (the CSV there without the connector). Then say: "Saved lists need control of your browser: Claude desktop or Claude Code with the Claude in Chrome extension can do it."

## Setup, per app

From vendor docs, 1 and 2 Dec 2026; tested surfaces: [capabilities.md](capabilities.md), "Where each workflow works". Give the traveller the line for their app; never ask them to debug it.

* Claude Code or Claude desktop with Claude in Chrome: a paid Claude plan, the extension installed and connected, Chrome signed into their Google account. Works in Claude Code; Claude desktop untested.
* Claude mobile: cannot drive a browser; it can steer a Claude desktop session on a computer that is on and online.
* ChatGPT desktop: the ChatGPT Chrome extension (@Chrome in Work). Its custom-server mode on Pro is read-only: `maps_lists_plan` works, `maps_lists_mark` does not, so keep progress in the chat ("Without the connector").
* Gemini: auto browse in desktop Chrome (US, English).
* Meta Muse, Grok, OpenAI dots, Instinct: no control of the traveller's own browser documented; use the My Maps export.

A cloud browser on a vendor's servers is never the traveller's browser: do not sign into Google there.

## Never

* Use any account but the one the traveller confirmed. Never sign in, switch accounts or create one.
* Read, print or send cookies, tokens, local storage or request headers.
* Leave anything in the site's storage. The queue lives in Outhere (`maps_lists_mark`), the trip folder or the chat.
* Touch a list outside this run's plan (the lists `maps_lists_plan` names, or those the traveller agreed to without the connector): never tick or untick it, edit its notes, rename, delete, share, unshare or reshare it.
* Click **Save** or **Follow** on someone else's shared list. Read it; never save it (on 28 Nov that made them follow a friend's list).
* Delete places or lists, or change a planned list's sharing, unless the traveller asked for that exact change.
* Share before the traveller confirmed who gets it.
* Work in parallel tabs. Use one new tab; leave their other tabs alone.
* Rewrite a note `maps_lists_plan` gave. Type it exactly.
* Carry on past a sign-in page, a "confirm it's you" check, a CAPTCHA, an "unusual traffic" page, a rate-limit message or an error page. Stop, tell the traveller what it shows, and wait. Never retry, slow down to slip past, reload in a loop or route around it.

## Workflow: Google Maps saved lists
### When
The traveller asks to put the trip's places in Google Maps, or to add new places or sources to lists made before. Run it in a fresh session or a helper agent holding only this workflow: re-reading a long conversation on every step made the Taiwan run cost 0.43 million tokens a place.
### Check first
C2 (their own browser) and C3 (their own Google account), [capabilities.md](capabilities.md): open `https://www.google.com/maps`, read the name and email in the avatar menu, ask "Signed in as <name> (<email>): is that your account?" and go on only after yes. C1 for `maps_lists_plan` and `maps_lists_mark`; without it, "Without the connector". Fallback without C2: the My Maps export.
### Inputs
* `trip_id`. `list_prefix` only before the first list exists (default: the prefix the trip's lists use, else the trip's name). `only_lists` for some lists; `batch_size` up to 50 (default 20).
* The traveller's yes, in this chat, to the list names and counts `maps_lists_plan` gives, to the time and Claude usage ("Time and cost"), and to Google's terms: "Google has no tool for this, so I'll click through your browser. Google's terms limit automated use of its services, so this runs on your account, at your request."
### Steps
1. **Plan.** `maps_lists_plan(trip_id=<id>)` gives `lists` (each with `places`, `added`, `verified`, `share_url`) and `batch`: each place's `url`, `expect_title`, `lists`, `todo` per list (`add`, `rewrite_note`, `verify`) and `note` (or `note_by_list`). Those lists are the only ones this run may touch.
2. **Snapshot, read only.** On the first place's page click **Save**, read every list name and its place count in the menu, press Escape without ticking. No counts there: read them from **Saved**, then **Lists**. Keep them in the chat.
3. **Create missing lists** once, at the start, by clicks ("Steps in Google Maps").
4. **The batch**, in one tab:
    * `add` with a page-script tool (Claude in Chrome's `javascript_tool`): "The page script", up to 10 places per `browser_batch`. Other agents' script tools are untested; use clicks there.
    * `add` by clicks: open `url`; the title must be `expect_title` (case, spacing and the same name in another language aside). Another place (a mall, a station, a branch): do not save; record `not_found` with `error` "title mismatch: <title seen>" and tell the traveller. A match: **Save**, tick each `todo` list and nothing else, type `note` into each of those lists' note fields. One `browser_batch` per place (open, Save, tick, note, Tab, wait 2 s, screenshot); chain 2 to 5 places once the layout is known.
    * `rewrite_note`: by clicks, select all in that list's note and type `note`; the script never overwrites a note. One edit, then reload and check.
    * `verify`: checked in step 5.
5. **Check.** Reload each planned list's page, scroll to the end, and compare places and notes with the batch: missing places, empty notes, missing or cut text. Redo only what failed, reload, check again.
6. **Mark.** `maps_lists_mark(trip_id=<id>, results=[...])`, a row per place and list: `added`, `note_verified` (read back after a reload), `failed` or `not_found` (both with `error`). Mark after step 4 and again after step 5, so an interruption loses at most one batch.
7. **Next.** `maps_lists_plan(trip_id=<id>)` skips what is done. Repeat 4 to 6 until `left.places` is 0. A place that failed 3 rounds stops being offered and shows in `not_placed`; list it for the traveller with what failed.
8. **Snapshot again**, as in step 2.
### Limits
Batches of at most 20 places (10 per `browser_batch` by script); notes up to 3,800 characters; one tab; 3 failed rounds a place, never an endless loop.
### Verify
* Each planned list's page shows the places and notes `maps_lists_mark` counts as verified; "verified" only for notes read back after a reload.
* Step 8 matches step 2 for every list outside the plan: same names, same counts. Any difference: stop, tell the traveller which list changed and how, and do nothing more in Google Maps until they say.
* A place in a category list but missing from the main list, or a duplicate: fix by clicks, check again.
### Output
The last `maps_lists_mark` `summary` as it is, then a line per list, for example:

> all places 1,048 of 1,048 · food 437 of 437 · sights & activities 232 of 232 · shopping 107 of 107 · nightlife 288 of 288 · fine dining 84 of 84

Then every place not placed, with why, and "Your other lists are unchanged (<n> lists checked)." Their trip page on the Outhere website shows the same line.
### If it fails
* A sign-in, "confirm it's you", CAPTCHA, "unusual traffic", rate-limit or error page: stop ("Never").
* A page-script result other than `done`: "The page script".
* Edits revert (27 Nov: 13 edited notes gone after a reload; 15 s apart still lost 1 in 2): one edit
 per page load, reload, check; still reverting, stop for a few minutes and tell the traveller. Reload-and-check fixes dropped edits; it is never a way around a block.
* Interrupted (lost browser, another chat, app or device): "Check first" again (same account), then step 1. Never rerun writes blindly: Google Maps is the record, not Outhere (on 28 Nov a deleted place came back after a reload). Reload the lists that have places, read their "N places" and the current batch's notes, mark what is missing `failed`, redo only that.
* `maps_lists_mark` refuses a row (`INVALID`: a list the place is not on, a non-Google-Maps link): fix it as the message says; nothing in that call was written.
* A list outside the plan changed: stop (Verify).
### Cost and time
Free in Outhere; it uses the traveller's Claude plan. Measured 2 Dec: about 45 s a place by clicks, 6 to 8 s a place in a page-script batch of 4.

## Workflow: Share the Google Maps lists
### When
The trip is shared (`share_trip`, or `invite_group` members in `get_group_inputs`), or the traveller names people to share with. Offer: "Your group should see the same lists. Share these 6 lists by link with Amy and Ben?"
### Check first
C2 and C3 as in "Workflow: Google Maps saved lists"; the lists exist and `maps_lists_plan` names them. C1 to record the links.
### Inputs
* Which planned lists, and who gets them, confirmed by the traveller.
* Their yes to what Google's **Send link to view** dialog says: "Anyone with the link can see this list, and your Google Account name and picture. They can also pass the link on. Share it?" No yes, no link.
### Steps
1. Open the list; its header says "Private · N places".
2. Click **Share** in the header.
3. **Send link to view** (view only, the default), then confirm creating the link. **Invite to edit** only when the traveller asks, for the people they name; confirm each name or address before sending.
4. Read the link (`https://maps.app.goo.gl/<code>`) from the dialog's text box, press Escape. The header now says "Shared · N places".
5. `maps_lists_mark(trip_id=<id>, shared=[{"list": "<list name>", "share_url": "<link>"}])`; the trip page shows them.
### Limits
Only lists in this trip's plan; never share, unshare or reshare another. Edit rights only on an explicit ask.
### Verify
Each link, opened in the tab, shows the right list name and count.
### Output
The links with a short message to paste into their group chat. Never message anyone yourself.
### If it fails
* No **Send link to view**, or a different dialog: screenshot, describe it, share nothing until they choose.
* A link opens another list or the wrong count: do not hand it out; tell the traveller.
* `maps_lists_mark` refuses `share_url` (`INVALID`: not an `https://` Google Maps link): read it again from the dialog.
### Cost and time
Free. Not timed alone: the 2 Dec run created, checked and shared one list within its 304 s.

## Without the connector

* **Inputs.** `places.json` with `"approved": true` ([board.md](board.md)): each place's `name`, `maps_query`, `lists`, `sources`. Lists: "<trip>: all places" plus one per category; a place goes in the main list and each of its `lists`. These names are the plan; "Never" covers every other list.
* **Links.** `https://www.google.com/maps/search/?api=1&query=<maps_query, URL-encoded>`. A results list: open the one whose name and area match the source, skipping Sponsored; none or several: "not placed" with the reason ([sources.md](sources.md), "Finding the map pin"). With a page-script tool, use the script with the place's name as `EXPECT_TITLE` and the planned names as `PLANNED_LISTS`.
* **The note** is the sources' own words, attributed, dated and linked, a block per kind of source:

    ```
    INSTAGRAM (2 posts)
    • @account (2026-05-31, reel 0:18): "the best scallion pancake"
    ▶ instagram.com/p/XXXX
    • @other (2026-04-02, image 3): "go before 11am"
    ▶ instagram.com/p/YYYY
    ```

    Each line: who, the date, where in the post (timestamp, image number, caption), the quote, the link. A chain with no branch named says the branch is Google Maps' top result in the trip's city. No source: "not confirmed: no source". New sources for a place already in a list go at the end as `INSTAGRAM UPDATE <date> (1 post)`, never a second pin. Under 3,800 characters: shorten quotes before dropping a link.
* **Progress.** `maps_lists.json` in the trip folder (or a table in the chat): each list's name and link, and per place and list `saved`, `noted` and `checked_at` once a reload showed it. Write it after every batch.

## Steps in Google Maps

Seen on desktop Google Maps in English, 26 to 30 Nov 2026. When the page differs, screenshot it and describe it to the traveller instead of guessing.

**Open the place** by its link and check the title is that place (`expect_title` with the connector) before saving: the bar 三藩市 ("San Francisco") opened directions to Taipei.

**Create a list.** On the first place's page click **Save**, then **New list**, replace the default name with the list name and confirm. That place is saved to it.

**Save to a list.** Click **Save** (it reads **Saved** and names the list when the place is in one) and pick only the planned list. A ticked list is one the place is in: clicking it unticks it, so never click a ticked list.

**Write a note.**

1. After saving, the place page shows a note field per list, under "Saved in <list>". Use only the planned list's. On the list's own page each place has **Add note** or a **Note** field.
2. Click in, select all (Cmd+A on a Mac, Ctrl+A elsewhere), type the whole note, press Tab, wait 2 s.
3. Type with the browser tool's keystrokes, or insert as the page script does. Setting the field's value from a script sent no save request (27 Nov); `document.execCommand` with `insertText` held after a reload (2 Dec).
4. Check where the cursor is first: on 27 Nov a note landed in the Maps search box.
5. Google allows 4,000 characters, but about 13 notes near that lost their newest section; Outhere's stop at 3,800.

**Open a list** from **Saved** in the side menu or its link. The header shows "Private · N places" or "Shared · N places". Scroll the pane until no more places load.

**Rename a list** only if planned and asked: open it, select the title, type the name, press Enter.

## The page script

The default for `add` when your browser tool runs JavaScript in the page: Claude in Chrome's `javascript_tool` in a `browser_batch`. On 2 Dec it added 4 places with notes; all notes in the list held after a reload.

1. **The list exists first** (created by clicks); the script only picks existing lists.
2. **One `browser_batch`, up to 10 places:** per place, navigate to `url`, wait 3 s, run the script once per `add` list in its `todo`. Two lists on one page load is untested: check the list pages after the first batch.
3. **Fill in four JSON literals** (notes have line breaks and quotes): `LIST_NAME` the full list name, `NOTE` its `note` (or `note_by_list` entry), `EXPECT_TITLE` its `expect_title`, `PLANNED_LISTS` the `lists` names from `maps_lists_plan`, as an array.
4. **Keep the leading `await`.** Without it the tool returns `{}` at once and the next navigation kills the script (the first try added 0 of 4).
5. **Each result:**
    * `done`: saved (`added` true) or already in the list, note inserted.
    * `note_exists`: the box had text, left alone. If `todo` said `add`, compare it with `note`; replacing it is `rewrite_note`, by clicks.
    * `title_mismatch`: nothing clicked. The same place under another name (another language): rerun with that `title` as `EXPECT_TITLE`. Otherwise `not_found` with `error` "title mismatch: <title>", and tell the traveller.
    * `not_planned`: `LIST_NAME` is not in `PLANNED_LISTS`; nothing clicked. Fix it from `maps_lists_plan`; never add a list to `PLANNED_LISTS` by hand.
    * `save_button`, `list_item`, `note_box`: that step was not found, or the box was not surely the list's. Screenshot, record `failed` with the step, do that place by clicks.
6. **After each batch,** check the list page's count and notes, then `maps_lists_mark`.
7. **Connection dropped mid-batch:** read the list's "N places" and each note box first; redo only what is missing.

It clicks only Save and the one menu item whose lines include `LIST_NAME` exactly, only when that name is in `PLANNED_LISTS`, and never an item with `aria-checked` "true" (that would untick it). It writes only into an empty, focused `textarea` whose nearest block with a "Saved in" line (6 levels up) has exactly one such line, naming the list. `server/tests/test_maps_page_script.py` runs it against a stub page in Node.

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

The `PLANNED_LISTS`, title and one-list-per-block checks were added after the 2 Dec run and have not run on Google Maps yet.

## Time and cost

Tell the traveller the time before starting, and that it uses their Claude plan. Page script: about 10 s a place once the list exists, so 100 places about 20 minutes; only 4 places measured, so say it is a guess. By clicks: about 45 s and 3 browser round trips a place (Google Maps gives elements new ids on every load), so 100 places about 75 minutes. The Taiwan run took 10.14 hours and 458.5 million tokens for 1,062 places (`docs/research/2026-12-01-taiwan-cost-per-task.md`).

