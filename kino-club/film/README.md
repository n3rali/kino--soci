# Reel Society (film app)

A members' film-club layer on top of the existing retro login site. Same palette,
type, navy panels, ridge borders and button/input styles as `index.html`; no new
framework or build step.

## Files

| File | Role |
| --- | --- |
| `film.html` | Shell + boot skeleton; loads one ES module |
| `film/data.js` | Seed catalogue, screenings, past events, polls, threads, lists, reviews |
| `film/store.js` | State + persistence. Personal data per member key; community data in `reel.shared.v1` |
| `film/api.js` | Server session, login return URL, pending intents, `.ics` export |
| `film/ui.js` | Escaping, stars, poster placeholders, dates, toast, empty state |
| `film/app.js` | Hash router, views, event delegation |

Server (`server.py`) supplies real sessions, roles and `/api/me`; everything else
is local until a real cinema backend exists.

## Routes

`#/screenings` · `#/archive` · `#/film/<id>` · `#/watchlists` · `#/submissions` ·
`#/profile` · `#/thread/<id>` · `#/about`

Keyboard: `/` focuses archive search, `Esc` closes the film modal.

## Auth integration

- Login/register create an HttpOnly `reel_sid` cookie (30 days) and honour a safe
  `next` path, so protected actions return to the page (and finish the RSVP,
  watchlist add or poll vote) after login.
- Browsing, catalogue and discussions are public. RSVP, reviews, ratings, votes,
  custom lists, pitches and profile need a session.
- The oldest account is promoted to `Curator` by a one-time migration; new
  accounts are `Member`. Curator-only UI: publish/edit screenings, manage pitches,
  pin announcements.

## Storage keys

- `reel.state.v1.<user id>` — RSVPs, watchlist, watched, ratings, poll votes,
  custom lists, thread votes.
- `reel.shared.v1` — reviews, pitches, threads, replies, announcements, curator
  events/overrides (visible to every account in the same browser).
- `sessionStorage` — one pending action across the login redirect.

Clear both keys to reset the demo.

## Limits

Server: e-mail 64, password 8–64, name 100. App: titles 120, rationale/posts 800,
thread title 120, list name 60, pitch year 1890–2035, capacity 1–500. All user text
is escaped before rendering; links accept `http`/`https` only.

## Known demo limits

Sessions and roles are real; film data is not. There is no database for RSVPs,
reviews or pitches, no payment/seat checkout, no CSRF token on logout, and
curator permissions are enforced in the UI because the data never reaches the
server. Replace `store.js` + `/api/me` with real endpoints when the club gets a
backend.
