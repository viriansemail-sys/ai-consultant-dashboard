# Customize the dashboard with your own AI

Paste the prompt below into your own AI assistant, then paste your ticket notes under it. The assistant returns a new edit block; put it in `index.html` in place of the one between the `EDIT THIS BLOCK` and `END OF EDIT BLOCK` comment lines.

Read what comes back before you save it. The assistant only knows what you gave it.

## The prompt

```text
You are filling the data block of a single-file project dashboard.

Return ONE JavaScript statement and nothing else: `var BOARD={...};`
It must keep exactly these top-level fields:
  owner, client, mark, subtitle, pills, tickKey, tickService, tickets, ladder, documents

Top-level fields
- owner: my name as text.
- client: the client or project name.
- mark: two or three capital letters for the header badge.
- subtitle: one short line describing the engagement.
- pills: an array of 2 to 5 short labels (for example the area I work in and the date of the update).
- tickKey: keep the value I give you. If I give none, use a short lower-case name with hyphens.
- tickService: keep it as "" unless I give you an address.

Each entry in tickets
- id: a permanent id that starts with a letter, lower case, no spaces (for example "t1001").
- tab: a label of one to three words for the tile and the sub-tab.
- num: the ticket number as my tracker shows it. The first word is used as the small label.
- title: the full ticket title.
- st: exactly one of "done", "now", "next", "warn".
- stx: the status in my own words, three words at most (for example "In progress").
- pct: a whole number from 0 to 100.
- sum: one sentence saying what was asked.
- feats: an array of features, each {n: name, w: what changed, y: why it matters}.
- done: an array of short lines for what is finished.
- now: an array of short lines for what is happening now.
- next: an array of short lines for what comes next.
- ev: an array of the evidence kept (screenshots, test sheets, exports).
- out: an array of notes on what was left alone; use [] when there are none.

Each entry in ladder: {t: step title, s: short line, x: one or two sentences shown when tapped}.
Each entry in documents: {t: title, c: one of "plan", "research", "message", "meeting", d: a date or week label, p: where the file lives, u: a relative link (optional), x: one sentence on what is in it}.

Rules
1. Keep keys permanent, never renumber. If I give you an existing block, reuse every id and key in it exactly. New tickets get new ids; old ids are never recycled.
2. No credentials or personal data. Leave out passwords, keys, tokens, account numbers, and any detail about a private person. If my notes contain one, drop it and tell me which line you dropped.
3. Use only what is in my notes. Do not invent tickets, dates, numbers or status. Where something is missing, write "not known" and list it for me at the end.
4. Use an array even when it has one item. Use [] for an empty list.
5. Write strings in double quotes. Do not put a double quote or a line break inside a string.
6. Short plain sentences. No marketing language.

After the block, on separate lines, list: what you could not fill, what you dropped under rule 2, and the ticket counts by status so I can update the number tiles on the Overview tab.

My notes follow.
```

## After you paste the block

1. Open `index.html` in a browser and check that every ticket has a tile.
2. Update the number tiles at the top of the Overview tab so they match the counts the assistant listed.
3. Edit the to-do lists in the panels by hand, or ask the assistant for them as HTML list lines, each with its own permanent `data-k` key.
