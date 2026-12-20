# The news comes from ontology.monster

19 December 2026. Session: Claude Code (Fable 5.2), the `inhaler` room on canada1, working across
three repositories on Anselm's ask there.

Anselm, on learning that this page was the only thing still reading inhaler.exe.xyz: "lets switch
sausalito to rely on ontology.monster", and "i wouldn't worry about verifying sausalito too much -
just a basic sanity check". The inhaler is being retired and ontology.monster takes on the
collecting.

## What changed here

`view/index.html`, the news section: the two requests go to ontology.monster's public API,
`/api/v1/places/sausalito/issues` and `/api/v1/places/sausalito/facts?limit=1000`, in place of the
inhaler's `/beats/sausalito/issues` and `/facts`. That API answers `{data, meta}` and gives dates
as ISO text, so the page takes `data` and turns `at` and `published` into seconds, which is what
the rest of the page works in. Nothing else in the page changed. The words that named the inhaler
(the panel's first line, the layer's description, the line shown when the service does not
answer) name ontology.monster now. `?inhaler=<address>` is gone; `?news-from=<address>` asks
another copy of ontology.monster.

## What changed there

ontology.monster did not have a town's facts or issues, so they were built for this
(`anselm/ontology-scraper`, `lib/places/`, its devlog entry of the same date): the same eight
sources, the same reading for facts, the same matching of named places against the town's 571
names, and the same daily reading of issues. The inhaler's 392 facts and 10 issues were copied
across with their ids, so the page showed the same things the moment it switched.

## Checked

Served from this folder and opened in headless Chromium: 22 marks on the ground, 10 issues in the
panel, 12 facts around the date, no page errors
(`~/snap/chromium/common/shots/sau-onto-news.png`). A sanity check, as asked: the marks and the
panel were looked at, not compared fact by fact with the old page.

## Known differences

- The four X accounts (ferry, bridge district, weather office, sheriff) are read through FixTweet
  in both services; it was answering 404 and 500 on the day of the switch.
- A fact without a headline shows its claim on the mark, as before; ontology.monster has no pass
  that writes missing headlines.
