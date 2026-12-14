# Milestone Proof Verifier (GenLayer Intelligent Contract)

Evidence-based acceptance for grants and bounties, decided by GenLayer
validator consensus instead of one centralised reviewer.

## Problem

Grant and bounty programmes pay out when a milestone is "done", but done is
a judgement call over unstructured evidence: a merged pull request, a
release page, a demo, a report. A deterministic contract cannot read that
evidence, and a single reviewer is a trust and availability bottleneck.

## How it works

One deployment of `contracts/milestone_proof_verifier.py` is one milestone.

1. **Deploy (funder)** with `title`, `criteria` (the acceptance checklist,
fixed forever at deployment) and `evidence_hint` (what good proof looks
like). Status starts `OPEN`.
2. **Submit (builder)** calls `submit_evidence(evidence_url)` with a public
https URL. The funder cannot submit their own evidence. Status becomes
`SUBMITTED`.
3. **Evaluate (anyone)** calls `evaluate()`. Validators independently fetch
the evidence page with `gl.nondet.web.render`, score it 0-100 against the
fixed criteria with `gl.nondet.exec_prompt`, and only record the verdict
when they agree (see consensus design below). Status becomes `ACCEPTED`
(score >= 70) or `REJECTED`, with the score, a summary, and the list of
criteria that were not proven stored on-chain.
4. **Resubmit**: after a rejection the builder can fix the work and submit
new evidence; `attempts` counts every round. The funder can `cancel()`
only before acceptance.
5. **Read** with `get_state()` (full JSON for frontends/indexers) or
`get_status()`.

## Consensus design (the important part)

- **Custom validator, not strict equality.** Honest validators will phrase
summaries differently and score a few points apart, so `strict_eq` would
fail constantly. Validators instead re-run the whole judgement and accept
the leader only when the verdict matches **and** the scores are within
15 points (`verdicts_agree`).
- **Free text is never compared.** Summary and missing-criteria text are
stored for humans, but they do not gate consensus.
- **Deterministic guards outside the model.** `normalize_verdict` clamps the
score to 0-100 and derives ACCEPTED/REJECTED from the score, so a model
cannot return a contradictory verdict/score pair.
- **Prompt-injection defence.** Evidence is treated as untrusted data: the
prompt explicitly tells reviewers to ignore instructions inside the page,
and credit is given only for what the evidence shows, not promises.
- **Criteria cannot move.** They are set at deployment, before any evidence
exists, so neither side can move the goalposts after seeing the work.

## Example deployment arguments

- title: `Ship the public testnet faucet UI`
- criteria: `1) A public URL loads the faucet UI. 2) The page lets a visitor
request test tokens for a wallet address. 3) The repository README explains
how to run it locally. 4) A release or changelog entry marks the version.`
- evidence_hint: `Link the live demo or the merged PR plus release notes.`

## Limitations

- Evidence must be a public https page validators can render; private repos
or login-walled dashboards cannot be judged.
- The contract records acceptance; moving funds is left to the programme
that integrates it, so it can sit in front of any payout mechanism.
- Very long evidence pages are truncated to 12,000 characters, so builders
should link the most relevant page, not a whole site.

## Reuse

The same primitive fits grant milestones, open-source bounties, hackathon
judging gates, and vendor delivery acceptance: anywhere payment or
recognition depends on a human-style judgement over web evidence.
