# The Realtor Playbook

The best-practice **business process tree** for running a residential real-estate
business, with the **working outreach campaign templates and scripts** Forward Flow
runs in production — free, versioned, machine-readable.

**Read it:** [forward-flow.com/playbook](https://forward-flow.com/playbook) ·
plain text in [PLAYBOOK.md](PLAYBOOK.md)
**The evidence:** [forward-flow.com/analytics](https://forward-flow.com/analytics) —
anonymized contact-rate data from tens of thousands of calls to US real-estate leads.

## The artifacts

| File | What it is |
|---|---|
| `process-tree.json` | The business process tree: stages, owners, transitions, cross-cutting rules, CRM stage mapping. Carries a `machine_readme` for AI agents. |
| `campaigns/new-lead.json` | New-lead outreach cadence: steps, caps, windows, exit conditions |
| `campaigns/revive.json` | Aged-lead revive cadence |
| `campaigns/scripts.json` | Script structures: call flow, SMS, voicemail, delivery rules, post-call diagnosis |
| `PLAYBOOK.md` | The whole playbook as self-contained markdown |

## For AI agents

If an AI has access to a realtor's CRM, hand it these files. Each JSON carries a
`machine_readme` saying exactly how to use it; `stage_mapping_hints` in the process
tree translates common CRM stage names onto the tree. Everything is stable-keyed and
versioned — additive changes only within v1.

## Contribute

This is meant to be the industry's shared standard, improved in the open:

- **Suggest a change** — open an issue or PR against any artifact. Say what you run,
  what you measured, why the change is better.
- **Submit your numbers** — anonymized aggregates only (rates, not records; no lead
  data, no client identities). Open an issue titled `data:` and we'll fold confirmed
  patterns into the published benchmarks.

## License

CC BY 4.0 — free to use and republish with attribution:
**“Forward Flow Realtor Playbook”**, linked to https://forward-flow.com/playbook.
