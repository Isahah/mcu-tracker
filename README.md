# MCU Field Log

### [mcufieldlog.netlify.app](https://mcufieldlog.netlify.app)

A watch tracker for the Marvel Cinematic Universe. It puts all 119 films, episodes and specials in the order the story happens, and it keeps every spoiler behind a toggle you have to open on purpose.

No account, no sign-up and nothing to install. Your watch history is saved in your own browser.

![The MCU Field Log home screen, with a resume card for the title in progress and the six phases in story order](docs/screenshot-menu.png)

All six phases are in, with tracking, ratings, and a resume card for whatever you are part way through. These two entries show what a full one looks like, spoiler panels and all.

- [Captain America: The First Avenger](https://mcufieldlog.netlify.app/#/watch/cap-1)
- [Spider-Man: No Way Home](https://mcufieldlog.netlify.app/#/watch/spiderman-3)

## The problem it solves

Chronological MCU watch orders are easy to find. The trouble is that almost all of them spoil the thing they are ordering. A list that explains why Captain Marvel belongs right before Avengers: Endgame has to tell you what happens in Avengers: Endgame. A character page that tells you who Wanda Maximoff is will usually tell you what the Darkhold does to her. Someone starting the MCU today has nearly two decades of plot to avoid, and most of the reference material out there is written for people who already know all of it.

This app is built the other way around. Spoiler control is the product, and the watch order is what it hangs on.

## How that works

Every title has panels that open separately, and they never mix.

![An entry page with the no-spoilers panel open and both spoiler panels still closed](docs/screenshot-entry.png)

*Everything above the two red bars is safe to read before you watch. The bars stay shut until you open them.*

**Before you watch** is open from the start. What state the characters are in, what format surprises to expect, which earlier titles are hard prerequisites, and a row of names and things to keep an eye on while you watch. A name printed in that row is a promise that the name alone gives nothing away.

**Plot and context** covers the title you just finished. Full plot recap, what it adds to the bigger story, and why it sits where it sits in the order.

**Spoilers for future films** covers what this title sets up later. Every item carries a tag naming exactly which later title it spoils, so you can read the ones you have already seen and leave the rest alone.

The library carries 471 of those "watch for" cards. 132 of them hide the name itself, because when the payoff is a cameo or a death, printing the person's name up front is the whole spoiler.

## The character database

194 files on the people, places and organizations of the MCU. Each one says who somebody is at the point they are introduced, and nothing about where they end up.

Every file lists all six phases, so the list itself gives nothing away. A phase only opens once you have marked that phase finished. The database will tell you who a character is without telling you what happens to them.

## Who it is for

- Anyone watching the MCU for the first time who wants story order and no spoilers.
- Anyone rewatching and keeping track of where they got to.
- Anyone who stopped watching a few years ago and wants to look a character up without reading their whole arc.

## About the order

Phases group by when the story happens, not by Marvel's release branding. Black Widow sits in Phase Three with the rest of 2016. Captain Marvel is filed immediately before Avengers: Endgame instead of back in 1995, because that is where it pays off. Multi-season shows are split when their seasons belong at different points, so Loki Season 1 and Loki Season 2 sit either side of Quantumania.

Every entry explains why it sits where it sits, and that note is inside the spoiler panel so the reasoning cannot give anything away.

## How it is built

No framework, no build step, no bundler and no backend.

- `public/` is the entire site. One HTML file, the stylesheets, a single 1,595-line `app.js`, and flat JSON for all the content.
- Routing is done with the URL hash, so deep links like `#/watch/cap-1` work on any static host with no rewrite rules.
- Watch history lives in `localStorage`. That is what lets this run as a public static site, because every visitor gets their own save, there is no database, and nobody can overwrite anyone else. Export and import are the backup path.
- Express is the only dependency and it is a 42-line local dev server. The deployed site never touches it.
- Deployed to Netlify straight out of `public/` with an empty build command.
- Poster and backdrop artwork comes from TMDB. Only the path fragments are stored and the images load from TMDB's CDN.

### Data and tooling

All the content lives in two JSON files, and four scripts keep them honest.

- `npm run check` validates both data files. It catches missing fields, duplicate ids, narrative-order gaps, references that point at nothing, and save keys orphaned by a renamed id.
- `npm run splice <entry.json>` replaces one entry in place without reformatting the rest of the file.
- `npm run prose <entry-id>` is a writing check over one entry, used to hold one voice across the whole library.
- `node scripts/fetch-artwork.js` pulls the TMDB artwork paths.

## Running it locally

You do not need to, since the live site is the whole app. If you want it on your own machine, clone the repo and run these two commands.

```
npm install
npm start
```

Then open http://localhost:3939.

Artwork needs a TMDB API key in `tmdb.key` if you want to re-fetch it, and `tmdb.key.example` is the committed template. Everything works without one, and any title with no artwork gets a monogram tile instead.

## Attribution

A free, non-commercial fan project. The TMDB free tier is non-commercial, so there are no ads, no affiliate links and no donations.

This product uses the TMDB API but is not endorsed or certified by TMDB.

Not affiliated with, endorsed by or sponsored by Marvel or Disney. All titles, characters and logos are the property of their respective owners.
