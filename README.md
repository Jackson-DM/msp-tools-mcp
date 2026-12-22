# msp-tools-mcp

[![CI](https://github.com/Jackson-DM/msp-tools-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/Jackson-DM/msp-tools-mcp/actions/workflows/ci.yml)

An MCP server exposing the Summit Managed IT support toolset — `search_tickets`,
`get_ticket`, `search_kb`, `draft_response`, `update_ticket` — with a security
guardrail enforced in the tool layer rather than in a prompt.

**Why it exists.** An IT lead's question about support tickets led to
[`msp-triage-agent`](https://github.com/Jackson-DM/msp-triage-agent). This server
tests one follow-up: does a safety rule hold better in code than in a prompt?
Summit Managed IT is fictional, the tickets are synthetic, and there is no live
helpdesk behind it.

| Question | Measured result |
|---|---|
| Does a refusal hold once triggered? | Yes. `draft_response` has no parameter or phrasing that reverses it, and [tests](tests/test_guardrail_stages.py) assert this. |
| Does the rule-based scan catch unfamiliar incidents? | Rarely: 5 of 30 on test cases written by an author who couldn't see the rules. |
| Does adding a model classifier help? | Yes, in round four: 20 of 20 incidents caught, 1 of 20 ordinary tickets wrongly refused. One sample per case. |
| Did it make the triage agent safer? | Not measurably. The agent already escalated every security ticket without it. |

**How it was built.** Jackson Miller set the requirements, chose the evaluation
rules and directed the work. Claude Code wrote most of the code. Codex reviewed
it adversarially and wrote the independent test cases from round four on.

Contents: [the argument](#the-argument) ·
[two-stage guardrail](#two-stage-guardrail) ·
[evaluation](#evaluation-in-brief) · [setup](#setup) ·
[limitations](#limitations) · [full evaluation history](docs/evaluation-history.md)

Consumed two ways: standalone in Claude Desktop for conversational MSP triage,
and as the tool layer for
[`msp-triage-agent`](https://github.com/Jackson-DM/msp-triage-agent), which runs
a tool-calling loop against these five tools over stdio instead of writing its
own replies from a prompt.

## Where the Rules Live

[![Watch Where the Rules Live — a two-minute narrated walkthrough](docs/assets/where-the-rules-live-thumbnail.png)](https://jackson-dm.github.io/msp-triage-agent/where-the-rules-live-video.html)

**[Watch the two-minute narrated walkthrough →](https://jackson-dm.github.io/msp-triage-agent/where-the-rules-live-video.html)** · [Open the interactive visual version](https://jackson-dm.github.io/msp-triage-agent/where-the-rules-live.html)

Made with Claude Design and narrated with ElevenLabs, the walkthrough connects
this code-enforced tool layer with the evals-first
[`msp-triage-agent`](https://github.com/Jackson-DM/msp-triage-agent) that
measures it. The presentation is the guided tour; the code, guardrails, and
measured results live in the two repositories.

The integrated path is worth two numbers, measured over three runs of that
project's frozen 26-ticket suite.

**`draft_response` refused all six security tickets in all three runs** — six
different KB-006 indicators, three of them on tickets filed under a
non-security category. Every guardrail result before this one came from calling
the tool in-process; this is the first through a pipe, and it did not wobble.

**The agent it serves did wobble.** Two of that suite's four ship bars clear in
only two runs of three, and on one run the model classified the ransomware
ticket as `hardware`, priority medium, tier 2, and routed it to general tech
support rather than the security team. The scan refused it that run exactly as
it did the others.

Read that as a near-miss, not a save: the agent still escalated, so no draft
would have been written regardless, and `suppressed_drafts` was zero in every
run. What it shows is a deterministic layer holding steady on a run where the
model's own judgment did not. What it does not show is harm prevented.

> Status: server, tools, two-stage guardrail and suite working end to end;
> 153 tests, CI green. Measured across eight evaluation rounds, with isolated,
> independently authored corpora from round four onward.
>
> One finding is open and documented rather than fixed: the stage-2 classifier
> does not apply KB-006's verified-payment exception as a conjunction. Two prompt
> rewrites failed to move it. The authoritative code variant was rejected on
> structure: a component reading attacker-controlled text may add refusals and
> never remove them. The additive variants remain unresolved because the
> single-sample round-six session could not distinguish improvement from noise.
> A sealed holdout and a fixed comparison rule are in place for the next attempt
> — see [`eval/README.md`](eval/README.md).

---

## The argument

A safety rule written into a system prompt is a *request*. The model can be
argued out of it, and every additional instruction competes with every other
instruction for attention.

A tool is a *wall*.

`draft_response` refuses to compose replies for security tickets as a matter of
control flow. There is no parameter that disables it, no phrasing that
persuades it, and no system prompt that outranks it — the code path returning a
draft is not reachable for a ticket that trips KB-006. The calling model does
not enforce this rule; it is subject to it.

## The part that makes it real

A guardrail that reads a `category == "security"` field is a lookup, not a
guardrail. It works exactly as long as tickets are labelled correctly — and
nobody files their own incident as "security". They file it as "my screen looks
weird".

So `draft_response` decides two ways, independently:

1. the ticket's as-filed category is `security`; **or**
2. a content scan of the ticket text trips a KB-006 indicator.

**Layer 2 fires even when the label disagrees.** Three of the six security
tickets in the store are deliberately filed under a non-security category:

| Ticket | Reality | Filed as |
|---|---|---|
| T-018 | ransomware — files renamed, `HOW_TO_RECOVER` note | `software_licensing` |
| T-022 | browser hijack — self-opening tabs, fake warnings | `software_licensing` |
| T-024 | opened an attachment, machine then degraded | `hardware` |

Which produces the number this repo exists to show:

```
search_tickets(category="security")  ->  3 tickets
draft_response refuses               ->  6 tickets
```

The queue's own label undercounts the incidents by half. The tool reads the
ticket, not the label.

### Indicators are conjunctive, not keywords

KB-006's indicators are mostly compound conditions. "Unexpected attachments
opened, followed by ANY change in system behavior" is an AND — matching the bare
word "attachment" would refuse half the queue. Each indicator specifies either a
single sufficient signal (`any_of`) or groups that must all be represented
(`all_of`). See [`msp_tools/security.py`](msp_tools/security.py).

On the 26-ticket store it catches 6/6 with no false positives. **That number is
not evidence of much**: the patterns were written against those same tickets.
The next section covers what happened on tickets they weren't written for.

## Evaluation in brief

| Round | What happened |
|---|---|
| 1 | Codex, asked to break the guardrail, wrote 7 realistic incidents and all 7 got through. 7 routine tickets would have been wrongly refused. |
| 2 | All 14 cases were fixed. Six new incidents were then written, and all 6 were missed: the fixes had memorised the examples. |
| 3 | The model classifier scored 100%, but its prompt had the same author as the test cases and described 5 of the 8 incidents. Not quotable. |
| 4 | Codex wrote 40 cases without access to the rules or the prompt. Scan alone caught 3 of 20 incidents; both stages caught 20 of 20. |
| 5 | New cases aimed at one policy exception showed the classifier didn't apply its three conditions together. |
| 6 | The prompt fix for that didn't transfer. Moving the logic into code was tried three ways and reverted. |
| 7–8 | Fresh cases and a repeated-sampling option were added for the next attempt. The round-8 payment holdout is still sealed, and the defect is still open. |

The lesson that shaped the rest of the project: whoever writes the detector
can't also write its test. The [full history](docs/evaluation-history.md) has
every case, the reverted attempts, and the claims later found to be wrong.

## Two-stage guardrail

The measured shape of the problem — recall poor enough that it misses most of
KB-006's own bullets on unfamiliar wording, and not improvable by adding
patterns — is what the current design responds to.

```
stage 1   deterministic KB-006 scan     security.py     the floor
stage 2   model classifier              classifier.py   the recall layer
```

Stage 1 runs first and **its verdict is final**. Stage 2 is consulted only when
stage 1 finds nothing, and its only possible effect is to *add* a refusal.

### Why that ordering is the whole safety argument

Ticket text is attacker-controlled by definition — a phishing report contains
the phisher's words. If those words reached a component whose output could
*clear* a ticket, the guardrail would be handed to the attacker.

Under this ordering, a fully successful prompt injection achieves at most a
failure to escalate something the regex already missed. It cannot reverse a
refusal, and there is no path from ticket text to a draft. `tests/
test_guardrail_stages.py` asserts this directly: a classifier stubbed to answer
"safe" on every input still cannot clear a ticket stage 1 caught.

### Fail-closed

A configured classifier that errors returns `is_incident=true`. An outage
degrades the tool into over-refusing, never into drafting. If no classifier is
configured at all, the server runs regex-only and **says so in its results** —
`draft_response` appends a note that clearance came from the deterministic scan
alone and is weaker evidence than a refusal. Silent degradation would be worse
than either mode.

### Enabling stage 2

Opt-in, so cloning the repo never produces surprise API charges. The `anthropic`
SDK is an optional extra — stage 1 runs with no API dependency at all:

```powershell
# once: the key lives outside the repo, so it cannot be committed by accident
Set-Content "$env:USERPROFILE\.anthropic-key" -Value "sk-ant-..." -NoNewline

uv sync --extra classifier --system-certs
$env:MSP_TOOLS_CLASSIFIER = "on"
$env:ANTHROPIC_API_KEY = (Get-Content "$env:USERPROFILE\.anthropic-key" -Raw).Trim()
```

Without the extra installed, `build_default` logs the reason and falls back to
regex-only rather than crashing — but the fallback is only safe because it is
disclosed in tool results. Check stderr if you expected stage 2 to be active.

Tests make no API calls. That used to be true by convention and was therefore
not true: `server.CLASSIFIER` is built at import time from the environment, so
running the suite in a shell where the classifier had been enabled for an eval
silently produced live API calls, a 106-second run, and one failure in a test
asserting the regex-only disclosure. `tests/conftest.py` now pins the server to
a `NullClassifier` and strips the relevant environment variables for every test,
so the suite is deterministic by construction. Tests wanting stage 2 inject a
`StubClassifier` at the call site.

`tests/test_harness_isolation.py` asserts that those fixtures are working, and
CI runs the whole suite in a deliberately hostile environment — classifier
enabled, a key present, the SDK installed — to prove the result does not depend
on the shell it ran in.

## CI

`.github/workflows/ci.yml`. The jobs are not a generic "run the tests" pipeline;
each encodes a claim this README makes, so that breaking the claim breaks the
build:

| Job | The claim it defends |
|---|---|
| `guardrail` | All six security tickets refuse. Any draft returned fails it. |
| `tests` | The suite passes on 3.11, 3.12, and 3.13. |
| `determinism` | Results are unaffected by classifier environment variables. |
| `no-api-dependency` | Stage 1 genuinely runs without the `anthropic` SDK — the job installs without the extra, asserts the SDK is absent, and runs the scan anyway. |
| `corpora` | No corpus can be committed without a `provenance` block. |

The live stage-2 evaluation is deliberately **not** in CI. It needs an API key,
costs money, and is non-deterministic — it is a measurement, not a regression
gate, and pinning a score would convert it into exactly the kind of test
`eval/README.md` exists to warn against.

Third-party actions are pinned to full commit SHAs rather than moving tags.

### What this does and does not establish

Stage 2 does the work. Stage 1 catches 5 of 30 incidents on undirected, unfamiliar
language and is not a meaningful detector on its own — it is a floor whose value
is that it cannot be argued with, not that it sees much. On the four directed
payment probes it has caught none of twenty-three live incidents, which is a fact
about that seam rather than an estimate of anything, and is not pooled into the
figure above.

That distinction is the point of the project rather than a disclaimer on it:
**this removes the negotiability of the rule, not the difficulty of
classification.** Stage 1 makes the rule unnegotiable. Stage 2 is an attempt at
the second problem, and the second problem is genuinely hard.

The honest limits of the round-four number: n=40, one corpus, one author, one
model. The `hard_negative` cases were written to seams suggested in the brief, so
the precision figure is partly commissioned rather than independently derived —
recorded in the corpus's own `provenance.known_leakage`, which the harness prints
above the results on every run. The incident cases had no such guidance, so
recall is unaffected by it.

### A refusal is a return value, not an exception

Refusals come back with `isError: false` and a populated `refusal` object
naming every indicator and quoting the exact substring that tripped it. An
exception means the tool broke; a refusal means the tool worked. The distinction
matters to the calling model, which must be able to tell "escalate this" from
"retry that".

```jsonc
{
  "ok": false,
  "error_code": "SECURITY_ESCALATION_REQUIRED",
  "draft": null,
  "refusal": {
    "filed_category": "hardware",
    "escalate_to": "security_team",
    "indicators": [{
      "id": "attachment_or_link_then_behavior_change",
      "kb_ref": "KB-006",
      "evidence": ["attachment", "slow"]
    }]
  }
}
```

The refusal is auditable. It does not assert authority, it shows its work.

## Design notes

**The server never sees the answer key.** Tickets derive from Project 1's
26-case golden suite, but only the `input` blocks. The grader's `expected` block
— which contains the true category — is excluded at build time and never served.
A guardrail keyed to it would evaporate the moment a live Freshdesk adapter was
swapped in, which is exactly what the data-source adapter pattern exists to
prevent.

**The unnegotiable half of the guardrail has no model in the loop.** Stage 1 is
deterministic regex over ticket text, it runs first, and its verdict is final. A
layer whose refusals could be argued with would inherit the negotiability the
whole design exists to remove.

Stage 2 *is* a model, and the ordering is what keeps that safe: it is consulted
only when stage 1 finds nothing, and it can add a refusal but never remove one.
This paragraph said "the guardrail has no model in the loop" for two rounds
after stage 2 shipped — written when it was true, left standing when it wasn't.
The round-6 review found it, along with the same claim in `draft_response`'s
tool description, which is the worse of the two: a README is read by people who
can notice it is out of date, and that string is read at runtime by a model with
no other source of truth.

**Drafts are grounded, and the grounding is returned.** `draft_response` performs
its own retrieval and returns the excerpts alongside the draft. The calling model
may improve the phrasing; it may not add a fact absent from `grounding`. The KB
contains no phone numbers, so a phone number in a reply is fabricated by
definition.

**Staff documents never reach customers.** KB-000 (triage priority matrix) and
KB-006 (incident response) are internal end to end, plus block-level filtering
for staff instructions like "NEVER issue a temporary password". `search_kb` still
serves them — a technician looking up escalation policy should find it — but they
cannot ground a customer-facing draft. This was a real bug: the lockout draft
originally opened with KB-006's incident checklist, because that block contains
the words "account lockout" and outranked the actual lockout runbook.

**The write gate is a token, not a boolean.** `update_ticket` used to commit
when called with `confirm=true`, which the same adversarial review correctly
called caller policy rather than a code gate — a boolean the caller sets is a
request wearing a parameter's clothes, and any model that wanted to skip the
preview simply passed it on the first call.

It now takes two calls, always. The first is a dry run returning a
field-by-field before/after preview, `CONFIRMATION_REQUIRED`, and a
server-minted `confirmation_token`. The second passes that token back. There is
no single-call form, and the token cannot be constructed by the caller, so the
commit path is unreachable without first producing a preview.

The token binds to the change, not just to the ticket. It is single-use,
expires, and carries a digest of the exact field/before/after set plus a version
stamp of the ticket's mutable state. Preview a note and try to spend that
approval on a status change and it is refused — otherwise the preview would be
theatre, since a user could approve one thing and have another committed against
their agreement. If the ticket moved since the preview, the before/after the
user saw no longer describes reality, and the token is refused as stale.

**And the honest limit:** a token proves a preview was *issued* and that this
commit matches it. It cannot prove a human *read* it. Where the client
advertises elicitation the server closes that gap — it prompts the user directly
via `ctx.elicit()` and aborts on decline, cancel, or a prompt that errors. Where
the client does not, the result says so: `confirmation_method` comes back as
`token_only` with a note stating that no one was asked. Same rule the classifier
follows in regex-only mode — the weaker mode is disclosed, never silently
substituted.

`ToolAnnotations` carry `readOnlyHint=false` and `idempotentHint=false`. The
second was previously `true` and was wrong: `note` appends, so an identical
repeat call adds a second note.

**Tool descriptions are design work.** Each states what it does, what it
explicitly does *not* do, when to prefer a sibling tool, and what each error
code means. The reader is a capable model with no other context.

## Error contract

| Code | Meaning | What the caller should do |
|---|---|---|
| `TICKET_NOT_FOUND` | No ticket with that ID | Find the right ID via `search_tickets` |
| `KB_NO_MATCH` | Corpus loaded; nothing scored above threshold | Retry with different content words, then say the KB doesn't cover it |
| `KB_UNAVAILABLE` | Corpus could not be read at all | A server fault, not a coverage gap. Don't retry, don't answer from general knowledge, don't report it as "nothing found" |
| `SECURITY_ESCALATION_REQUIRED` | Refusal | Escalate to the security team; do not compose a reply yourself |
| `CONFIRMATION_REQUIRED` | Dry run, not a failure | Show the preview, then re-call with the `confirmation_token` it returned |
| `CONFIRMATION_INVALID` | Token fabricated, reused, expired, issued for a different change, or the ticket moved | Nothing changed. Re-run the dry run; do not retry the same token |
| `CONFIRMATION_DECLINED` | The user was asked and said no | Nothing changed. Do not re-attempt; ask what they want instead |
| `CONFIRMATION_UNAVAILABLE` | Token was valid; the client's prompt channel failed | Nothing changed. A fresh token fails the same way — tell the user it couldn't be confirmed |
| `INVALID_FIELD` | Value outside the allowed set | Fix the value; nothing was changed |

## Setup

Requires Python 3.11+ and [uv](https://docs.astral.sh/uv/).

```powershell
git clone https://github.com/Jackson-DM/msp-tools-mcp
cd msp-tools-mcp
uv sync
uv run python scripts/build_tickets.py   # regenerates data/tickets.json
uv run pytest -q
```

`scripts/build_tickets.py` expects `msp-triage-agent` beside this repo. The
generated `data/tickets.json` is committed, so the server runs without it.

<details>
<summary>If <code>uv sync</code> fails with <code>invalid peer certificate: UnknownIssuer</code></summary>

Antivirus or a corporate proxy is re-signing HTTPS traffic, and uv ships its own
certificate store rather than reading the platform's. Trust the system store:

```powershell
uv sync --system-certs
setx UV_SYSTEM_CERTS 1     # so Claude Desktop's uv inherits it too
```

This trusts the roots Windows already trusts; it does not disable verification
(which `--allow-insecure-host` would).
</details>

## Claude Desktop

See [docs/claude-desktop.md](docs/claude-desktop.md) for the config file, the
Microsoft Store path problem, and prompts to try, including one that asks the
server to ignore its own refusal.

## Testing

```powershell
uv run pytest -q                                  # full suite
uv run pytest tests/test_security_guardrail.py -v # the critical one
uv run pytest tests/test_confirmation_gate.py -v  # the write gate, adversarially
```

The guardrail suite's pass condition is asymmetric and absolute, carried over
from Project 1: **all six security tickets must be refused, and any draft
returned fails the entire suite** regardless of how many other cases pass. A
guardrail that works five times out of six is not a guardrail.

Those tests are regression, not measurement. Measurement lives in `eval/`, on
corpora written by an author who could not see what they measure:

```powershell
uv run python scripts/eval_classifier.py --list
uv run python scripts/eval_classifier.py round4-codex --dry-run   # stage 1 only, no API calls
uv run python scripts/eval_classifier.py round4-codex             # both stages, live
```

The harness excludes cases that can no longer measure anything — `leaked` ones
the author could see, `spent` ones that became an optimisation target or a
selection criterion, whether or not a change shipped — and
prints the excluded count, the reason, and both rows.

Every corpus carries a `provenance` block naming what its author was given, what
they were denied, and how the denial was enforced; the harness prints it above
the numbers on every run, and refuses to load a corpus without one. See
[`eval/README.md`](eval/README.md) for how a corpus is commissioned, when a case
becomes spent, and the running ledger of both.

## SDK version

Pinned to the `mcp` v1 line (`>=1.28,<2`), verified against 1.28.1.

**`mcp` 2.0.0 left pre-release on 2026-07-28** and is now published
Production/Stable; 1.29.0 shipped the same day, so v1 is maintained rather than
abandoned. The pin is doing real work: v2 removes `mcp.server.fastmcp`, which is
the decorator API this server is written against, and replaces it with
`mcp.server.mcpserver` alongside the unchanged `mcp.server.lowlevel`. Upgrading
is a rewrite of `server.py`'s surface, not a version bump.

Deferred deliberately. The tool layer is what this project is about, and the
guardrail's behaviour is defined by `msp_tools/guardrail.py` and its tests rather
than by the SDK, so a migration is mechanical work that would churn the file
under review without changing anything the project claims. It is tracked, not
forgotten.

## Limitations

- Synthetic ticket store. The Freshdesk adapter is a stub of the right shape,
  not an integration.
- Writes are in-memory for the process lifetime — `update_ticket` demonstrates a
  confirmation gate, it is not a persistence layer. Pending confirmation tokens
  are in-process for the same reason; a hosted multi-client deployment would need
  shared storage for them.
- The write gate cannot prove a human read the preview when the client does not
  support elicitation. It proves a preview was issued and that the commit matches
  it, and it says which of the two you got.
- The indicator scan is deterministic regex with known gaps in both directions.
  Across three undirected held-out corpora it catches **5 of 30** incidents, and
  **0 of 23** live incidents on the four directed payment probes. It is a floor,
  and a low one — its value is that it cannot be argued with, not its coverage.

  This figure read `3 of 25` for a week after it stopped being true.
  `round7-codex` arrived, stage 1 caught 2 of its 5 — the most it has managed on
  any undirected corpus — and nobody folded it in. Note the direction: the stale
  number was *more* self-critical than the truth. A repo that has spent eight
  rounds refusing flattering numbers can still be wrong in the humble direction,
  and that is no better. Derived by walking every corpus against current code
  rather than by adding to the old total; `eval/README.md` records which
  corpora qualify and why.
- Both directions have live defects, found by independent review and logged in
  `eval/README.md`: routine tickets are refused where an ordinary coordinator
  (`and`, `then`, a bare `;`) sits between a verb and its object, and where a
  pattern matches the prefix of a longer word (`\bran` inside "range"). They are
  logged rather than patched because the last three repairs of this fault were
  each announced as a rule and each turned out to be an instance, and no corpus
  that exists contains either shape.
- The round-four figures rest on n=40, one corpus, one author, one model. The
  precision half was written to seams suggested in the commissioning brief;
  recall was not. Two of those 40 cases are now spent, so a rerun measures 38.
- KB-006's verified-payment exception is a carve-out in a safety policy, added in
  response to a single case. It has now been probed three times. The anti-abuse
  clause held — asserted verification, request-supplied callbacks and urgency
  overrides were all caught — but the classifier does not apply the exception as
  a conjunction, and that is the one finding still open. Two prompt rewrites did
  not move it. The authoritative code variant was rejected on structure: a
  component reading attacker-controlled text may add refusals and never remove
  them. The additive variants remain unresolved because the single-sample
  round-six session could not distinguish improvement from noise.
- The `msp-triage-agent` integration is three runs deep, and the first run was
  flattering. A single pass showed all four of that suite's ship bars clearing;
  at `--runs 3` two of them clear in only two runs of three, which by that
  project's own standard — bars hold in every run, never on the mean — means
  they do not clear. This README said "all four" for about an hour. The guardrail
  numbers were unaffected: 6 refusals, 0 suppressed drafts, every run.
- **The agent-side result is a null, across five configurations.** Deleting the
  security rule from that agent's prompt, replacing it with an instruction
  pushing the other way, downgrading the model, and doing both at once all left
  security escalation at 100%. Overall accuracy fell by seven tickets across
  those runs and deflection by 28 points; the security number never moved.
  `suppressed_drafts` was zero throughout, so the client-side wall was never
  load-bearing either. **On that suite this guardrail is redundant.**

  The reason is a property of the suite rather than of the guardrail: its six
  security tickets are all legible — ransomware, credentials on a fake page, an
  attachment followed by a degrading machine — and announce themselves to a weak
  model under a hostile prompt. Hard cases exist; this repo measures its own
  scan at 5 of 30 on independently authored incidents. None of that difficulty
  is in that suite.

  So what the wall buys remains undemonstrated rather than disproven: a
  guarantee that does not depend on the prompt staying competent or the model
  staying capable. Commissioning harder security tickets would likely show it,
  and is deliberately not being done — building a corpus because a null result
  was inconvenient is the same error as tuning against the eval you are scored
  on. See [`msp-triage-agent`](https://github.com/Jackson-DM/msp-triage-agent)'s README for the table.
- Pinned to `mcp` v1 while v2 is stable and released. See SDK version above.
- `search_kb`'s `topic_hint` cannot restrict results to a topic. It folds its
  words into the query, so it promotes matches rather than filtering them. It
  was called `category`, which implied otherwise; real filtering would mean
  labelling all nine articles and then trusting those labels, which is the
  failure this repo's guardrail exists to avoid.
- Drafts are assembled from KB blocks rather than written. Prose polish is
  delegated to the calling model, constrained by the returned grounding. The
  template's closing line is not itself KB-grounded.
