---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-11-30 | company | home, llms.txt, case studies, privacy, terms, blog | curl -sL raw HTML, about 28 reads: the site is server-rendered | the specialty tabs are images with no text; /richiedi-informazioni has no form body in the raw HTML |
| 2026-11-30 | company | careers on Notion, founders' profiles, press, registry | Firecrawl scrape for Notion, Exa search and fetch | the Notion root a JS shell to curl; one founder's Notion page "couldn't be found"; his LinkedIn ENTITY_NOT_FOUND on Exa |
| 2026-11-30 | competitors | Noa Booking, Run2AI, HelloSmile, remote secretaries' price lists | curl -sL raw HTML, 31 reads; Exa search; Playwright twice | HelloSmile's FAQ answers stay in closed Framer accordions to the scraper and to Playwright; fonio.ai a not-found shell |
| 2026-11-30 | audience | customers' own sites, Italian job ads | curl, Exa search, Firecrawl jobs_search | Bing and DuckDuckGo scrapes, three job boards, ministry sites and six guessed domains failed |
| 2026-11-30 | narrative | Meta Ad Library, LinkedIn Ad Library | Playwright for Meta, Chrome as fallback | the LinkedIn library answered 403 to Playwright |
| 2026-11-30 | voice | stylesheet, logo SVG, posts, blog | curl -sL raw HTML and CSS, 27 reads; Exa search | no press kit: five probed routes answered 404 |
| 2026-11-30 | audience deep | trade press, booking pages, directories' reviews, the AI Act and the Garante | Exa search, 18 calls; curl, 12 reads; Firecrawl search and scrape | Trustpilot 403 and the Commission news 429 to curl; Reddit returned 8 excerpts, none on target |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
