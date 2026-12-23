# Acko motor claim voice agent

An inbound voice agent, in English and Hindi, that registers a motor claim or gives the status of one. Built on Bolna for the Mesa School of Business voice AI assessment, 23 December 2026. Student project, not an official Acko service.

- **Try it:** https://pranuthivedulla.github.io/acko_claimsagent/
- **Pitch deck:** https://docs.google.com/presentation/d/1bvcVAoAG_-iri8AfAAep3gmWKDcSU02J1llYn3aQCrg/edit
- **Recordings:** [60-second demo](https://drive.google.com/file/d/1nckrYVSRR7UczzEXkbdeXb5yvCKGKsiM/view), [full call](https://drive.google.com/file/d/1WZy3BWSGhEpnSiRHQr7GcBgJ8JCjr2jf/view)

## Files

| File | What it holds |
|---|---|
| [prompt.md](prompt.md) | Full system prompt, welcome message and hangup prompt |
| [tools/](tools) | The three Bolna tool definitions, with the key removed |
| [test-log.md](test-log.md) | 17 planned tests and what the voice calls found |
| [one-page-note.md](one-page-note.md) | Latency, cost per call and business case |
| [index.html](index.html) | The web-call page |

## Architecture

```mermaid
flowchart LR
  C[Caller] --> S[Speech to text<br/>Deepgram nova-3]
  S --> L[Language model]
  L --> V[Voice<br/>ElevenLabs Turbo v2.5]
  V --> C
  L --> T1[verify_policy]
  L --> T2[get_claim_status]
  L --> T3[file_claim]
  T1 & T2 & T3 --> A[(Mesa Sandbox API)]
```

## Call flow

1. Work out whether the caller wants a new claim or a status. For an accident, ask first if anyone is hurt.
2. Check the policy number and date of birth. Share nothing until they match. Stop after two failures.
3. **Status:** look the claim up, check it belongs to the caller, then give the status, next step and pending documents.
4. **New claim:** collect the date, damage type and description, read everything back, and file only after a clear yes.

## Tools

| Tool | Call | While waiting it says |
|---|---|---|
| `verify_policy` | GET /insurance/policies | "Thank you. One moment while I find your policy." |
| `get_claim_status` | GET /insurance/claims | "Let me check the status of your claim." |
| `file_claim` | POST /insurance/claims | "Thank you. I am registering your claim now." |

If a tool fails, it says the system is not responding and that an agent will get in touch. It never invents a result.

To run it, paste the prompt and tools into Bolna and replace `YOUR_KEY` with the class key.

## Known limits

- **No live transfer.** For injuries, disputes and failed verification, the agent says a person will get in touch and ends the call. This version does not send that request to anyone automatically.
- A policy number that mixes Hindi and English digits can be misheard, for example "ek" as "eight".
- Test data only. The sandbox does not save new claims.
