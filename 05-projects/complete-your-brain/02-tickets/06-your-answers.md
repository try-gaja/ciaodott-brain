---
status: emergent
scope: company
description: "Ticket 6: the questions every other ticket left open"
last-reviewed: 2026-11-25
tags: [project, onboarding]
related: []
---

# Ticket 6, your-answers

What the public web, the documents, the CRM, the calls and the contacts could not answer, page by page, as questions the operator answers when they want to finish the brain. Every other ticket adds its questions here as it runs, so the list is ready whenever the operator is.

**For Claude.** A ticket that cannot fill a section writes its question here, under the page, the moment it finds the gap. When the operator opens this ticket, run [[.claude/skills/brain-fill/scripts/plan.py]] `--write` first: it lists every page still empty by the ticket that owns it, and a page it lists with no question below gets its questions now. Then ask, one question at a time, with AskUserQuestion.

## How a question is written

- **One fact per question, at most 18 words.**
- **The answer already written in it**, so "yes" is a full answer: "Is the maximum discount a seller can give without approval 15%?", never "What is your discount policy?"
- **The options**: yes, the correction the strategist thinks most likely, and the operator's own. Where the work is ours to offer, a help option worded as [[.claude/skills/brain-fill/prompts/strategist.md]] says.
- **The weakest first**: the questions on pages a skill reads before it runs, then the `[HYPOTHESIS]` sections, then the rest.
- **The answer goes into its page at once**, with the operator as its source, and the question is ticked.

## When the questions are answered

`brain-fill` runs [[.claude/skills/brain-fill/scripts/step-report.py]] `--step 6 --write`, the final report: the pages in the brain by area, with their links, what the prospecting skills can now run on, and the CTA of this ticket. Then one AskUserQuestion, the counts in the preview: run the prospecting chain on the brain now, or have the gaja team run it with you, the help option of [[.claude/skills/brain-fill/prompts/strategist.md]] with the service line of the CTA below.

## The questions

One section per page, in the order above. Each line: `- [ ] {the question}`, ticked `- [x] {the question}: {the answer}` once answered.

### [[01-foundations/01-identity/identity.md]]

- [ ] Is the registered office of GLAIDER S.R.L. in Bari, with the team working from Milan?
- [ ] Are you live in more than 70 medical centres today, as the demo page says?
- [ ] Is the team 12 people today, as LinkedIn counts it?

### [[01-foundations/01-identity/leadership-team.md]]

- [ ] Was CiaoDott founded in 2025, after Glaider paused at the end of 2024?
- [ ] Does Federico Caruso own the product and the onboarding of new clinics?

### [[01-foundations/03-offer/packaging.md]]

- [ ] Do you sell after-hours, full-day and multi-site configurations, as our three packages assume?
- [ ] Has the 14-day free trial of your 2025 blog given way to three months' withdrawal?

### [[02-wiki/03-sales-enablement/01-context/04-commercial/pricing.md]]

- [ ] Is the monthly fee quoted on the calls the assistant handles each month?
- [ ] After the first three months, is the contract annual and renewed automatically?

### [[02-wiki/01-product-marketing/01-context/05-product/product-features.md]]

- [ ] Are AlfaDocs and Google Calendar the only practice tools you connect to natively today?

### [[02-wiki/01-product-marketing/01-context/01-messaging/faq.md]]

- [ ] Does any patient data leave the EEA, as your privacy notice allows for some providers?
- [ ] Does every call open by telling the patient they are speaking with an AI assistant?
- [ ] Is the ISO 27001 badge a certificate of GLAIDER S.R.L., with a body and number?

### [[01-foundations/02-audience/01-icp/icp.md]]

- [ ] Do most of your paying customers sit in polyclinics and diagnostic centres, as your named customers suggest?

### [[01-foundations/02-audience/02-segments/02-bookings-with-rules.md]]

- [ ] Does your SSN module book SSN visits in Lombardy, where the regional CUP must take them?

### [[01-foundations/02-audience/01-icp/exclusion-rules.md]]

- [ ] Do you turn down practices that take only a few dozen calls a day?

### [[02-wiki/04-revenue-operations/01-context/02-scoring/account-scoring.md]]

- [ ] Is a polyclinic or diagnostic centre with 3 to 50 specialists your best-fitting account?

### [[02-wiki/01-product-marketing/01-context/02-personas/clinic-owner/profile.md]]

- [ ] Clinic owner is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/front-desk-lead/profile.md]]

- [ ] Front-desk lead is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/operations-manager/profile.md]]

- [ ] Operations or clinic manager is our reading of who buys: is it right, and what would you change?

### [[01-foundations/03-offer/differentiators.md]]

- [ ] Is the assistant built per specialty, with each exam's questions, what you lead with against Run2AI?
- [ ] Does the 99% fewer missed calls on your home rest on a base you can publish?
- [ ] Is the 9.6 out of 10 the average of patients' ratings recorded on the call panel?
- [ ] Is "milioni di interazioni" on your home a newer count than the 500,000 of 2026-03?
- [ ] Do you keep "la prima IA vocale verticale" although GAIA's dental assistant dates from 2024?

### [[01-foundations/04-narrative/messaging.md]]

- [ ] Did Centro Medico Manara recover 350 bookings in a month, as your ad of 2026-11 says?
- [ ] Is San Tommaso's gain 5,670 EUR, 81 bookings at 70 EUR, rather than the title's 5,900?

### [[02-wiki/02-demand-generation/01-context/01-motion/entry-wedges.md]]

- [ ] Would you send a prospect the count of calls their switchboard dropped last week?

### [[02-wiki/01-product-marketing/01-context/03-brand/brand-guidelines.md]]

- [ ] Is deep navy #072C4A your main brand colour, with blue #027DCB second?
- [ ] Does your site speak to the buyer as "tu" everywhere, the FAQ's "voi" included?

### [[02-wiki/01-product-marketing/01-context/04-competitive/README.md]]

- [ ] Are Noa Booking, Run2AI and HelloSmile the competitors you meet, with no other to research by name?

<!-- CTA -->
---

## Want your brain put to work?

The brain now holds what the prospecting skills read before they run. gaja runs them with your team: the lists, the qualification, the research on each account and the first messages, on your own brain. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
