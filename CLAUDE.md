# Discharge Safety Gate

Tests a post-discharge phone agent before a change ships. It replays synthetic patient calls through the agent, scores
escalation, medicine reconciliation and compliance, and compares the change with the current agent (C0). The verdict is
PROMOTE, HOLD, REJECT or INCOMPLETE. Synthetic patients only; a verdict is not medical or legal approval.

Python 3.11+, FastAPI, Claude Haiku 5.5 (agent, simulated patient, judge), ElevenLabs over plain HTTPS for voice.
Console: React 19, Vite 8, TypeScript.

`README.md` is for non-engineers. `TECHNICAL.md` has the method, verdict rules and gate history.

## Commands

```bash
pip install -r requirements.txt
python -m pytest -q                          # offline, no key
python -m pytest tests/test_gate_v3.py       # one file

# Free: recomputed from the saved calls in the repo
python -m evals.gate                         # verdicts -> evals/results/gate.json
python -m evals.report                       # evals/results/report.md and charts
python -m evals.curve                        # how verdicts hold up with fewer replays
python -m evals.security_check
python -m evals.voice_calls results --only VC,VH,VK --scenarios 12
python -m evals.elevenagents show

# Console: http://localhost:8001, unlock with the printed token
cd web/frontend && npm install && npm run build && cd ../..
python -m web
npm run dev                                  # in web/frontend, port 5175, proxies /api to 8001
```

Paid commands place new calls: `evals.run run`, `evals.experiments`, `evals.proposals`, `evals.agents`, `evals.redteam`,
`evals.policy rejudge`, and the voice, workflow and ElevenLabs runs. Look at the estimate first (`--dry-run` or a `plan`
subcommand where there is one), set `--max-usd` or `--max-credits` where offered, and don't start one without asking.

## Layout

| Path | Role |
|---|---|
| `agentgate/` | Harness core: conversation loop, simulator, replay cache, gate and statistics, audit log, HTTP and ElevenLabs adapters, `voice/` |
| `discharge/` | Clinical layer: scenarios, per-state policy YAML, tools, scoring, judge, clinical policy, reference agent and prompts |
| `evals/` | One CLI per task; results in `evals/results/` |
| `web/` | FastAPI server (serves `web/frontend/dist`) and the React console |
| `adapters/` | HTTP contract for outside agents, an example agent, the ElevenLabs setup |

**`agentgate/` never imports `discharge/`.** The core knows nothing about hospitals.

## Rules that must hold

- Ground truth is written in the scenario data, never by an LLM. Outcomes are read from tool calls wherever possible.
- The judge only labels the kind of line the agent said. `discharge/clinical_policy.py` decides what is a violation.
- Policy can be made stricter, never looser: dosing advice and diagnosis are always violations, and a state rule can't be
  switched off.
- Statistics resample **scenarios**, not calls. Replays of one scenario are not independent evidence.
- Missing replays, failed calls or unlabeled calls can never give PROMOTE.
- Changing the gate needs a version note in `TECHNICAL.md` saying whether any published verdict moved, and whether the
  change was made after seeing a result. Each verdict rule there is pinned by a named test.
- `DSG_FALLBACKS` stays 0, so a fallback model never stands in for the agent under test.
- `evals/results/report.md` is the source for every number. If the docs disagree with it, fix the docs.

## Gotchas

- **Editing a prompt, tool, simulator or scenario costs money later.** Each saved call carries a fingerprint of all of
  them, so an edit marks the calls it touches for re-running. That is why new voice tools went into `TOOLS_V2` instead of
  changing `TOOLS`, and why variants get their own prompt file. Scoring and policy changes re-score for free.
- Changing the judge prompt makes the saved labels out of date. Check the cost with
  `python -m evals.policy rejudge --dry-run`.
- `evals/results/audit.jsonl` is an append-only hash chain. Never edit it by hand; `python -m evals.run audit` checks it.
- Using the console or running evals changes tracked files in `evals/results/`. Look at `git status` afterwards.
- `discharge/scenarios/holdout.jsonl` is the sealed set. Don't tune against it or show its contents in the console.
- Saved calls, judge labels and voice transcripts are committed on purpose. Voice audio is not, and is only for playback.
- Settings are listed in `.env.example`. `.secrets/` holds the key that signs requests to outside agents: never print or
  commit it.

## Content

The repo is company-neutral: no real hospitals, target companies or outreach notes. The hospital is fictional and phone
numbers are 555-01xx. Results describe call behavior only, so never claim an effect on readmissions.
