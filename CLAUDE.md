# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A personal MCU watch tracker: a vanilla-JS frontend (no framework, no build step, no bundler) reading flat JSON files, with watch history in the browser. **No database and no backend**, so it runs locally via a small dev server and deploys as a static site. Free, and never monetised (see Licensing below).

Its whole point is **narrative order without spoilers**: every title is placed by when the story happens, and anything that could spoil sits behind a toggle the reader opens deliberately.

## Commands

- `npm install`. One-time dependency install (Express is the only dependency)
- `npm start`. Runs `node server.js`, serves at http://localhost:3939
- `node scripts/fetch-artwork.js`. Pull TMDB poster/backdrop paths (`--refresh` re-fetches everything, `--dry-run` writes nothing)
- `npm run prose <entry-id>`. Read-only writing check over one entry (`scripts/prose-check.js`), the mechanical half of the `writing-check` skill. Flags em dashes, prose colons, curly quotes, banned words and phrases, sentences over 32 words, three same sentence openers in a row, "not X, but Y", "-ing" opinion tails, clauses ending on a vague "it", "them", "that" or "ever since", and "nobody" opening a trailing clause. It also flags "the one who" and "the man who" used as a label for a person (THE-ONE), which needs a human because counting a single thing is legitimate. Prints the entry's word count beside the approved reference entries. With no id it ranks every entry; `--phase phase-5` narrows it, `--words` gives lengths only. **A low score is not a pass**: run it over the whole file and the approved hand-written entries sit at the top of the worst list while the untouched AI text scores best, because that pass wrote short flat sentences. Use it on text you just wrote, then read the text. **The 32-word flag is a guide, not a limit**, and the user has never asked for a word cap. Shorten a sentence when it shortens cleanly, and leave it long when splitting it would cost a fact or wreck the rhythm. Driving the flag count to zero is how both of the failures recorded under the writing rules got started.
- `npm run splice <entry.json>...`. Replaces one or more entries in `movies.json` in place without reformatting the rest of the file (`scripts/splice-entry.js`). `npm run splice -- --before <existing-id> <new-entry.json>` inserts a new entry ahead of an existing one, and the two forms can share one run. See the note under Content conventions for why hand-editing or a whole-file rewrite goes wrong.
- `npm run check`. Read-only validator over the three data files. Run it after hand-editing. Catches JSON syntax errors with a line number, missing required fields, duplicate ids, `narrativeOrder` collisions and gaps, references that point at nothing (`watchFirst`, `characterId`, character `titles`), misspelled field names, malformed `aliases`, `importance` values outside the four levels (and a missing rating once any title has one), `spoils` tags naming a title that does not exist, missing portrait files, and save keys orphaned by a renamed id. Exits non-zero on errors. `MCU_DATA=<dir>` points it at a copy.
- No test suite, linter, or build step.

## Architecture

### It is a static site

**There is no backend.** Everything the site needs is inside `public/`, and watch history lives in each visitor's browser, so the whole thing deploys as static files to Netlify, Cloudflare Pages or anything similar. Verified by serving `public/` with a plain file server and no `/api` routes at all.

- `public/data/movies.json`. Canonical content (phases, movies, series, episodes)
- `public/data/characters.json`. The character database
- `data/progress.json`. **Legacy** personal save, gitignored, deliberately **outside `public/`** so it is never served. Migration source only; nothing writes to it.

Paths in the frontend are **relative** (`data/movies.json`, `img/characters/x.png` with the stored leading slash stripped at render time), so the site works from a domain root or a subfolder.

### Dev server (`server.js`)

~40 lines, and only for working locally without a build step: it serves `public/` and exposes one read-only `GET /api/progress` so `migrateFromServerOnce()` can lift an existing `data/progress.json` into the browser the first time. That probe is skipped unless the hostname is localhost, which keeps a failed request out of every public visitor's console. Port is `process.env.PORT || 3939`. Once every browser you use has migrated, `server.js` could be replaced by any static server.

### Data model (`public/data/movies.json`)

`{ phases: [ { id, name, label, movies: [...] } ] }`. Each phase holds movies, TV specials and full series, distinguished by `type: "movie" | "series" | "special"`.

Required on every entry: `id`, `title`, `year`, `narrativeOrder`, `releaseOrder`, `type`, `summary`. Optional (all gracefully omitted from the UI when absent, so never add empty placeholders):

- `art: { tmdbId, poster, backdrop }`. TMDB **path fragments** only, written by `scripts/fetch-artwork.js`. Never hand-edit; re-run the script instead.
- `beforeWatch: { context, watchFirst }`. `context` is spoiler-free prose, rendered under "Context" (it was "What you need to know going in", then briefly "Where things stand", both on 8 December 2026); `watchFirst` is an array rendered as chips. An **entry id** becomes a link; **any other string** renders as a plain chip, which is how hard prerequisites outside the tracker are listed (Deadpool & Wolverine requires Logan and both Deadpool films). The validator only errors on strings that *look* like an entry id and match none, so typos are still caught. **Spoiler rule for `context`**: it may reference outcomes of titles *earlier* in narrative order (the viewer has seen them), never this title's own events or anything later.
- `optionalViewing`. Renders under "Additional viewing" (it was "Helps, but optional" until 8 December 2026). Three accepted shapes. An **array** of strings renders as chips; a plain **string** renders as prose; **`{ note, items, after }`** puts a line of prose above the chips. An item matching an entry id becomes a link to that title; anything else (films outside the tracker) renders as a plain chip. **`after: true` moves the block from the top of Before you watch to the bottom**, for viewing that comes after the title (Black Panther's Eyes of Wakanda, every Agents of S.H.I.E.L.D. and Netflix run, the one-shots). Without it the block sits under Watch these first, which is right for anything worth watching beforehand (What If...? on Multiverse of Madness, the Fox films on Deadpool & Wolverine). To flag an array, convert it to `{ items, after: true }`, as Ms. Marvel was. Thor: Ragnarok mixes both (Doctor Strange before, Team Darryl after) and sits at the top, with its note explaining the split. 17 entries carry the flag.
- **Before you watch order**, settled 8 December 2026: When this happens, Watch these first, Additional viewing (unless `after`), Context, People & things to watch for, then Additional viewing with `after: true`. Plain chips in that panel (titles outside the tracker, names with no database file) are white; linked chips stay gold.
- `inUniverseSetting` / `timeSkip`. Only when genuinely established, never guessed. Both render in "When this happens". They used to render as hero chips too, and were taken off movie pages and the series pop-up on 8 December 2026 for saying the same thing twice. Episode pages still show the series' values as chips, because an episode has no setting of its own and its Before you watch never mentions the series'.
- `deepDive: { plot, significance, orderNote }`. Full plot, why it matters, why it sits here. "Full plot" shows its first two sentences and a gold **More** button for the rest (it was crimson for two rounds on 8 December 2026) (`splitPlot()` / `plotHtml()`), and a plot within 120 characters of that preview shows whole. The splitter will not cut after a title abbreviation or a dotted acronym (Ms. Marvel, Vol. 3, S.H.I.E.L.D.), so the first two sentences of a plot are the ones a reader sees before deciding to read on.
- `watchFor: [{ name, thisFilm, future, spoils?, characterId?, nameIsSpoiler? }]`. The two-tier spoiler system. Each payload is optional and independently placed: `thisFilm` puts the item in the brass panel, `future` in the crimson one, and the name alone appears as a chip under "People & things to watch for". Omit a field (don't write `""`) to keep the item out of that panel. `nameIsSpoiler: true` withholds the name from the chip row, for when naming someone up front is itself the spoiler, while its payloads still render; if every item is hidden, the whole row and its heading disappear.
- `postCredit: { count, type, timing?, skipNote? }`. **Only `skipNote` still renders.** Counts and timing were removed as noise by the design. `skipNote` survives because it's spoiler protection, not trivia (currently Black Widow and Ant-Man and the Wasp only).
- `released: false` + `expectedRelease`. Excluded from watched-count denominators.
- `aliases`. Nicknames the top-bar search also matches, as a one-line array of strings: `["spidey", "spider-man 3", "nwh"]`. Only nicknames people actually use. 37 entries carry them (added 8 December 2026): numbered forms for every sequel whose title has no number ("cap 2", "thor 4", "avengers 3", "black panther 2", "captain marvel 2" on The Marvels), plus gotg, aou, tfatws, ffh, nwh, ff, f4, spidey on all four Spider-Man films, "dr strange", "deadpool 3", "wanda vision" and "vision quest". A title needs no alias for anything its own words already match, because "spiderman", "spider man" and "love thun" all work on titles alone.
- `importance`. How much the title matters to the wider story: `"essential"`, `"connected"`, `"loose"` or `"standalone"`, shown as Essential, Connected, Loosely connected and Standalone. Movies, series and specials only, never episodes. Added 9 December 2026; the values are the user's call, so draft them and get sign-off before writing any. `npm run check` requires it on every entry as soon as one entry has it, so a title added later cannot go without. All 56 were written on 10 December 2026. The values are the user's own: they edited a draft of the assistant's and changed 15 of the 56.
- `wip: true`. A title that is out but whose entry has not been written yet (Daredevil: Born Again and Wonder Man, added 8 December 2026 with a summary and artwork only). It behaves exactly like `released: false` everywhere through `isWip()` in `app.js`: a **WIP** badge on the phase list, no buttons, no counts, skipped by the flag's auto-advance, and a series needs no `seasons` yet. Unreleased titles show the same WIP badge, because the user found "Not yet released" inaccurate for VisionQuest. The page itself says only "This entry is still being written.", after the expected date when the title is unreleased. When an entry gets written, remove the flag and add the `seasons` wrapper in the same pass.
- series only: `seasons: [{ seasonNumber, episodes: [...] }]`. Always nested under `seasons`, even for one season.

**narrativeOrder vs releaseOrder**: `narrativeOrder` is per-phase and drives all display. `releaseOrder` is a global sequence kept as trivia. Phases group by *when the story happens*, not Marvel's release branding. Black Widow sits in Phase Three (2016) rather than Four. Follow that precedent, but narrative usefulness wins over strict chronology when the two fight: Captain Marvel is filed in Phase Three immediately before Endgame, not back in 1995, because that is where it pays off.

**A character's `phases` key must match the phase its film is filed under, not when the story happens.** Row state on a personnel file is gated by the reader's own progress, so a paragraph filed too early shows content from a film they haven't watched. Fury's 1995 material sat under Phase One for exactly this reason and leaked Captain Marvel to anyone who had only finished Phase One.

**Multi-season shows split into separate entries** when their seasons belong at different points in the watch order. Loki is the precedent: `loki` ("Loki: Season 1") and `loki-s2` ("Loki: Season 2") with Quantumania between them, because Kang is introduced in that film. Episode ids stay `loki-s1e1` … `loki-s2e6` so watch history survives. Keep the `seasons` wrapper on both.

**Series carry a Deep Dive at the series level, and each episode carries its own `deepDive.plot`**. The episode one is a recap of that episode behind the spoiler toggle, so the episode page has something more than its one-line `summary`. Episodes don't get `significance` or `orderNote`. Only some episodes carry their own `watchFor`.

### Save data (browser `localStorage`)

**Watch history lives in the browser, not on the server** (`localStorage` key `mcu-field-log-progress`). That is what allows a static public deploy, because every visitor gets their own save and nobody can overwrite anyone else's. The trade-off is that it is per browser and per device with no sync, and clearing site data wipes it, so Export is the only backup.

The save is a flat object keyed by entry id (movie, episode, or series id for a series-level rating), plus one special key `_watching`. An entry is `{ watched?, watchedAt?, rating? }`, rating 0 to 10 in 0.5 steps. A few entries still carry `postCreditSeen` from a feature that was removed. Nothing reads it, and nothing may drop it either. Purely local UI preferences, like the artwork density toggle, get their own `localStorage` keys rather than a slot in the save.

`updateProgress()` in `app.js` owns the `watchedAt` rules that used to live in `server.js`. `validateSave()` owns the import validation. `readSave()` returns an empty object if the stored JSON is corrupt, so a bad save cannot take the app down.

**Export and import** sit in the `.save-utility` row at the foot of the menu, deliberately not a card, since housekeeping should not outrank the phases. Both halves run entirely in the browser and neither touches the network.

- Export reads `localStorage` and downloads `mcu-field-log-<date>.json`, a wrapper of `{ app, version, exportedAt, progress }`.
- Import reads the chosen file in the browser. `progressFromFile()` accepts either that wrapper or a bare save object. `validateSave()` checks the payload **whole**, so one bad entry rejects the lot and a corrupt file can never half-overwrite a good save. Unknown keys on an entry are copied through deliberately. A `confirm()` then shows the watched and rated counts of both saves before anything is replaced.
- The save being replaced is copied to the `mcu-field-log-progress-previous` key as a **single undo step**, kept only until the next import. There is no server-side backup file any more.
- The page reloads afterwards rather than re-syncing each screen.

**`data/progress.json` is legacy.** It is gitignored, personal, and sits outside `public/` so it is never served. Nothing writes to it. Its only remaining job is migration. On first load `migrateFromServerOnce()` pulls it in through the read-only `GET /api/progress` and marks itself done in `localStorage`. That only succeeds against the local Express server, and it is skipped unless the hostname is localhost, which keeps a failed request out of every public visitor's console. On the hosted site a new visitor starts empty, which is correct. Never hand-edit it.

### Frontend (`public/app.js`, single file, no framework)

Hash router (`route()`) toggles five screens via `showScreen()`:
- `#/` → menu: masthead, resume card(s) for currently-watching, roman-numeral phase cards, Database card, Save data utility row
- `#/<phase-id>` → phase list with phase-to-phase nav, filter strip, poster rows
- `#/watch/<item-id>` → detail page for a movie, special or episode
- `#/characters` → character database (search, sort, browse-by-title)
- `#/character/<char-id>` → personnel file

Series have no detail page: `#/watch/<series-id>` redirects to the phase list and opens the episode picker (`openEpisodeModal`). `findItem(id)` resolves any id to `{ item, phase, series, season }`.

Navigation added on 8 December 2026:

- **Previous / Next** sits at the foot of every title page (`titlePagerHtml()`), walking `pageSequence()`: every movie, special and episode in global narrative order across all phases, plus each WIP title. An episode steps to the next episode, and the last episode steps to the next title. Crossing a phase boundary adds the phase name to the small label ("Next · Phase Six"). Episode pages also keep their older Previous / Next episode buttons at the top, which stop at the end of a season.
- **Back to the title from a character file.** Following a name chip from a title page or a series pop-up opens the file with a "Back to <title>" link ahead of "Database" (`charReturn`, set in `route()`). From a pop-up it returns to `#/watch/<series-id>`, which reopens the pop-up. `route()` reads `modalSeriesId` before it closes the pop-up for exactly this. A file opened from the database has no return link.
- **Going back lands on the row.** Leaving a title page for its phase list, by the Back button or the browser's, scrolls that title's row (its series' row, for an episode) to the middle of the screen. Rows carry `data-entry-id` for this. A row hidden by the current filter falls back to the top.

A **sticky app bar** sits above every screen with the overall watched count; the wordmark links home.

**Title search** sits in the app bar between the wordmark and the count (`bindSearch()` and the block above `renderAppBar()`, added 8 December 2026). It searches **entry titles and `aliases` only**, never characters (which films a character is in can be a spoiler) and never episodes. Each typed word must match the start of a word in the title or an alias, ignoring case and punctuation; a hyphenated name also counts as one joined word, so "spiderman" finds Spider-Man. At most 8 results, ranked exact match first, then titles starting with the search text (a leading "The" is optional), then the rest, each group in narrative order. A result shows a w92 poster, the title with the matched text in brass, the phase name, the Series or Special badge, and the status on the right: "✓ Watched" brass, "▶ Watching" crimson, "Coming soon" grey for `released: false`. **No summaries, so search can never spoil anything.** Arrows move, Enter opens, Esc or a click outside closes. At 600px and under it folds into an icon that opens the box over the wordmark, with a cross to close it.

**Arrow keys on a title page** do what the Previous / Next cards do (`bindTitleArrows()`). They are ignored while typing in a field, with a modifier held, or with the series pop-up or the search dropdown open. A **footer** (`mountFooters()`) is appended to every `.screen-inner` with a Report a mistake link (see Going public below), the TMDB attribution and the not-affiliated-with-Marvel disclaimer.

### Design system

`public/styles.css` is the **Ink Navy** stylesheet, which started as a verbatim copy of `design_handoff_mcu_field_log/mcu-field-log-v4.css`. It used to be off limits so that a newer handoff could be dropped straight in. **That rule was retired on 8 December 2026**, when the user said "you can fix anything that will allow us to edit the websites look". Claude Design is closing on 14 December 2026, so there is no handoff pipeline left to protect and the stylesheet is now the real source.

Changes still go in `public/app-tweaks.css` by default, because it loads after and the split keeps the diff readable. Edit `styles.css` itself when the change belongs to the system instead of being an override, meaning a design token, a rule you would otherwise have to fight with a more specific selector, or something whose old value should not survive at all. Say which file you changed when you hand the work back.

One override lives there that the character files depend on: `.phase-record-body` drops the handoff's `max-width: 70ch` and sets `white-space: pre-line`. The width cap left most of the panel empty on a wide screen, and `pre-line` is what turns the newlines in `characters.json` into one line per film. Removing either will visibly break every personnel file.

The system rests on a status colour law: **brass = watched, crimson = in progress / spoilers, grey = unwatched**. Every status is signalled more than one way at once. On a phase-list row that is the left edge, the numeral and the filled round button, which replaced the pill on 8 December 2026. Don't introduce other colours.

**Importance** is four marks (Essential fills 4, Connected 3, Loosely connected 2, Standalone 1; as bars they are 3, 6, 9 and 12px tall, a pixel shorter since 10 December 2026 at the user's request), filled in `--fg-strong` and empty in `--line-hi`, **white and grey only** because brass and crimson already mean watched and watching. The phase list shows the marks alone on the line under the title, ahead of "3 of 9 episodes", with the label as a tooltip, and a legend of all four sits under the filter row. The title page and the series pop-up show the marks and the word under the kicker. Episode pages show nothing. `importanceHtml()` builds all of it.

**There are three looks, and switching is one setting**, `IMPORTANCE_DISPLAY` in `app.js`: `'bars'` (phone-style signal bars, the user's first choice), `'meter'` (four flat dashes) or `'words'` (no marks and no legend; the label prints on the row as "Connected · 0 of 9 episodes" and joins the kicker line on the title page, "Series · 1 season · 2022 · Essential"). The markup is identical for all three, and the CSS keys off `data-importance` on `<html>`. **Adding `?importance=meter` (or `bars`, `words`) to the address previews a look without touching the setting**, and the hash router keeps the query string while you browse. All three match the user's mockups from 9 December 2026. **The user picked bars on 10 December 2026**; meter and words stay as the backup.

Three image ratios, each with one meaning: **2:3** title poster, **16:9** title backdrop, **1:1** person in a grid, **3:4** person on their own page.

Disclosure panels use `aria-expanded` on the button plus a hidden body (`bindReveals`). A button must never sit at `aria-expanded="true"` with no body.

### Title artwork (TMDB)

`scripts/fetch-artwork.js` looks up every title and writes `art` blocks. The key lives in **`tmdb.key`** (gitignored; `tmdb.key.example` is the committed template).

- Only path fragments are stored; images always load from TMDB's CDN. **TMDB's terms cap caching at six months**, so re-run with `--refresh` periodically.
- Sizes: `w92` phase-list thumb, `w154` resume poster, `w342` hero poster, `w1280`/`w780` backdrop.
- **Title artwork** (posters, and backdrops shown as a title's own picture) is **never** filtered or tinted, and status is never painted on it. Status is signalled by a ring on the `.art` box instead.
- **Backdrops used as a background layer may carry a dark overlay.** That covers the detail-page `.card-wash`, the phase backdrops (`.phase-wash`) on the menu cards and behind each phase list's header, and the Database card. The overlay is only ever the page's own navy (`rgba(16, 20, 37, …)`) faded across the image so text stays readable, never a status colour. Allowed by the user on 8 December 2026.
- **Phase backdrops** live on each phase object as `art: { backdrop }` in `movies.json`, the film that is the big event of that phase. The same path draws the menu card (w780) and the phase list header (w1280). The Database card's Endgame backdrop is the `DATABASE_BACKDROP` constant in `app.js`, with the grey statue-wall alternative commented out beside it. Since 10 December 2026 the same backdrop also sits behind the header of the Database screen (`#db-head`, inserted by `renderCharacters()`), the way a phase list wears its phase card's backdrop. Its rules sit beside `.phase-head`'s in `styles.css`.
- No artwork → a hashed monogram tile (`.art--poster.no-photo--tN` + `.art-none` initials). Everything works without TMDB.
- Detail pages and the series pop-up use the **10c card wash**: `.card-wash` as first child of `.dossier`/`#modal-content`, which carries `has-wash`. The alternative `.title-hero--bleed` (10b) is a one-class swap if bright backdrops wash out. Never add `overflow: hidden` to the modal.
- Artwork can be toggled off per-user via the density chip (`is-compact` on `#case-files`, persisted in localStorage).

### Two-tier spoiler system

Each `watchFor` item has two payloads. **Plot & context** (brass panel) holds the deep dive plus each item's `thisFilm`; **Spoilers for future films** (crimson panel) holds each `future` with its `spoils` tag. Don't merge them. Finishing one title must not spoil a different one. Inside the Plot & context panel the list of `thisFilm` payloads is headed "Who and what matters" (it was "What to watch for, in this film"). In both panels each item reads "Name: text" with the name in gold (`.term--gold`). Settled 8 December 2026, after one round with each name on its own line in crimson and one with it on its own line in gold; the user went back to the inline form, and the `.detail-list--stacked` rules were removed. The names in Spoilers for future films were plain white before that.

**The closed "Spoilers for future films" bar says whether it is safe for this reader** (`spoilerSafetyHtml()`, added 8 December 2026). It collects every title named in the `spoils` tags of the items that carry a `future`, and checks them against the reader's own progress. A series counts as seen only when every episode is ticked, and an unreleased or WIP title never does. It reads "Mentions 3 titles you haven't seen" in crimson, or "Safe for you, you've seen everything this mentions" in brass, and gives a **count only, never the titles**, because the list itself could hint at things. "Loki" counts as both seasons (`SPOILS_SHORTHAND`, kept in step in `app.js` and `scripts/check-data.js`). A tag part that matches no entry is logged to the console and left out of the count, and `npm run check` fails on it. Items with a `future` and no `spoils` tag (Echo's) give no note at all. It works on movie pages, episode pages and the series pop-up, because all three build the panel through `futureSpoilersPanelHtml()`. The bar's label sits in `.reveal-label`, which `bindReveals()` rewrites on toggle so the note survives.

The chip row under "People & things to watch for" is inside **Before you watch**, so it carries the same no-spoilers contract as the rest of that panel: a name printed there is a promise that the name alone gives nothing away. When it does, set `nameIsSpoiler: true` rather than dropping the item. The payoff still gets written down, just behind a toggle.

**So is `optionalViewing.note`, and that one is easy to forget.** It reads like neutral scaffolding about watch order, so it gets written carelessly, and it renders in the open half where the context does. On 14 November 2026 the assistant put "the moment Hydra surfaces" into that field on Captain America: The Winter Soldier, which hands over the film's entire twist, and "the Battle of Sokovia" into it on Avengers: Age of Ultron. Both were caught by reading the rendered open half in the browser rather than by any check. **After writing any entry, open it and read everything above the first toggle as though you had not seen the film.**

### Character database (`public/data/characters.json`)

`{ characters: [ { id, name, type?, description, titles, image?, imagePosition?, phases } ] }`, in curated display order (roughly heroes → supporting → antagonists), with the places and organisations appended after the people.

- `type`. **Absent means a person**, which is how the original 144 files stay untouched. The only other values are `"org"` (a group of people: S.H.I.E.L.D., the Skrulls, the Kree Empire, Mutants, the Celestials) and `"place"` (Wakanda, Vormir, the Quantum Realm). The validator rejects anything else. 29 such files were added in August 2026, listed on the `Show: All / People / Places & groups` filter on the database screen.
- **Org and place files carry a picture since 10 December 2026**, at the user's request, which retired the old rule that the 1:1 crop belonged to people only. Organizations mostly show their logo (S.H.I.E.L.D., Hydra, the TVA, the Ravagers) and places show a still (the Golden City, Knowhere, Vormir from space). Two stay as monogram tiles on purpose: **Mutants**, because every candidate image shows who turns out to be one, and the **CIA**, whose only image is the real agency seal. A tile with no image still gets `.no-photo--org` / `.no-photo--place` from `app-tweaks.css`, which relabel its caption strip from "no photo on file" to the type. A wide logo gets cut to its middle letter by the square crop, so the TVA's was padded onto a transparent 600px square with headless Edge (`tva.png`); do the same for any other wordmark. `initialsFor()` in `app.js` handles dotted acronyms (S.H.I.E.L.D. → SH) and skips leading "the"/"of"/"a"/"an" (The Void → VO), so don't reintroduce a naive first-two-words split. Collisions exist and are tolerated (Vormir and The Void both give VO; Sakaar and S.A.B.E.R. both give SA).
- Adding these resolved exactly **one** `watchFor` chip ("Hydra" on The First Avenger). The matcher needs an exact match against a `/`-segment of the name, so descriptive chips like "What S.H.I.E.L.D. actually is" still need an explicit `characterId`. The user has decided **not** to do that pass.
- The screen is called **Database**, not "Character Database", a label that no longer suits half of it. "Reference Database" was tried and rejected.


- `description`. 1 to 2 sentences at introduction/premise level. Never twists, deaths or late turns.
- `titles`. Single-line array of entry ids in narrative order; powers the "Browse by film or series" cast filter, which is collapsed behind a spoiler warning. Unreleased titles excluded.
- `phases`. Map of phase id → paragraph. Full spoilers for *that* phase are fine; never leak a later phase into an earlier entry.
- **Format: one film per line, each opening with the full title and a colon.** `"Iron Man: kidnapped in Afghanistan…\nThe Incredible Hulk: one scene at the end…"`. The lines are real `\n` characters in the JSON string, and `.phase-record-body { white-space: pre-line }` in `app-tweaks.css` is what renders them as separate lines. Films go in narrative order within the phase. All 288 paragraphs were converted to this in August 2026; a paragraph with no newline is either a single-film phase or something that got missed.
- **Use the film prefix even when the character does not appear in it.** "Hawkeye: she does not appear, but the series runs on her death." is right; a bare paragraph explaining the absence is not. Natasha's Phase Four, T'Challa's Phase Five and Pietro's Phase Four are the worked examples.
- **Every film in `titles` should be named in that phase's paragraph.** 58 were missing before the August 2026 pass, most of them cameos and post-credits scenes that the prose had skipped: every Guardian is credited in Love and Thunder, Riri's own series was absent from her file, both Maximoff twins were missing the Winter Soldier post-credits cell. Not every gap is real, though. Fury's early films are covered collectively rather than one line each, which is fine.
- **Moving a film between phases silently breaks character files.** A character's `phases` key is the phase the paragraph is *filed under*, not the phase the film is in, so re-bucketing a title leaves every mention of it showing on the wrong row, one phase too early or late. That happened to 45 paragraphs when Captain Marvel, the Ant-Man films, Wakanda Forever, Love and Thunder, Quantumania, the Holiday Special and Deadpool & Wolverine were moved. **After any re-bucketing, re-check** that each `phases` key matches where its film now lives, and that `titles` is still in narrative order. Fixing it is not a blind key rename: if a paragraph already exists at the destination the two must be merged, oldest film first, or one silently overwrites the other.
- The file page shows **all six phases** for every character, so the list itself reveals nothing. Row state is driven by the **user's own progress**: brass `has-record` for a phase they've finished, crimson `is-unseen` with a "NOT SEEN" chip otherwise.
- Roster threshold: somewhat-important through really-important. Recurring side characters in, one-scene cameos out.
- `image` → `public/img/characters/<id>.<ext>`. Portraits are full colour (greyscale was removed). `imagePosition` (CSS `object-position`) shifts the square crop. Use `"top"` for tall portraits rather than re-cropping files. Most images came from the MCU Fandom wiki; note their served files are often WebP regardless of extension.
- **A portrait shows the earliest form of the character, so the grid spoils nothing.** The user's rule, 10 December 2026, with their examples of Jane Foster as Mighty Thor, Ross as Red Hulk and Sam as Captain America. The grid shows every face at once to a reader who may have seen only Phase One, so a later costume or power gives away who somebody becomes. That pass replaced Bucky (the Winter Soldier, now Sergeant Barnes in The First Avenger), Wanda (the Scarlet Witch costume, now Civil War), Monica and Cassie (powers and adult suits, now the children from Captain Marvel and Ant-Man), Jane (Mighty Thor), Valkyrie and Nebula (later films), Groot (adult and baby side by side, which gives away the end of Guardians of the Galaxy), Shuri (in the Black Panther suit), Layla (as the Scarlet Scarab), Joaquin Torres (as the Falcon), Red Skull (hooded on Vormir), Zemo (the purple mask), Bob (as the Sentry), John Walker (now as Captain America, which is how he is introduced) and Victor Timely, plus Killmonger, whose file had been a comic-book panel. The new files got the same treatment: Zola as a man and not a computer, Darren Cross before Yellowjacket or MODOK, Sterns before the Leader, Rumlow before Crossbones, Obadiah Stane without the Iron Monger suit, and Franklin Richards as a baby, because the toddler picture is from the mid-credits scene. Janet van Dyne was left on the Quantumania poster, since her return is the premise of Ant-Man and the Wasp and not a change of form.
- **Fetching a wiki image needs no page load.** A file's CDN address is built from the MD5 of its name with spaces as underscores: `https://static.wikia.nocookie.net/marvelcinematicuniverse/images/<h[0]>/<h[0..1]>/<File_name>/revision/latest/scale-to-width-down/600`. File names come from the wiki API run inside a wiki tab with `javascript_tool` (`list=allimages&aiprefix=...` or `list=search&srnamespace=6`), and the infobox picture is the `image =` parameter of `action=parse&prop=wikitext&section=0`. Judge candidates from a contact sheet rendered with headless Edge, never from the file name: "Shuri - Black Panther.jpg" is Shuri in the suit, "The Void.png" is Sentry's Void and not Loki's, and "Arnim Zola.png" is the computer.

### "Currently watching" flags

Up to 2 units can be flagged, and the ids live in the browser save under the `_watching` key. `validateSave()` enforces the cap of 2 on import. A fixed corner dock shows a chip per flag on every screen except the menu, which already has the flags as full-size resume cards, and the label is dropped when two are flagged so both fit. `showScreen()` re-runs `renderNowWatching()` for that reason. The dock's `display: flex` used to beat its `hidden` attribute, so with nothing flagged an empty crimson-edged pill sat in the corner, full width on a phone, until a `[hidden]` rule was added on 8 December 2026. Flagging is a detail-page button plus the round flag button on each phase-list row. Flagging a third drops the oldest.

**Phase-list rows** (rebuilt 8 December 2026) end in two round buttons with a label under each: a flag labelled "Watching" that fills crimson when on, and a check labelled "Mark watched" that fills brass and reads "Watched" when on. The check on a series ticks or unticks every episode (`setSeriesWatched()`) and moves a flag on any of its episodes past the series. The user's rating, when there is one, sits to the left of the flag in brass. The Watched stamp and the small pin the buttons replaced are gone. Under the title, only a series has a line, "3 of 9 episodes". The watching row is tinted from the left, `rgba(224,86,74,.16)` at 0% and `.07` at 50%, fading to the plain row colour by 88%. On a phone the buttons drop under the title.

Marking a flagged unit watched **auto-advances** the flag to the next unwatched unit in global narrative order. That is `nextUnwatchedAfter()`, which walks `flatUnitIds()` and skips anything carrying `released: false`. Marking anything watched with no flags set bootstraps one. Unwatching never touches flags.

### Series pop-up

Episodes have checkboxes (`.ep-check`) so you can tick them without leaving; `.season-mark` bulk-toggles a season and **needs `stopPropagation`** since it sits inside the header button. Ticking anything redraws the phase list behind the modal. **Single-season shows render their episodes directly with no accordion**, and the bulk toggle moves to the `.episodes-head` heading.

### watchFor → character linking

Tags render as links to `#/character/<id>` when they resolve. Order: an explicit `characterId` always wins; otherwise any `/`-segment of the name (parentheticals stripped, case-insensitive) matching a character's name. Unmatched names (concepts like "The Tesseract") stay plain chips on purpose.

**Linking only happens in the chip row.** The card headings inside the brass and crimson panels are plain text, so a card carrying `nameIsSpoiler: true` never renders a link at all and its `characterId` is documentation only. It still earns its place, because `npm run check` uses it to enforce that the character lists the title in `titles`. A reader who opens the spoiler panel and reads about Mephisto or Zeke Stane cannot click through to their files, which is a few lines in `deepDivePanelHtml` if that is ever wanted.

## Writing style

This applies to every bit of text that ships in `public/data/*.json`. It does not apply to chat messages.

The user is rewriting the whole tracker by hand because the original text was obviously AI-written. Text that reads like AI gets thrown out. The voice to match is Captain America: The First Avenger, Iron Man, Iron Man 2, Thor: The Dark World, Guardians of the Galaxy, and Loki: Season 2. Read them before writing anything new.

### The voice

- Write plain and informative, the way a fan would explain the film to a friend who has not seen it. Some fun is fine when the chance comes up naturally, like the opening of the "Why it matters" section on Captain America: The First Avenger, and especially when the user asks for it in their prompt. Don't force it.
- Say what happens and why it matters. Say it once, in plain words, and don't leave it for the reader to work out.
- Descriptive detail is good. "A red liquid power source" and "a white three piece suit" are facts. Evaluative words are not wanted (stunning, incredible, iconic, masterful).
- Link sentences with plain connectors like "after that", "by the end", "because of this", "for once". Vary how sentences open, and never start three in a row the same way.
- Mix sentence lengths. Mostly normal sentences. No strings of tiny fragments, and no sentence that runs on for five clauses.
- Starting a sentence with "and" or "but" is fine. Casual grammar is fine.
- Write plots in present tense, like the Phase One plots.

### Hard rules

- No em dashes. Use a comma, a full stop or brackets. `npm run check` counts what's left.
- No colons in prose. Setup, colon, payoff is one of the clearest AI tells. Write two sentences instead. `npm run check` does not catch these.
- No "not X, but Y" or "not just X, it's Y" constructions. This includes the two-sentence version ("Not a weapon. A recording of..."). Say what the thing is.
- No "rather than". Banned outright, not only when the contrast is fake. A survey in October 2026 found it in 4 of 6 Phase One entries, 5 of 6 in Phase Two and 10 of 11 in Phase Three, which is what made it obvious. There is always a plainer way to say the thing.
- No groups of three out of habit ("Not enhanced, not powerful, and he wins"). Use the real number of things.
- No "X and also Y" constructions.
- No rhetorical questions. No fake engagement ("Let's take a look", "Buckle up", "Join me").
- No intensifiers: absolutely, totally, completely, incredibly, extremely, utterly, truly, deeply.
- No bold, italics or emoji inside data text.
- Straight quotes and apostrophes only. No curly ones.
- **American spellings and American vocabulary. The user is American.** Recorded 9 November 2026, after they noticed the assistant had been writing British and asked for it undone. The original AI pass wrote British throughout and nobody caught it for months, so the backlog is real: about 200 instances across both data files, led by organisation 34, armour 27, programme 15, recognise 13, neighbour 9, centre 8, defence 7, realise 7. Vocabulary counts too, so apartment and not flat, fries and not chips, on Sunday and not on the Sunday. Watch the false positives before any sweep, because Jean Grey, Sara Grey, the Human Torch and The Guardians of the Galaxy Holiday Special all match a naive find and replace and none of them may change. Accented characters are fine; both files carry them already.
- Spell out full titles on first mention in a field. "Spider-Man: Homecoming", not "Homecoming".

### What the user deletes on sight

1. **A clause tacked onto a fact that re-frames it instead of adding to it.** This is the note the user gives most. It comes in three shapes.
   - Commentary about the film as a film: "which people still argue about", "and the film refuses to simplify either".
   - Telling the reader what to conclude: "which is the whole argument of the film in one line", "is a good measure of him".
   - Big claims nobody can check: "half of Phase Four is people arguing over what he left behind".

   The test is to delete the clause and see if a fact went with it. If not, it stays deleted. Don't over-apply this, though. Stating significance plainly is fine. "This cameo brings Charlie Cox's Daredevil into the main timeline" is a fact and belongs in the text.
2. **Opinions and reviews.** "The car journey is the best scene in the film." "Widely rated one of the best villains in the run." "The villain most people name first." The tracker describes films, it does not review them. No "fans say", "many consider" or "critics noted" either.
3. **Literary tics.** A compressed setup that lands on a dry ironic beat ("he gives EDITH away to the first one who asks, and the last act is him taking it back"). Clipped fragments used for effect ("Beck is lying." / "Not just his identity. Him."). Punchline one-liners ("He is not exaggerating."). Metaphors standing in for facts ("He is Tony's fear given a body", "this scene is load-bearing").
4. **A bare one-line fact dropped on its own.** "Frigga dies here" was cut. Give the fact a full sentence that connects to what is around it.

   **A long sentence split at its nearest full stop lands here too, and this is the most frequent way it happens.** `npm run prose` flags anything over 32 words, and splitting is the cheapest way to clear the flag, so it is the one that keeps getting reached for. What it leaves behind is a stub. The Ms. Marvel `orderNote` came back as "There is a genuine argument about whether Secret Invasion or The Marvels comes first. There is none about this series." and "...at the point The Marvels has reached. Read it as a jump forward." Neither stub carries a fact of its own. Both point back at the sentence before instead of naming anything, and a paragraph of them reads as a list of fragments with no organisation, which is how the user described it.

   Rewrite the passage instead. A small point usually belongs **inside** the sentence that already names the things it is about, and an instruction to the reader ("read it as a jump forward") is a re-framing clause by rule 1, so it goes. Two sentences replaced four here, and said more:

   > The series runs through the fall of 2025, so it comes before both Secret Invasion and The Marvels, whose order against each other is the part people actually dispute. The post-credits scene is the exception, because it is the same moment The Marvels opens on, about a year after the rest of the series.

   **Do not let this turn into a ban on short sentences.** "He does not die." "That is Thanos." "He survived." "It is Loki." are all approved, and a `future` payload opening on a short declarative is the house voice. A survey found 86 short sentences opening on a pronoun across `movies.json` and about three of them were stubs, so no mechanical check can separate the two. The test is whether the sentence carries a fact of its own.
5. **Fancy wording where plain wording works.**
   - "the equipment Project Rebirth runs on" became "the equipment for Project Rebirth"
   - "Bucky Barnes and Peggy Carter arrive alongside him" became "are also introduced alongside him"
6. **Going bare when told to trim.** The user edited colour back into Thor: The Dark World.
   - "The Aether is introduced" became "The story centers on the Aether, a red liquid power source"
   - "Loki's real feelings surface for once" became "For once, Loki's genuine grief and feelings break through his usual deceptive performance"

   Descriptive adjectives and connectors are wanted. Re-framing clauses are not. Those are different things.
7. **Rhetorical scaffolding.** "Notice how erratic he is, and then notice what he actually delivers: he builds..." lost the whole middle and became two plain sentences. Give an instruction once, then state the facts.

### Patterns the user found in finished entries

The user went back through entries, including ones already marked done, and found these. They are patterns, not phrase bans. Swapping in a synonym ("takes it and runs" for "runs with it") is the same mistake.

1. **Abstract things that move.** Ideas, films, scenes, facts and stories do not arrive, run, land, lean, stand, reach back or pick things up. Only people and physical things do.
   - "Natasha Romanoff arrives as Black Widow, and a much clearer picture of how S.H.I.E.L.D. operates arrives with her."
   - "This film picks that up and runs with it."
   - "Two things do reach back."
   - "the whole series lands on..."
   - "It leans on the collapse of the organisation..."

   Make a person or an event the subject instead. "Natasha Romanoff is introduced as Black Widow. Through her, we see much more of how S.H.I.E.L.D. works." Literal movement is fine. "Thor lands in New Mexico" is a fact.
2. **Empty closing tags.** A short, vague add-on at the end of a sentence that sounds like it means something but names nothing. It usually points back at "it", "there" or "him".
   - "Runs alongside Iron Man rather than after it, and takes nothing from it."
   - "and leaves it there"
   - "which is what the five years later cost him"
   - "ever since", as in "the Celestials have been making stars, planets and life ever since". Grammatically fine, which is why it slips through, but it is a stock AI closer and it does the vague-trailing-phrase job. Say how long, or say what happened in the meantime. The Eternals line became "over millions of years the Celestials made the stars, the planets and every living thing". **There are 14 of these left in `movies.json` and 2 in `characters.json`**, most of them in entries already approved, so they belong to the final sweep and not to the entry in hand.
   - **"nobody" opening the clause that closes a sentence**, as in "a supply nobody knew about", "a town nobody outside can remember exists", "a book nobody bought". Same shape as the rest of this list, except the vague word sits at the front of the trailing clause instead of the end. Say who, or say the fact straight: "Talokan turns out to have a supply nobody knew about" became "Talokan turns out to have a second supply", and "hidden from the surface world until now" replaced "nobody on the surface knew it existed". The word is **not banned** and mid-sentence uses are fine ("when nobody is watching", "the surgeon he goes to when nobody else will have him"), but prefer an alternative where one exists. **22 of the trailing kind are left, 14 in `movies.json` and 8 in `characters.json`**, all in approved entries, so they go in the final sweep. `npm run prose` reports them as NOBODY.

   Either cut it or say the actual fact. "Which is what the five years later cost him" should just say what happened. "In Avengers: Endgame, his whole family disappears in the Snap." The information is fine. Hinting at it instead of saying it is the problem.
3. **"Rather than" contrasts.** Describing something by what it is not. "Runs alongside Iron Man rather than after it." "As a consultant rather than as a member of anything." This is a cousin of the banned "not X, but Y", and it is now a hard rule above. Say what the thing is.
4. **Announcing instead of saying.** A sentence whose only job is to set up the next one. "Two things do reach back." "One thing worth knowing." "One piece of housekeeping." Cut it and start with the first real fact. Watch for the emphatic "do" or "does" ("two things do reach back", "he does survive"), which fakes a contrast with something nobody said.
5. **Vagueness that makes the reader fill in the blank.** AI leaves gaps and trusts the reader to close them. Name the thing instead. The Shang-Chi context read "Nearly everything in this film is new. The characters, the setting and the mythology all start here", where "here" was doing work that "in this film" should do, and the fix was to merge the two sentences so the vague word was never needed. Watch for "here", "this", "that" and "those" standing in for something that has not been named, and for filler nouns like things, elements, aspects and stuff. Also watch for a whole sentence that gestures at something without saying it, as in "Two scenes at the end point somewhere" or "it goes somewhere stranger than that".

   **The mechanism, diagnosed 7 November 2026 after the user raised this for the fourth time.** Every instance is one operation. A fact has a subject, a mechanism and a relation between them, and the shortest true version of the sentence keeps only the relation. Brave New World came back with five in one entry, and they are all the same move:
   - "The opening is late 2026 and the rest runs through 2027" dropped the **subject**, so nothing in the sentence says what "the rest" is. It became "The opening of the movie is set in late 2026, but most of it takes place in 2027."
   - "Joaquin Torres, Bucky Barnes and Isaiah Bradley all come out of that series" dropped **what the reader is meant to do with the names**. It became "are all important characters to remember from that series".
   - "that hunt cost him his daughter Betty" dropped the word **relationship**, which left it reading as though she died.
   - "left there when the Eternals stopped the Emergence" dropped the **mechanism**, which is that Sersi turned Tiamut to stone.
   - "Mining rights are what the treaty is about" dropped the treaty's **introduction**, so it arrived in the card from nowhere.

   **It keeps happening because of word count.** `npm run prose` flags sentences over 32 words, the card rule asks for short cards, and deleting the noun is the cheapest way to get shorter while staying true. That is the same failure as the split stub in rule 4 above, a mechanical target met by the wrong operation. **When a passage has to get shorter, cut a whole fact. Never compress a fact into a gesture at the fact.**

   **The user's answer when this diagnosis was put to them, 7 November 2026.** They said it made them want to delete the script, and that it must not be used as a crutch. The 32-word flag was never their instruction. What they had complained about was that every card in one spoiler section was long when it did not need to be, which is a point about content and not about length. Their rule is to cut information the card does not need, as long as the cut cannot cause a misunderstanding and does not wreck the sentence, and to leave a sentence long when the information is that important. Two checks catch it before the user has to:
   - **Every sentence names its own subject.** If a sentence leans on a noun the reader has to carry in from the sentence before, or from the card's chip name, write the noun again. "Ross unveils it as adamantium" leaned on the chip; "Ross unveils the element found inside Celestial Island as adamantium" does not.
   - **A bare "the" where "this", "that" or a name belongs.** "the right opener for the phase" should be "this phase", "the team has not existed since Endgame" should be "that team", "three years into the job" should name the job. The article is the smallest version of the same habit, reaching for the least specific word that is still true, and the user flags it as an AI tell on its own.
   - **A bare "the" where a possessive belongs, which is the most common form of it.** Raised again on 9 November 2026 after the rule above failed to stop it. "a device on his wrist and the arm in a sling" should be "his arm", and "he says he has dealt with the rage" should be "his rage". The owner is already named in the sentence, so dropping the possessive buys nothing and reads a half-step more formal, which is exactly the detached register the user keeps cutting. 33 instances were in four entries that had already been through a writing pass. Leave the article where the thing is genuinely shared or already definite ("the shield", "the name She-Hulk", "punches him in the face"), and use the possessive wherever the noun belongs to somebody in that sentence.
6. **Sentences and clauses that end on "it", "them" or "that".** The same vagueness, in its most common shape. Ending on the pronoun is what makes the reader do the work, and it is almost always avoidable, so name the thing instead. The Eternals pass had eleven of these in one entry. "sends a team of Eternals to guard the life growing on it" became "to guard the life on the surface", "Arishem made these too" became "Arishem built the Deviants as well", "a voice off screen asks whether he is ready for it" became "asks whether he is really ready", and "Ego tells Peter Quill that he is one" became "Ego introduces himself to Peter Quill as a Celestial". A pronoun whose subject is named in the same sentence is fine, so "the Mesopotamians make a god of him" stays. There are millions of ways to structure a sentence, and the structure does not have to be that one.
7. **Critic vocabulary.** Words about how the franchise is built, instead of what happens in it. The reader wants the story, not the engineering.
   - Avoid: the run (as in "the best villain in the run"), thread, lands (as in "the series lands on"), leans on, stands as, deliberate or deliberately, fresh (as in "worth having fresh"), runs with.
   - Watch for overuse: picks up (as in "picks up right after Civil War"), built on. These are normal phrases a person would say once. They read as AI when every entry uses them.
8. **"The one who" standing in for a person's name.** Caught by the user on 29 November 2026. "the one who becomes the God of Stories", "the man who built the TVA", "the one who grabbed the Tesseract", "She is the one who takes Loki and Sylvie to the Time-Keepers". The construction is ordinary English, which is why it spreads, and the user's complaint is frequency rather than grammar. It appears far more often than a person writing by hand would ever reach for it, and there are many other ways to build the sentence. Name the person, or drop "the one" and leave the relative clause attached to the noun that is already there: "the 2012 version of Loki from The Avengers, the one who grabbed the Tesseract" became "...from The Avengers, who grabbed the Tesseract", and "where they meet He Who Remains, the man who built the TVA" became "...He Who Remains, who built the TVA".
   - **"The one" counting a single thing is fine and is not what this is about.** "the one thing that actually works", "the one Scott Lang dealt with in Quantumania", "one of the variants he was afraid of" all stay.
   - **About 58 of the person-label kind are left in `movies.json` and about 36 in `characters.json`**, so they belong to the final sweep and not to the entry in hand. `npm run prose` reports them as THE-ONE. The check cannot tell the two senses apart in every case, so "the one that matters" flags and needs a human, the same way COLON does with film titles.

### Words and phrases to avoid

From Wikipedia's "Signs of AI writing" guide plus what the user has already cut. Using one of these once is not a crime, but each one is a flag.

- **Puffing up importance:** testament to, stands as, serves as, plays a vital/key/pivotal role, crucial, key turning point, watershed, landmark, iconic, legendary, lasting/enduring legacy, profound, indelible, leaves a mark, cements, solidifies, underscores, highlights the importance of.
- **AI vocabulary:** delve, tapestry, intricate, nuanced, multifaceted, interplay, compelling, resonate, showcase, foster, bolster, embark, unravel, grapple with. "Journey" and "navigate" only when literal. "Realm" only for the nine realms and the Quantum Realm.
- **Editorializing:** it's worth noting, it's important to remember, notably, interestingly, importantly, remarkably, unusually for a superhero film.
- **Essay transitions:** moreover, furthermore, additionally, in addition, that said, in summary, overall.
- **"-ing" tails that add an opinion to the end of a sentence:** ", highlighting...", ", underscoring...", ", cementing...", ", reflecting...", ", setting the stage for...", ", paving the way for...".
- **Trailer and cliché plot talk:** from the shadows, comes to a head, quietly (as in "quietly building"), looming threat, shocking, sets the stage, lays the groundwork, the stakes have never been higher.
- **"The film" doing human things:** the film argues, the film refuses, the film insists, the film is careful that. Describe what happens on screen instead.
- **Stock phrases the user has banned:** go in cold, dive into, unleash, game-changing, runs through, come out of, on the table, turns up. The last four were banned on 7 November 2026 as vague verbs standing in for naming the thing, and `npm run prose` flags all of them.

### Field rules

- `summary` is one spoiler-light sentence. No ordering or release notes in it. Those go in `orderNote`.
- `beforeWatch.context` is orientation, not a second summary. When it is set, what state the characters are in, what format surprises to expect.
- `deepDive.plot` is a real recap in order, roughly the length of the Phase One plots, with no paragraph breaks. Introduce people normally ("Stephen Strange, a surgeon, ..."), not newspaper style ("Brilliant but arrogant surgeon Stephen Strange").
- `significance` says what the title adds to the bigger story, plainly. It should not open on a bare one-liner.
- `orderNote` says why the title sits where it sits. After any reorder, re-read every `orderNote` in that phase.
- **`watchFor` is preparation for later titles, not a character summary.** A full account of somebody belongs in the character database, and the user has said this more than once. A card earns its place by what the reader needs to carry into a later film or series, so some fun detail is fine but a minor character gets a short card even when there is plenty that could be said. Namor's card lost "his people worship him as the feathered serpent god K'uk'ulkan" on those grounds. Ms. Marvel's first pass gave Muneeba and Yusuf Khan 52 words of family backstory that goes nowhere after this series, longer than Kamala's own card, and the user cut it to "Muneeba is the stricter of the two and Yusuf is the softer of the two." On the same pass the user replaced Bruno working out what the rift would cost with Bruno finding out Kamala is potentially a mutant, because only one of those matters later. Card length is not a ranking, but a card longer than the lead's is a sign it has become an info dump. **Length is governed by what the card needs to say, not by a target.** Cut the information the card does not need. Do not cut words out of the information it does need.
- `watchFor` payloads each stand alone. `future` never continues a sentence from `thisFilm`. They render in separate panels and most readers open one or neither, so each has to make sense on its own. Write "Passing through Wanda's barrier is what gives Monica her powers", never "Those crossings are what give her powers".
- **When the user gives you draft prose, it is a brief, not raw material.** Keep their structure, their lists, their direct address to the reader ("If you have any Marvel knowledge at all you may recognise the surname") and their "we meet / we get introduced" framing. Fix spelling, names, em dashes and repetition. But don't transcribe it either. If three sentences in a row start with "We also", vary the openings and keep the content plain, the way the Phase Four entries do (`Introduces...` / `It also brings back...` / `Most of the series is...` / `By the end...`).

### Example

Bad (from the old Black Panther entry):
> T'Challa's cousin, abandoned in Oakland after his father was killed by T'Challa's. His grievance is legitimate and his method is not, and the film refuses to simplify either.

Good:
> Erik is T'Challa's cousin. His father N'Jobu was killed by T'Challa's father, T'Chaka, and Erik was left behind in Oakland as a child. He comes to Wakanda to take the throne and use its weapons to arm oppressed people around the world.

The bad version uses a re-framing clause, "the film" doing human things, and a verdict instead of facts. The good one just says what happened.

### Before you hand text back

Run the `writing-check` skill on every field you wrote or changed. Its mechanical half is `npm run prose <entry-id>`. Wikipedia's guide makes the point that these words and patterns are signs of a deeper problem, not the problem itself. Swapping out "pivotal" does not fix a plot that is three sentences long and vague. Thin content and wrong facts matter more than any single word.

## Content conventions

- `summary`. One spoiler-light sentence; anything more revealing goes in `deepDive.plot`.
- Only add month/season precision to `inUniverseSetting` when confirmed.
- `postCredit.skipNote` is rare and deliberate.
- `spoils`. Slash-separated, and each segment should be an **exact entry title** ("She-Hulk: Attorney at Law/Echo"), since the tag is what tells the reader which title they're about to have spoiled. `Loki` is the one established shorthand. A film that isn't in the tracker (the Netflix Daredevil series, the Sony Spider-Man films) can be named in the prose but must not go in the tag. Daredevil: Born Again and Wonder Man became entries on 8 December 2026, so they may now go in a tag. `npm run check` fails on any part that is neither an entry title nor `Loki`, since 8 December 2026, because the future-spoilers bar counts unseen titles from these tags and a typo silently drops out of the count.
- When editing `public/data/movies.json` programmatically, use `npm run splice <entry.json>...` (`scripts/splice-entry.js`). Each argument is a file holding one complete entry object including its `id`, and the script swaps that entry out in place. It exists because of two hazards that have both bitten this project. Entries are **not** uniformly formatted (hand-edits have left some as `},{` on one line), so bounds must come from brace-matching out from the nearest `{` before `"id"`, never from assuming a newline. And writing the file back with `JSON.stringify` reformats every line, which once turned a 29-line change into a 979-line diff; the script re-collapses the `art` blocks and the one-line `watchFirst`, `titles`, `optionalViewing` and `aliases` arrays afterwards. If you do hand-edit, insert new keys **before** the `summary` line, because on unreleased entries `summary` is last and has no trailing comma.

### Going public

Added 10 December 2026, ahead of posting the site on Reddit.

- **Link previews.** `index.html` carries Open Graph tags and `twitter:card`, so a link pasted into Reddit, Discord, iMessage or X shows a card. Crawlers need absolute URLs, so `og:url` and `og:image` name `https://mcufieldlog.netlify.app/`. Change both if the site moves to its own domain. The 1200x630 image is `public/assets/og-image.png`, rendered with headless Edge from `scripts/og-image.html`, which has the command at the top. It uses the site's own look (the wordmark, a brass rule, phase numerals in the status colours) and never Marvel artwork. Regenerate it; don't hand-edit it.
- **Report a mistake.** A link in every footer opens a `<dialog>` holding a Netlify Forms form (`name="report"`). The form has to sit in `index.html`, because Netlify finds forms by reading the deployed HTML; `openReport()` and `bindReport()` in `app.js` only fill in the page and send it with `fetch`. It records which page the reader was on ("Eternals (#/watch/eternals)"), their message and an optional contact, with a `bot-field` honeypot against spam. Submissions land in the Netlify dashboard under Forms. **Form detection has to be switched on in Netlify** (Site configuration, then Forms), followed by a redeploy, before anything arrives. On the dev server the form logs what it would have sent and says nothing was sent. Send is white, not brass, because brass means watched.
- **Visit counting is GoatCounter.** It sets no cookies and sends nothing about the reader or their save. `GOATCOUNTER_CODE` in `app.js` is `'isahah'`, the user's GoatCounter site (isahah.goatcounter.com), set 10 December 2026; an empty string switches counting off. It never runs on localhost. Each hash route counts as its own page (`/watch/eternals`), and `COUNTED_CLICKS` lists the clicks counted as events: mark-watched, flag-watching, open-plot, open-spoilers and search, plus report-sent from the form. Only switching something on counts. The listener runs in the capture phase so that it reads a button's state before the button's own handler redraws it.

## Licensing / legal posture

- TMDB free tier is **non-commercial**. Ads, affiliate links or donations would require a separate commercial agreement with TiVo. The user has decided to keep it free.
- Attribution is mandatory and lives in the footer. The **official TMDB logo** must be used as a file, never redrawn. TMDB's `blue_short` SVG sits at `public/assets/tmdb.svg`, sized by `.tmdb-logo` in the handoff stylesheet and never recoloured or filtered.
- Character portraits are studio stills sourced from fan wikis, the same posture as comparable fan trackers. Fine for a free project; would need revisiting if monetised.

## Workflow

- **Always ask before committing.** Pushing needs its own separate ask.
- The user's own small content tweaks (image swaps, data edits) don't need their own commit, so let them ride along.
- **Anything that marks titles watched writes to the real browser save.** `data/progress.json` is no longer touched, so backing it up protects nothing. Export a copy from the menu before any test that writes progress, and import it back afterwards.
- The user welcomes unprompted suggestions, so offer them.
- **The MCU Fandom wiki is the other source, and it works.** `marvelcinematicuniverse.fandom.com` has an **Appearances** list on every location, organisation and character page, broken down by film and series, plus per-scene history sections. It caught three scenes missed from the location files (Bruce and the Ancient One at the 2012 Sanctum in Endgame, the Thor: The Dark World mid-credits being on Knowhere, Doctor Strange passing through the Quantum Realm), corrected where the Shang-Chi mid-credits scene happens, and cut S.W.O.R.D. and the Kree Empire down to their real size. **WebFetch 402s on that host**, use the browser tools (`preview_start {url}` then `javascript_tool` to pull `<h2>/<h3>` sections). Roughly a third of page loads fail and succeed on a straight retry. It is fan-edited, so it beats recall but is not authoritative, and its prose is never copied.
  - **Its biography sections mix film canon with tie-in comics and one-shots, and the prose does not flag which is which.** Only the citation number does. The Arnim Zola page states that Peggy Carter drugged the guards at Castle Kaufmann to free Erskine before the war, which is not in The First Avenger at all; it traces to *Captain America: First Vengeance*, a prelude comic. Check the reference before using a detail that you cannot place in the film yourself.
  - **Its post-credits tables list scenes that merely follow a film, which is not the same as being in it.** The Banner and Doctor Doom scene is filed under "Following the events of Spider-Man: Brand New Day" and reads exactly like that film's tag. It is not in the film at all, it is an extended look shown with the Avengers: Endgame re-release, and the user had to catch it after it had already gone into the entry and into Banner's character file. A scene needs a citation to the title itself before it can be written as that title's content.
  - The **Appearances** list is the reliable part, but read the qualifiers: `(mentioned)`, `(logo)`, `(flashback)`, `(corpse)` and `(photo)` are all listed as appearances and rarely justify a line. Entries under an *Alternate Universes* heading are variants, not the main-timeline thing.
- **Verify against TMDB rather than recall for anything checkable.** The project has a key in `tmdb.key` and every entry has an `art.tmdbId`, so episode titles, air dates and overviews are one fetch away: `https://api.themoviedb.org/3/tv/<id>/season/<n>?api_key=<key>`. This is not theoretical. Echo had four of five episode titles invented, Agatha All Along had eight of nine wrong *and shifted by one*, so nine episode plots written from those titles were all mis-assigned. Thor: Love and Thunder carried the Guardians Holiday Special's `tmdbId` and rendered its poster. Audit the whole file, not just the entry in hand, all three were found by sweeping every series and every id at once.
- **Only correct what you are certain of; collect the rest into a list for the user.** Their instruction, after the Echo and Agatha errors. A confidently wrong "fix" is worse than leaving the original. This has already paid off twice: Pepper was credited in Civil War and does not appear (removed), Happy was credited and does appear (kept, line added).
- **No paragraph breaks in `deepDive.plot`.** Decided August 2026 and settled. The Deep Dive body has no `white-space: pre-line`, so `\n\n` collapses silently; enabling it would be a CSS change affecting every body on every entry, and no existing entry has breaks, so a partial pass would look worse than none. Plots are read start to finish, unlike the character phase records that `pre-line` exists for.
- **Do not put `\n` inside a `node -e` string in the shell.** Git Bash mangles the escape into a raw newline, which is invalid inside a JSON string literal and breaks the whole data file. It happened twice. Write the script to a file and run it with `node <path>` instead.
- **Do not build a staging entry with a shell heredoc either.** The Bash tool wraps whatever it runs in `bash -c '...'`, so the first apostrophe in the content closes that quoting and the whole command dies on `unexpected EOF while looking for matching '`. Entry prose is full of them (`master's degree`, `Hank's wife`, `an old man's basement`), so this fails every time and the error points at a line number in the middle of the JSON, which makes it look like a syntax problem in the data. It happened on both the Doctor Strange and the Ant-Man entries. Write the staging file with the Write tool, or have a `node` script build the object and `JSON.stringify` it to disk. The same trap applies to `sed -i 's/.../.../'`, so prefer double quotes there.

## Where the content rewrite has got to

### State

- **Phase One** is finished.
- **Phase Two** is finished.
- **Phase Three** is finished (commit "Finish Phase Three").
- **Phase Four** is finished, including Shang-Chi, which moved in from Phase Five.
- **Phase Five** is finished, all eleven, and was re-sequenced on 9 November 2026 into Eternals, She-Hulk, Love and Thunder, the Holiday Special, Guardians Vol. 3, Moon Knight, Wakanda Forever, Ironheart, Ms. Marvel, Secret Invasion, The Marvels. That move cost nothing in `characters.json`, because the two blocks that swapped have almost disjoint casts, so zero `titles` arrays and zero phase-5 paragraph line orders broke. Only one `orderNote` needed fixing. **Guardians Vol. 3 is set in 2026 and sits ahead of four entries set in 2025**, which the user chose deliberately; the phase list prints no year at all, so it never shows there.
- **Phase Six** has had **The Fantastic Four: First Steps**, **Captain America: Brave New World**, **Thunderbolts\*** and **Spider-Man: Brand New Day**. VisionQuest, Avengers: Doomsday and Avengers: Secret Wars have not, and the last two are unreleased. VisionQuest is `wip: true` since 10 December 2026. **Daredevil: Born Again** (both seasons, one entry, between Brave New World and Thunderbolts\*) and **Wonder Man** (between Thunderbolts\* and Brand New Day) were added on 8 December 2026 as `wip: true` placeholders with a one-line summary each, which the user will rewrite. Order is now First Steps, Brave New World, Born Again, Thunderbolts\*, Wonder Man, Brand New Day, VisionQuest, Doomsday, Secret Wars. No `orderNote` needed changing for it.

**A final look-over was applied on 9 December 2026.** The user went through every phase in a doc of "Was" / "Try" pairs, and all 86 changes across 38 entries went in through `npm run splice`, each matched exactly once against the current text. Three small fixes were made on top of their wording: "in hospital" became "in the hospital", Black Panther's herb sentence names "the herb" instead of ending on "it", and where a Try replaced one sentence of a pair that said the same thing (Ironheart's Mephisto line, Loki: Season 2's opening, Eternals' Starfox card) both sentences went.

**There are no em dashes left in any field the site renders.** The one survivor in `movies.json` sits in a `postCredit.timing` field, which stopped rendering when counts and timing were cut from the design, and the two en dashes are both date ranges.

A cheap way to spot an untouched entry is its shape. The original pass wrote a `plot` of 70 to 110 words, a `significance` of around 30, and two or three `watchFor` cards. A rewritten entry runs 300 to 380, 140 to 215, and seven to twelve cards.

### How the remaining work is ordered

Settled 6 November 2026, replacing the earlier "newest first" plan:

1. ~~Phase Six~~, apart from VisionQuest, Avengers: Doomsday and Avengers: Secret Wars.
2. ~~The Phase Five entries left.~~ Done 9 and 10 November 2026.
3. ~~Phase Two.~~ Winter Soldier and Age of Ultron were done 14 November 2026.
4. ~~The Phase Three entries that never got a pass.~~
5. **VisionQuest, Avengers: Doomsday and Avengers: Secret Wars.** This is where the work is now.
6. **The final run-through.**

The user is publishing around VisionQuest and expects arrivals to check the recent titles, which is why the recent phases still lead. The target is to finish before Avengers: Doomsday, or close to it. Work forward through a phase instead of cherry-picking.

**Nothing goes public until the whole rewrite is finished.** A reader who hits one hand-written entry and one obviously AI-written entry will write the whole thing off, which defeats the point. Treat "is every phase done" as the release gate. On 10 December 2026 the user started preparing the Reddit launch with every released title written except the three Phase Six placeholders (Daredevil: Born Again, Wonder Man, VisionQuest), which show a WIP badge and no AI text.

**The final sweep is a full re-read of `movies.json`, not a pattern hunt.** The counted backlogs recorded above (trailing "it"/"them"/"that", "ever since", trailing "nobody", the 62 "rather than" in 29 entries, and the four terms banned on 7 November 2026, which stood at 52 in `movies.json` and 19 in `characters.json` that day, "turns up" alone accounting for 35 and 14) are a worklist for `characters.json`, where a checklist pass is enough because the user has already approved that prose. For `movies.json` the user wants every entry read start to finish, because a grep finds the phrases and misses the thin content and wrong facts that matter more.

The user writes or corrects the content. The assistant does the structural pass, meaning expanding `watchFor`, splitting payloads, `characterId`, `nameIsSpoiler` and de-dashing, unless asked otherwise. The user then edits on top, so don't be precious about the wording.

### Ordering rules that are settled

- **Re-bucketing inside a phase is cheap. Across phases is expensive.** A move inside one phase is just renumbering `narrativeOrder` and fixing the `orderNote` fields. A move between phases also breaks every character file that mentions the title, because a character's `phases` key is the phase the paragraph is filed under. Moving Shang-Chi from Phase Five to Phase Four needed nine character files changed, and those split three ways. Some paragraphs moved whole. Some had to be **split**, because the paragraph also held a line for a film staying behind. Some had to be **merged** into a paragraph that already existed at the destination. A blind key rename destroys the last group. Two `titles` arrays also needed re-sorting, because the move changed which film came first.
- **The Fantastic Four: First Steps opens Phase Six**, ahead of Captain America: Brave New World and Thunderbolts*, although it was the last of those three to be released. Phase Five ends on cosmic material and this film carries that on, while the rest of Phase Six is grounded and gets more so once Wonder Man, Daredevil and the Punisher titles are added. Nothing can clash with its date either, because the story happens in the 1960s of Earth-828 and never touches the main timeline's calendar. Settled 7 November 2026.
- **`orderNote` fields rot when anything moves, and they rot silently.** `npm run check` does not catch it. After any reorder, read every `orderNote` in the affected phase, not just the entry you moved.
- **`timeSkip` rots the same way, and it rots against `inUniverseSetting`.** Brave New World carried "Roughly a year after Sam takes up the shield" from when the entry was filed as 2025. Correcting the setting to 2027 left the two fields contradicting each other on the same panel, and nothing flagged it. `npm run prose` only reads the prose fields, so change `timeSkip` in the same pass as `inUniverseSetting`, every time.
- **The phase list prints no year.** It printed `year`, the release year, until 8 December 2026, when the user had it taken off; each row now reads FILM, SPECIAL or SERIES plus an episode count. A wrong in-universe year shows only on the detail page's "When this happens" line, so a 2027 entry sitting above a 2025 one is only visible to a reader clicking through in order. Correct a setting because the date is wrong, not because the list would look odd.
- **Phase One in-universe years** are Iron Man 2009, The Incredible Hulk 2010, Iron Man 2 2010, Thor 2010, The Avengers May 2012. This is the user's scheme, it is internally consistent, and it runs a year ahead of Marvel's own timeline book. Do not "fix" it back.
- **Secret Invasion sits before The Marvels.** Secret Invasion ends with Fury going back to space, and The Marvels has him already stationed there. Talos does not appear alive in The Marvels because Gravik kills him in Secret Invasion, so Secret Invasion has to come first.
- **Quantumania's `orderNote` is deliberately provisional.** The user may re-order some of Phase Four once the rest of it is written, so it states the Loki-either-side reasoning and nothing more.
- **What If...? is threaded through `optionalViewing` one season at a time**, so a reader is never pointed at a season that spoils films they have not reached. S1 on Quantumania, S2 on Multiverse of Madness, S3 on Ms. Marvel. Marvel Zombies sits beside S3 there, because it is a spin-off of the Season One zombie episode and Iman Vellani leads it as Kamala Khan. S3 was on Ironheart until 9 November 2026, which had a real argument behind it, since its sixth episode is an alternate-universe Parker Robbins with the Hood's cloak. The user moved it anyway.

### Content rules that are settled

- **`nameIsSpoiler` is the standard tool for cameo and death cards**, not a rarity. If a name in the no-spoilers chip row would reveal that someone turns up, or that they die, hide the chip and keep the payloads. An entry can legitimately end up with more hidden cards than visible ones.
- **`public/data/characters.json` is done.** The files use the one-film-per-line format, carry no em dashes, and name every credited film. The user reviewed them in batches and approved the voice, so treat them as a reference sample rather than prose still waiting on a pass.
- Two defects found in that file are worth knowing as a class of problem. One file opened with a scene the character is not in (Okoye, where her own `titles` already disagreed), and several paragraphs had words dropped mid-sentence or began mid-sentence with no opening clause. There is also **a second AI voice** in about a dozen files, flat past-tense narration unlike the rest (Maria Rambeau, Yon-Rogg, Goose, Ebony Maw, Cull Obsidian, the Collector). That pocket carried the broken sentences, so if more of it surfaces, read it closely.
- A third defect class surfaced in November 2026, which is invented continuity. The Reed Richards file ended "The tag moves the family to the main universe", and the mid-credits scene of The Fantastic Four: First Steps does no such thing. It is Doctor Doom visiting Franklin on Earth-828, and the family reaching the main timeline is set up in the Thunderbolts* tag instead. The film's own `timeSkip` and `orderNote` carried the same invention, so a wrong fact in `movies.json` can be sitting in a character file as well.
- **A cast announcement on its own is not enough for a `future` payload.** The Marvels was written with two, pointing Kamala's Ant-Man line at Kathryn Newton's Cassie Lang and Kelsey Grammer's Beast at the Fox players, both tagged Avengers: Doomsday, and the user cut both with "we can add them after doomsday". Love's payload on Thor: Love and Thunder survived the same test, because that one follows directly from the film's own last scene. An entry with no `future` payloads at all is fine. The "Spoilers for future films" panel then does not render, which is correct and was checked in the browser.

### Known stale data

- **VisionQuest has aired and the entry has not been written.** TMDB has it as ended, one season of 8 episodes, 13 October to 10 November 2026. On 10 December 2026 it was switched from `released: false` (`expectedRelease: "Fall 2026"`) to `wip: true`, so the page no longer calls it unreleased. Its summary still opens "Details are under wraps ahead of release", which is now untrue and is the user's to rewrite. Writing the entry needs the `seasons` wrapper, the `wip` flag removed, and real content. Pull every title and date from TMDB rather than memory, and invent nothing for the episodes that have not aired. That is exactly how the Echo and Agatha All Along errors happened.

## Not yet built

- Overall stats (hours watched, average rating, etc.), the last item from the original roadmap
- Possibly: Fox-era movies, an anime section
