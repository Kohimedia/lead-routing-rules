# Lead Routing Rules

Design explicit lead routing rules: assignment, territory, round-robin, named accounts, SLA, and audit trail.

## What it does

A scored lead is useless if nobody owns it, or if two reps think they do. Routing decides **who
gets the lead, how fast, and what happens when rules collide**. This skill turns priority tiers
into an explicit design: assignment logic, territory and segment rules, round-robin fairness,
named-account exceptions, SLA, escalation, and an audit trail. It writes the rules down so they
can be tested, changed, and explained.

## When to use

**Use when:**
- Leads sit unassigned, or two reps claim the same lead.
- The team is growing and a founder can no longer assign by hand.
- A named-account or enterprise lead needs a specific owner.
- Response times are inconsistent and no SLA exists.
- Rules need review after a territory or roster change.

**Do not use when:**
- Lead priority is undefined; build `lead-scoring-designer` first.
- The owner field is full of wrong values; run `crm-data-cleanup`.
- The user wants automatic message sending. Draft rules; a human configures and sends.
- The user wants to route by protected characteristics. Refuse; use commercial criteria.

Trigger phrases: "set up lead routing", "leads are not being assigned", "who should own this
lead", "build a round-robin".

## Works with

Claude Code, OpenAI Codex, OpenCode, and any Agent Skills-compatible tool.

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

| Tool | User-level install | Project-level install |
|---|---|---|
| Claude Code | `~/.claude/skills/lead-routing-rules` | `.claude/skills/lead-routing-rules` |
| OpenAI Codex | `~/.agents/skills/lead-routing-rules` | `.agents/skills/lead-routing-rules` |
| OpenCode | `~/.config/opencode/skills/lead-routing-rules` | `.opencode/skills/lead-routing-rules` |
| Other Agent Skills tools | your tool's skills directory | your project's skills directory |

### Claude Code

```bash
git clone https://github.com/Kohimedia/lead-routing-rules.git ~/.claude/skills/lead-routing-rules
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/lead-routing-rules.git ~/.agents/skills/lead-routing-rules
```

Older Codex builds read `~/.codex/skills/lead-routing-rules` instead. If Codex does not
detect the skill, enable skills in `~/.codex/config.toml`:

```toml
[features]
skills = true
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/lead-routing-rules.git ~/.config/opencode/skills/lead-routing-rules
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is
model-agnostic and follows the Agent Skills standard.

## Example

A routing pack with labelled sections:

```
## Priority Tiers
## Territory & Segment Map
## Assignment Order
## Round-Robin & Capacity
## SLA Matrix
## Exceptions & Escalation
## Test Results
## Governance
```

Worked example (fictional, illustrative): **Nadi Kecil Sdn Bhd**, a fictional Penang software
house, routes on named account first, then state, then round-robin among three reps. Tier A gets a
first-touch SLA and escalates to the sales lead on miss; a rep on leave is skipped automatically
and their named accounts fall to an exceptions queue.

| Tier | Assignment | First touch | Escalation |
|---|---|---|---|
| A | named owner, else round-robin | within business hours | sales lead on miss |
| B | territory rep | next business day | team lead on miss |

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See
`evals/README.md` and `evals/results/summary.md`.

Status: passed 9/10 cases (mean score 89.6) on 2026-12-06.

## Regional notes

Malaysia-first: territory splits often follow states or Klang Valley versus outside; use
Malaysian business hours and public-holiday awareness.

PDPA: route using the minimum personal data needed, usually role and company. Do not expose
personal contact data to reps outside the assignment, and do not enrich or export it without a
lawful basis. Do not move personal data into a third-party model without one.

**Portability notes (SEA):** geography, working weeks, and data-protection law change by country;
keep the method and swap references.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
