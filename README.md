# Hive Worker Dashboard

A universal dashboard for project-oriented consultants that can be customized with your own AI.

It is one HTML file. It shows your tickets, your to-do lists for the day and the week, one larger workstream, the advice side of the engagement and the documents behind it. It works on a phone and on a desktop, in light and in dark.

Everything in this copy is **sample data** for a made-up client, "Northwind Health (sample)". Nothing on the page describes a real organization, person or ticket.

## Open it

Open `index.html` in a browser. There is nothing to install and nothing to build. The page loads no fonts, scripts or images from the internet.

## Make it yours

Open `index.html` in a text editor and find the script near the bottom. The first thing in it is one block between two comment lines, `EDIT THIS BLOCK` and `END OF EDIT BLOCK`. Change the values, keep the field names.

| Field | What it is |
|---|---|
| `owner` | Your name, shown in the header and the page title |
| `client` | The client or project name |
| `mark` | Two or three letters for the white badge in the header |
| `subtitle` | The line under your name |
| `pills` | The small labels under the header |
| `tickKey` | The name your ticks are saved under |
| `tickService` | Empty by default. See "Optional tick service" |
| `tickets` | One entry per ticket. Each becomes a tile, a sub-tab and a page |
| `ladder` | The steps of the ladder on the Advisory tab |
| `documents` | The rows of the documents list |

A ticket has these fields: `id`, `tab`, `num`, `title`, `st`, `stx`, `pct`, `sum`, `feats` (each with `n`, `w`, `y`), `done`, `now`, `next`, `ev`, `out`. `st` is one of `done`, `now`, `next`, `warn` and sets the colour of the chip; `stx` is the text in the chip.

The to-do lists, the status table and the cards are plain HTML in the panels above the script (Overview, Today, Workstream, Advisory). Edit the text in place. Each to-do line has a `data-k` key: give every line its own key and never reuse or rename one, because the saved tick is stored under it.

The number tiles at the top of Overview are plain HTML too (`data-n`). Update them when your ticket counts change.

Prefer not to edit by hand? `AI-CUSTOMIZE.md` holds a prompt you can paste into your own AI assistant so it fills the block from your tickets.

## How ticks save

Ticks are saved in the browser you tick them in (local storage), under the name in `tickKey`. No server is needed and the page makes no network call. Ticks stay on that browser and that device; clearing the browser's site data removes them.

## Optional tick service

If you want the same ticks on several devices, run a small service of your own and put its base address (scheme included, no trailing slash) in `tickService`. The page then makes two calls:

- `GET /checks?key=<tickKey>` returns the saved ticks as JSON, either `{"state": {"<key>": true}}` or the plain map.
- `POST /check` with a JSON body `{"briefKey": "<tickKey>", "k": "<key>", "state": true, "device": "<short text>"}` saves one tick.

No such service ships with this template. With `tickService` empty, neither call is ever made.

## Files

| File | Purpose |
|---|---|
| `index.html` | The dashboard: styles, sample content and the engine in one file |
| `AI-CUSTOMIZE.md` | A prompt for your own AI assistant |
| `docs/sample-*.md` | Sample documents the documents list points at |

## Private

This repository is private. Treat your own copy the same way: a filled-in board describes a client's work. Keep passwords, keys, personal data and real records out of the page, out of the documents folder and out of any commit.
