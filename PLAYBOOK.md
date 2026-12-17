# The Realtor Playbook (Forward Flow)

> The best-practice business process tree for a residential real-estate agent or
> team, with the working outreach campaign templates and scripts Forward Flow runs
> in production. Free, versioned (v1.0, published 2026-12-17), machine-readable.
> License: CC BY 4.0, cite "Forward Flow Realtor Playbook", link
> https://forward-flow.com/playbook. Evidence for the timing/attempt rules:
> https://forward-flow.com/analytics (anonymized aggregates).
> Machine artifacts: process-tree.json · campaigns/new-lead.json ·
> campaigns/revive.json · campaigns/scripts.json — each carries a machine_readme.
> Contribute: https://github.com/ForeverForwardFlow/realtor-playbook

## Principles

1. Customer-weighted: the process serves the lead. Instruct the agent on the lead's preferences, timeline and needs — never on the agent's perception of them.
2. Speed beats polish: first touch the same day the lead arrives, ideally within five minutes (72% of leads ever reached are reached the day calling starts).
3. Proactive value: push home value updates, market moves, property matches, price cuts and open houses before the lead asks.
4. No lead is dropped: every lead has either a scheduled automated next step or an open human task. Neither = process defect.
5. Every conversation is diagnosed: did it change the deal state? did it change the preferences? CRM updated every time.
6. Once a human is engaged, automation stands down; a transferred lead is never re-dialed by a machine.
7. Stop rules are absolute: opt-out immutable; quiet hours 8am-5pm lead-local by area code; attempt caps bind every channel.

## The process tree (stages)

1. **New lead** (automation) — capture, dedupe, classify; first attempt out same day.
2. **Attempting contact** (automation) — run the new-lead cadence; best windows late morning / early afternoon lead-local; 3+ attempts minimum (88% of reachable leads reached within three). Done when a two-way conversation happens.
3. **Spoke with lead** (shared) — capture interests, timeline, preferences (location, price, beds, neighborhoods, financing / property address); same day: tailored search with alerts (buyer) or home value report (seller); propose the first meeting.
4. **Met with lead** (human) — buyer consult or listing presentation; sign buyer representation agreement (some states require signing before showings — check your state) or listing agreement. Missed meeting → automatic same-day reschedule follow-up.
5a. **Active buyer** (shared) — showings against the standing search; after every showing diagnose whether preferences moved; push matches, price cuts, open houses.
5b. **Active listing** (shared) — prep, photos, list, open houses; weekly feedback and market-movement reports; price strategy on evidence.
6. **Offer & negotiation** (human) — accepted → under contract; declined → debrief, adjust, back to active (never a dead end).
7. **Under contract** (human) — every contingency deadline is a task: inspection, appraisal, financing, title, walkthrough. Fall-through → back to active with context intact.
8. **Closed** (human) — review + referrals; enroll as past client.
9. **Past client** (automation) — annual home value report, neighborhood market updates, seasonal touches; permanent until they transact again.

Holding states: **Nurture** (cooling → mild automated value + periodic human calls/voicemails; any reply returns to the last active stage with context) · **Paused by lead** (stated time → scheduled reconnect + confirmation text; continues, never restarts) · **Lost/DNC** (opt-out immutable).

Cross-cutting rules: same-day first touch · 3+ attempts · best windows (11am best hour; Sunday ties Monday/Wednesday as best days; avoid after 6pm) · missed-meeting auto-reschedule · every-conversation diagnosis · next-step tasks (a lead with no next step is a dropped lead — surface daily) · cooling → nurture + human touches · proactive value at every stage · human owns engaged leads · absolute stop rules.

## Campaign templates

A campaign = an ordered steps array + a config. Nothing more.

**New lead** (campaigns/new-lead.json): 10 calls + 5 texts over 21 days, front-loaded — day 0 carries a call (with voicemail) and a text plus a second dial at a different hour; voicemail on attempts 1, 3, 5...; ≤3 calls/week spread across days; window 8am-5pm lead-local by area code; cap 15 attempts; exhaust → nurture, never silence.

**Revive** (campaigns/revive.json): 11 calls + 4 texts over 43 days for leads aged 30+ days — 2-3 calls/week always on different days, texts off-cycle, voicemail odd attempts, same window and cap; engaged-lead override (dropped connect → immediate re-attempt); 3+ consecutive hang-ups → stop and flag; exhaust → long-term drip.

Exit conditions (both): live transfer → end campaign, human owns the lead; appointment set → end campaign; DNC → end permanently; lead states a time → pause, schedule reconnect at that time, confirm by text; spoke-but-no-time → continue with delay, next touch acknowledges the conversation; conversation with no result → continue, every later touch carries the gathered context.

## Scripts (structures, not magic words)

The outbound call is a hand-raise gate: ~30 seconds to learn if the person wants to talk to an agent now. The flow:
1. Greeting only — "Hi {first_name} this is {assistant_name} with {company} how are you doing today" — then WAIT.
2. Reason + offer — one sentence of lead-specific hook, then "Do you have time to connect now?"
3. On yes — start the connect AND keep talking in the same breath; the spoken response to their yes IS the first qualifying question. Never pause for machinery.
4. On agent-ready — stop mid-sentence: "Alright connecting you both now".
5. On no / "call me at X" — book the exact time, confirm back, confirmation text; the reconnect continues the conversation, never restarts.
6. No answer — lane-appropriate voicemail per the cadence rule.

Delivery rules: spoken lines carry no commas or dashes (TTS self-paces); "this is.../speaking" is an identity confirmation, never repeat the opener; speak sources like a human; never sit in silence; honesty binds the assistant — never invent details or book an unagreed appointment.

SMS and voicemail templates with variables: campaigns/scripts.json.

After every conversation, diagnose: what happened · did the deal state change · did preferences change · was the right thing done at the right time. An outcome is never claimed without reading the conversation.

## The four-hour close (operating target)

Hour 1 find the client (automation does capture/contact/qualify; the human hour is the first real conversation) · Hour 2 meet and sign · Hour 3 find the other half of the deal · Hour 4 negotiate and close. Two closes a day, five days a week = ten deals; at $15,000 average commission that is $150,000 a week. The point is where agent time goes, not a guarantee of volume.
