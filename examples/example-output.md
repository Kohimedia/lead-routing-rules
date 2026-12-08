# Example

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
