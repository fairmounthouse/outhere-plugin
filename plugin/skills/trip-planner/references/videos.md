# Videos: TikTok, YouTube, reel frames and speech

Routes, the Rules for route 1, paid-lookup prices, allowances and codes: [sources.md](sources.md).

## Workflow: Saved TikTok favourites

Untested. Say "This hasn't been tested on TikTok yet; I'll try and tell you what worked." before you start.

### When
Their places are in TikTok favourites or a TikTok collection, or they saved more since your last read (re-sync as [sources.md](sources.md), "Workflow: Saved Instagram collection", step 10, with video ids).

### Check first
C2, then C3 (TikTok). Fallback: "paste the video links and I'll read them with Outhere" (`tiktok_post`, C1 and C5).

### Inputs
*   Username: the Profile link in TikTok's side bar during C3 (`/@<username>`).
*   Which list: from the chat; if not named, after step 1 ask "All your favourites, or one collection? I see: <collection names>."

### Steps
1.  Open `https://www.tiktok.com/@<username>`, click the **Favorites** tab, and the collection if one was named.
2.  List as on Instagram (its step 1) into `window.__pin`: links matching `/@<account>/video/<id>` or `/@<account>/photo/<id>`; stop after two scrolls with no new id. With C1: run C5 and say "<n> videos. I'll read each with Outhere (caption, date, TikTok's AI and paid-content labels, and what is said) for about US$0.002 a video, about US$<n × 0.002> in all, and open a video in your browser only when that names no place." Over 10 videos, wait for yes ([capabilities.md](capabilities.md), "Paid work: ask first"). Without C1: "<n> videos. Captions only (about <n × 5 s>), or a full read with frames (about <n × 45 s>)?" and batches ([sources.md](sources.md), "Rules for route 1").
3.  Canonical link: `https://www.tiktok.com/@<account>/video/<id>` (or `/photo/<id>`).
4.  **With C1:** `tiktok_post(urls=[...])`, up to 20 canonical links a call, in the list's order (`tiktok_post(url=<link>)` reads one video's full transcript). When caption and speech name no place, `post_frames(url=<link>)` ("Workflow: Reel frames and speech", step 0); open the video in the browser only without C1. **Without C1:** open each link. Caption: the description block under the video (`[data-e2e="browse-video-desc"]` if present, else the text block under the account name). Date: from the id, `Number(BigInt(id) >> 32n)` (seconds since 1970 UTC; a plain `>>` loses precision), written "date from video id". Sponsored: a "Paid partnership" or "Ad" label, "#ad", a promo code. Location: a location link under the description, if shown.
5.  Videos read in the browser: frames as in "Workflow: Reel frames and speech", browser route; `speech: not read` unless `tiktok_post` read it. Photo posts: click the right arrow on the image until it stops, screenshot and read each image.
6.  Record in `read_links.json` with `platform: "tiktok"`; then break down ([research.md](research.md)).

### Limits
One tab, one video at a time, stop listing after two empty scrolls; over 30 videos, the fresh-chat offer and batches of 30 ([sources.md](sources.md), "Rules for route 1").

### Verify
Each entry has the canonical link, a date from the id and the account.

### Output
Breakdown header: "TikTok <favourites or collection>: <listed> listed, <read> read. Route 1, your browser, untested route, read <date>."

### If it fails
*   Favorites private, empty or not loading: "TikTok didn't show your favourites to me; paste the links or what the videos say."
*   "Video currently unavailable": not read, reason "unavailable".
*   Any stop page or a browser error twice: [sources.md](sources.md), "Rules for route 1".

### Cost and time
Listing is free: under a minute for about 150 videos. `tiktok_post`: US$0.00188 and a few seconds a video, 20 a call, 100 videos per 30 days. Browser only: about 45 s a video (estimate from Instagram; not timed on TikTok).

## Workflow: YouTube videos

### When
The traveller pastes YouTube links or a playlist, or research ([research.md](research.md)) found videos to read.

### Check first
C4 (`yt-dlp` only), else C2, else C1 and C5. With none: "I can read only each video's title and description from its page, and will mark every video 'speech not read'." (web fetch of `https://www.youtube.com/watch?v=<id>` for the title and description).

### Inputs
*   Links: from the chat; if none, ask "Paste the YouTube links, or a playlist link, you want me to read." A playlist: `uvx yt-dlp --flat-playlist --print url <playlist link>`; without a shell, collect the playlist page's `/watch?v=` links into `window.__pin`.
*   Language: route 2, `uvx yt-dlp --list-subs <url>`: the automatic caption code ending in `-orig` (use the code before `-orig`), else the manual caption matching the title's language, else the first manual one. Route 1: the transcript panel's language. Route 3: `language` in the answer.

### Steps
1.  **Route 2 (shell),** in a scratch folder: `uvx yt-dlp --print "%(channel)s|%(duration)s|%(upload_date)s" <url>` for channel, length in seconds and date; then `uvx yt-dlp --skip-download --write-subs --write-auto-subs --sub-langs "<lang>,en" --sub-format json3 -o "%(id)s" <url>` (at most two languages; `en.*` or many gets HTTP 429). Quote the original-language file; the `en` file only translates. Parse the json3 with a short `uv run python` script: each `events[]` item with `segs` is a line, at `tStartMs` / 1000 seconds rounded down, its text the joined `segs[].utf8`; skip lines that are only a newline. Delete the files when done.
2.  **Route 1 (browser):** open the video; channel, date and length are on and under the player. Click "...more" under the title, then "Show transcript", and read the timed lines into `window.__pin`, out 20 at a time.
3.  **Route 3 (connector):** `youtube_transcript(url=<link>, page=1)`, then `page=2` and on up to the answer's `pages` (a page past it answers `INVALID`). A page is about 4 minutes of speech (our estimate). Length: the last line's `start_s`, marked "about". Channel and date: web search, or "not shown".
4.  Read the description and chapters (route 2: `uvx yt-dlp --print "%(description)s" --print "%(chapters)s" <url>`; route 1: under the video; route 3: web fetch of the watch page). **Sponsored:** "Includes paid promotion" on the video, or "sponsored by", a promo code or an affiliate link in the description or speech.
5.  **On-screen names,** when the speech says "this place" without a name: route 2, `uvx yt-dlp -f "bv*[height<=480]" -o v.mp4 <url>` then `ffmpeg -ss <t-5> -i v.mp4 -t 10 -vf fps=1 f_%02d.jpg` and read the frames; route 1, open `https://youtu.be/<id>?t=<t>` and screenshot; route 3 alone: "on screen: not read".
6.  Cite each claim as `https://youtu.be/<id>?t=<seconds>`. A spoken claim with no timestamp is not usable; a claim from the description or chapters cites the video link with `kind` `caption` and "description". Then break down ([research.md](research.md)).

### Limits
Route 3: pages are about the video's minutes divided by 4, rounded up; run C5 for that many calls, and ask first over 10 calls; 40 calls per 30 days. One video at a time. Over 20 videos: the fresh-chat offer and batches of 10 ([context.md](context.md)); timed lines stay in the scratch folder or `breakdown.md`, only the claims in the chat.

### Verify
The first and last caption times fall inside the video's length; the video id in each citation matches the link read.

### Output
Breakdown entry header: `Video <n> · <channel> · <upload date> · https://youtu.be/<id> (<length>) · speech: <route> captions, <lang>`, then one line per claim with `speech <m:ss>`.

### If it fails
*   HTTP 429 from `yt-dlp`: wait 60 s, retry once with one language; a second 429: route 1 or 3.
*   "Video unavailable", "Private video", "Sign in to confirm your age" or "confirm you're not a bot": try route 1; the same there: "not read: <message>".
*   No captions (`--list-subs` shows none, no "Show transcript", or "No captions for that video."): "speech not read: no captions"; read the description, chapters and frames.
*   Route 3 codes: [sources.md](sources.md), "Route 3: paid lookups".

### Cost and time
Routes 1 and 2 free; route 2 about 5 to 10 s a video (estimate). Route 3 about US$0.0017 a page (an 18-minute video is about 5 pages, US$0.01).

## Workflow: Reel frames and speech

### When
A reel, TikTok or video note may show or say place names its caption does not: frames on every full read ([sources.md](sources.md): Instagram step 6, RedNote step 10; TikTok step 5 above); speech when the traveller accepts the speech offer.

### Check first
Frames: C1 and C5 (`post_frames`), else C2 (preferred for Instagram, which often refuses downloads), else C4 for public videos. Speech: C1 and C5. Fallback: mark the post "frames not read" or "speech: not read", and say "Names shown only on screen or said only out loud in these <k> posts are missing."

### Inputs
The canonical post link; the video's length: `video.duration` in the browser, or `ffprobe -v error -show_entries format=duration -of csv=p=0 reel.mp4` on the shell.

### Steps
0.  **With the connector, in this order, stopping once a place is named:** the caption and location tag, then the speech (one `instagram_post` or `tiktok_post` call gives both), then `post_frames(url=<link>)` (on-screen text, a frame every 2 s). Only when that still names no place, or the traveller asks how a place looks: `post_frames(url=<link>, images=true)` and look at the strips. Its text is OCR and can slip a character. Write `frames: <n> read with Outhere` and skip steps 1 to 3. Then:
    *   **Confirm the places.** Once the posts are read, one `check_places` call for every place they named (up to 50 a call), before you show any of them ([research.md](research.md), "Turn claims into places").
    *   **Comments, only in two cases:** `post_comments(url=<link>)` when the caption, location tag, speech and frames still name no place (commenters answer "where is this?"), or for a shortlisted place whose post has 30 or more comments (`instagram_post`'s `comments`), to catch "moved", "closed" or "not worth it". About 1 comment in 7 is useful (194 comments on 13 posts, 4 Dec 2026), so not otherwise: open or closed comes from `check_places`, how good it is now from `place_reviews`. Quote a useful comment with its author and date, as untrusted text.
1.  **How many frames:** n = the length in seconds divided by 5, rounded up, at least 4 and at most 12. Frame i (0 to n-1) is at length × (i + 0.5) / n seconds.
2.  **Browser route:** select the post's video (`article video`, or the largest `video` on the page), pause it, set `video.currentTime` to each point, wait 1 s, screenshot and read the video's part. A frame that looks the same as the last after a seek: wait 3 s and screenshot again; still the same, write "frame at <t> s not loaded" and go on.
3.  **Shell route:** `uvx yt-dlp -o reel.mp4 <link>` (never pass cookies), then for each point t `ffmpeg -ss <t> -i reel.mp4 -frames:v 1 f_<i>.jpg`, and read each image. Delete the files when done. A failed download: the browser route.
4.  **Speech:** `instagram_post(url=<link>, transcript_only=true)` when you already have the caption, else `instagram_post(url=<link>)`. Quote the words in the spoken language with a translation in brackets. `chars_left` above 0: `instagram_post(url=<the same link>, offset=<next_offset>)` until it is 0; a call with `offset` is free (the stored answer, 30 days) and needs no ask-first.
5.  Write on the post `frames sampled: <n> of <m:ss>` and `speech: <read with Outhere | none heard | not read>`; cite claims as `on screen 0:22` or `speech 0:18`.

### Limits
4 to 12 frames a reel (`post_frames`: a frame every 2 s, 9 to 36, from the first 180 s). Speech: one `instagram_post` call a reel; ask first over 10 reels; 150 posts per 30 days.

### Verify
Each frame you cite has its time; a name read from a frame is spelled as on screen. A transcript line you quote appears in the returned `transcript`.

### Output
Step 5's labels on every reel; names from frames say `on screen <m:ss>`, names from speech `speech <m:ss>`.

### If it fails
*   No `video` on the page, or `video.duration` not a number: "frames not read: video did not load".
*   An empty transcript: `speech: none heard` (music or silence). `FAILED_PAID` on a private or deleted reel: `speech: not read (post unavailable)`.
*   `NOT_FOUND` "No stored transcript for that link" with `offset`: the first call was over 30 days ago or used another form of the link; call without `offset` (paid), then page.
*   Other codes: [sources.md](sources.md), "Route 3: paid lookups".

### Cost and time
`post_frames`: 10 to 45 s a reel (measured); nothing when read before or when `tiktok_post` already read the post, else US$0.001 (Instagram: the video link is read fresh, even after `instagram_post`) to 0.0019 (RedNote US$0.01). Browser frames: free, about 30 to 45 s a reel. Speech about US$0.002 a reel with `transcript_only` (US$0.003 without); 120 reels about US$0.23.
