# outhere connector

On its own, an AI agent plans a trip from memory and a web search. The outhere connector gives it live prices, places it has checked and the posts and videos you saved. You make the choices. More on [outhere.com/connector](https://www.outhere.com/connector.html), part of [outhere](https://www.outhere.com), the network connecting travel advisors with the hotels, villas, yachts and guides worth the journey.

## Use it

Tell Claude where and when you are going and where your saves are (an Instagram collection, RedNote notes, YouTube links). Claude reads them, lists every claim with its source for you to check, saves the places you approve to a trip board, checks which are open, and compares flights, hotels and tours across booking sites. Every price shows the site, what it covers and when it was checked. Export the board to Google My Maps or Sheets.

## Data

Sign in at plan.outhere.com. Your trips, places and watches are stored by Outhere. Your social logins never leave your browser. Paid lookups are capped per day and per 30 days. Privacy policy: https://plan.outhere.com/privacy-policy

Who receives what (no account data is sent with any search or lookup):

- Google Flights and Google Hotels: the searches (airports, dates, cabin, travellers, hotel or area), sent through the scrape.do proxy.
- Viator, Civitatis and TourRadar: activity and tour searches (destination, dates, travellers, search words).
- treg and its data providers: post and video links, place names and search words for paid lookups (Google Maps, YouTube, Instagram, RedNote and Reddit data).
- Apify: route, dates, hotel or product links for Skyscanner, Trip.com, Agoda, Klook and KKday price lookups.
- Open-Meteo: the trip area's coordinates and dates, for the forecast in trip emails.
- Resend: your email address and the alert or digest it sends.
- Supabase (sign-in and database), Vercel (website and server) and Sentry (error reports) process data on Outhere's behalf.

## Install

Claude Code:

```
/plugin marketplace add fairmounthouse/outhere-plugin
/plugin install outhere@outhere
```

Then turn on updates, which are off by default for marketplaces outside Anthropic's: `/plugin`, Marketplaces, outhere, Enable auto-update. Or put this in `~/.claude/settings.json`:

```json
"extraKnownMarketplaces": {
  "outhere": { "source": { "source": "github", "repo": "fairmounthouse/outhere-plugin" }, "autoUpdate": true }
}
```

claude.ai and Claude desktop: Customize, Plugins, Add marketplace with `fairmounthouse/outhere-plugin`, and turn on Sync automatically so new versions arrive by themselves. Then open the plugin and connect the Outhere connector to sign in. An uploaded plugin zip does not update itself, so use the marketplace.

ChatGPT, Meta AI, Gemini and other apps: add the connector `https://connect.outhere.com/mcp`. They have no skill files to update: the tools and the guide come from the server and are current on every new chat.

If the installed skill is older than the current release, Outhere says so on the first call of each chat (`get_profile`), uses the server's guide meanwhile and tells you how to update.
