---
status: emergent
scope: company
description: "How well an account fits, on a scale you can compare"
last-reviewed: 2026-11-30
tags: [revops]
related: []
---

# Account scoring

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.75 | source: 05-projects/complete-your-brain/01-research/2026-11-30-ciaodott-audience.md · 05-projects/complete-your-brain/history.md -->

**An account scores 0 to 100 on seven rows read from its own site, Google Maps, the regional accreditation lists and the job boards, with nobody on a call.** [HYPOTHESIS] The weights are our reading, built on 2026-11-30 from the seven customers CiaoDott describes and the job ads of their desks, re-derived after the first 20 closed deals, won and lost.

## The rows

| # | Row | Sweet spot | Adjacent | Zero |
|---|---|---|---|---|
| 2 | Industry | a polyclinic or a diagnostic imaging centre, **20** | a dental, specialist or eye practice, a group of general practitioners, **10** | unrelated, **0** |
| 3 | Size | 3 to 50 specialists, or two sites and more, **20** | 1 to 2 specialists, or more than 50 in one structure, **10** | / , **0** |
| 4 | Their customers | SSN, private and insured patients booked on one line, **10** | private patients only, **5** | / , **0** |
| 5 | The role that opens the door | an operations or clinic manager, or a front-desk lead, named on the site or on LinkedIn, **10** | only the owner and the doctors named, **5** | nobody named, **0** |
| 6 | The technographic tell | a booking line on the site with extensions for SSN and private, or AlfaDocs as practice software, **20** | a phone line beside an online booking widget, **10** | online booking only, **0** |
| 7 | Momentum | a new site, specialty or accreditation in the last twelve months, **10** | in the last twenty-four, **5** | none, **0** |
| 8 | Hiring into the function | several front-desk, receptionist or reception roles open, **10** | one role, **5** | none, **0** |

Geography leaves the rows: every account that passes [[01-foundations/02-audience/01-icp/exclusion-rules.md]] sits in Italy, so the row separates nothing.

## Where each row is read

| Row | Read from |
|---|---|
| Industry | the category on Google Maps, the structure's own site, the regional lists of accredited structures |
| Size | the specialists and sites listed on the structure's site and its MioDottore profile |
| Their customers | "convenzionato SSN" and the insurers' and health funds' logos on the structure's site |
| The role that opens the door | the staff page of the site and a LinkedIn people search on the structure's name |
| The technographic tell | the contacts and booking pages of the site, and its page source for the practice software's widget |
| Momentum | the news page of the site, the regional accreditation lists, local press |
| Hiring into the function | LinkedIn Jobs, Indeed and the employer's own job board |

## The bands

| Band | Score | Meaning |
|---|---|---|
| **High fit** | 80 and above | strong on the rows that matter, work it now |
| **Medium fit** | 55 to 79 | one or two rows sharp, the rest thin |
| **Low fit** | under 55 | misses the profile, nurture |

## When a row is unread

1. **A missing observable scores 0 and the score is provisional**: a field the list left empty, a site that did not answer.
2. **An account whose size cannot be read is not scored** until it is read.
3. **A killed account is not scored**, [[01-foundations/02-audience/01-icp/exclusion-rules.md]].
4. **A provisional score is labelled as one.** A score computed from a batch with gaps is overwritten by one computed on verified data, and the record says which one it holds.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria each row is drawn from
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the gate that runs before the score
- [[02-wiki/04-revenue-operations/01-context/02-scoring/account-tiering.md]], the tier the band feeds
- [[02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md]], the technographic tell of row 6

<!-- CTA -->
---

## Want the weights derived from your deals?

The weights above are our reading of what predicts a fit. Your closed-won and closed-lost deals show which rows separate the accounts you win from the ones you lose.

gaja runs that comparison on your pipeline, row by row, and sets the weights from it. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
