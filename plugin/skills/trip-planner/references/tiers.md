# Tiers: sorting places by their evidence

A tier is sorted evidence, never a recommendation: every tier line says what it rests on, and the traveller decides.

## Inputs (all already on the board)

Read each place's `sources`, `note` flags and `label` from `list_places` (or `places.json` without the connector). Nothing else counts: no ratings from memory, no platform badges ("Klook's choice", "featured"), no paid placement.

| Input | From | How to count |
|---|---|---|
| Independent sources | The `@account` that heads each claim line in the note (matched to a source by its date and kind); with none, the account in the URL (TikTok `/@account/`), else the site; an Instagram link with no account recorded counts on its own and you say "account not recorded" | One per account or site, not per URL. The same creator in a reel and a carousel is 1. A repost (a caption crediting another account, "via @x", or the same video under two accounts) is the original's. |
| First-hand | The note flag NO FIRST-HAND VISIT, in capitals at the start of the note | Sources are first-hand unless the note has the flag (then all its sources are not first-hand) or the source's quote is followed by "(no visit)". A source with no sign of a visit counts, but not towards tier A. |
| Recent | `sources[].date` | Posted in the 6 months before today. Older than 3 years: "old", shown but not counted anywhere. |
| Sponsored | `sources[].sponsored`, flag SPONSORED | Not counted towards A or B. |
| Negative | flag NEGATIVE, the quoted claim | A negative claim is a quote saying skip, avoid, overrated, worse, or closed; every other quoted claim is positive. Each negative is shown with its quote. A negative is "answered" when a later source says the problem is gone. |
| Status | `label` | `closed` is out of the tiers. `not confirmed` stays, with its reason. |
| Newest reviews (optional, paid) | `place_reviews` | Only if the traveller asks; quote the reviews rated 1 or 2 of 5 with their dates; do not average. |

## Tiers

*   **A**: 3 or more independent first-hand sources that are not sponsored and not old, at least 1 recent, and no unanswered negative claim.
*   **B**: not A, and 2 or more counted independent sources (counted: not sponsored and not old), at least 1 of them first-hand.
*   **C**: everything else: fewer than 2 counted sources, none first-hand, or more negative than positive claims (this sends a place to C even if it meets A or B).

Within a tier, order by independent sources, then by the newest source date. Never by price or platform.

## Workflow: Tiers

### When
Only when the traveller asks what is worth it, what to cut, or for a shortlist of their places.

### Check first
C1 for `list_places` and `update_place`. Fallback: `places.json` in the working folder ([board.md](board.md)); a saved tier goes in each place's `"tier"`.

### Inputs
`trip_id`; every place on the board with `kind` `place`, leaving out the `removed` list (all pages of `list_places`); today's date for "recent" and "old".

### Steps
1.  `list_places(trip_id=<id>, limit=50, offset=0)` and further pages until `offset` reaches `total`.
2.  Count each place's inputs as in the table; assign A, B or C.
3.  Too thin: if more than half the places have fewer than 2 counted sources, do not show tiers. Say "<k> of <n> places have fewer than 2 sources, so tiers can't separate them." and offer "Read the next 30 posts of <collection>, or research the top 10 places for more sources?" (Tested 1 Dec 2026 on the first 10 posts of a 162-post Taiwan collection: 22 of 23 places had one source.)
4.  Use the labels as they are: tiers need no fresh status check. Show the tiers. Ask once "Save these tiers to the board?" (this one yes covers every place) and on yes, for each place, `update_place(place_id=<id>, tier="<tier>: <n> independent, newest <YYYY-MM>")` (40 characters at most).

### Limits
Every place on the board; one `update_place` per place, only after the yes.

### Verify
Each line's counts match its sources; no closed place is in a tier.

### Output
One row per place, then one line on what the tiers cannot see:

```
<tier> · <place> · <n> independent (<n> first-hand), newest <date>, <n> sponsored, <n> negative: @<account> (<date>): "<quote>" · <label>
C · Taipei 101 · 1 independent (0 first-hand), newest 2026-06-30, 1 sponsored (@example_creator, Klook promo code; named only as part of the Taipei Fun Pass), 0 negative · not confirmed: status not checked
Tiers can't see places nobody posted about, or whether these posters' taste matches yours.
```

### If it fails
`list_places` or `update_place` codes: [board.md](board.md), "Workflow: List places" and "Workflow: Update a place".

### Cost and time
Free (reviews, if asked, US$0.00014 a place); about 1 minute for 50 places.

Sources for these rules: the inputs are the board fields defined in [board.md](board.md) and [research.md](research.md); the "sorted evidence, not a choice" rule is from the planning research (1 Dec 2026, `docs/research/2026-12-01-planning-fun-vs-chore.md`, Tiers row).
