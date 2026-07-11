# GNOMON — METHOD

**Version 0.1.0 · 2026-07-08 · name ratified `GNOMON`**

The method *is* the product. Anyone can repost a headline number. GNOMON's
value is the discipline underneath: every claim carries its evidence, its
confidence, and — when sources disagree — the disagreement itself, in the open.

> **Not financial advice.** This is an intelligence/credibility project, not a
> trading tool. **AI-assisted:** claims in v0.1 were drafted with AI help and
> web verification, then flagged for human review (see the [V] gate below).
> **Disclosure:** the maintainer may hold positions in some named assets.

---

## 1. The confidence taxonomy

Every claim carries exactly one tag. Tags describe *how good the evidence is*,
not how much we like the conclusion.

| Tag | Name | Meaning | Example |
|-----|------|---------|---------|
| **[V]** | Verified | A **primary source proves it** AND a human has checked that source. | An SEC letter you can open and read that says exactly what the claim says. |
| **[D]** | Documented | Documented, self-claimed, or reported by a credible secondary source — but not human-verified against a primary yet. | A company press release; a CoinDesk article; an aggregator dashboard figure. |
| **[I]** | Inferred | A reasonable derivation from other claims (e.g. a growth rate computed from two levels). Not directly stated by any source. | "~10x growth in 2 years" calculated from a start and end figure. |
| **[A]** | Assumption | A thin assumption we needed to move forward. Fragile. | "Access terms are probably unchanged since last quarter." |
| **[R]** | Rumor | Circulating but unsourced or single-weak-source. Tracked so we can confirm or kill it. | "People say firm X will tokenize next month." |
| **[X]** | Rejected | Contradicted by evidence, or an extraordinary claim with no primary support. | "BlackRock endorses coin X." |

### The [V] gate (why v0.1 has no [V] claims)

**A human must read the primary source before any claim is tagged [V].** Because
v0.1 is an AI-assisted seed, **every seeded claim is capped at [D]** with
`status: needs-review`. Promotion to [V] is a deliberate human act, recorded by
flipping `status` to `human-verified` and `confidence` to `V`. This is not a
weakness of v0.1 — it is the method working: an AI does not get to rubber-stamp
itself to "Verified."

---

## 2. Source-type ladder (best to weakest)

`primary` > `official` > `regulator` > `aggregator` ≈ `research` > `secondary` > `self-reported`

- **primary** — the party's own filing / press release / on-chain data.
- **official** — an institution's official communication about itself.
- **regulator** — a regulator (SEC) document or a law firm's direct read of one.
- **aggregator** — an independent data dashboard (RWA.xyz, CoinGecko live pages).
- **research** — a dated research report (CoinGecko/CoinDesk/Binance Research).
- **secondary** — reputable trade press summarizing a primary event.
- **self-reported** — a party's own cumulative/marketing figure (treat with care;
  e.g. "we've processed $X trillion" is a running total, not an audited balance).

**Rule:** prefer the strongest source available. A number that only exists in
`secondary`/`self-reported` form is a candidate for downgrade or a source-check.

---

## 3. The "can't source it" rule

> **Every seeded number must carry a real, working source URL.**
> If you cannot find one: **downgrade the confidence tag, or omit the claim.**
> Never invent a URL and never assert a number you cannot point to.

Worked example from this seed: an early draft claim that "Moody's published
on-chain ratings on Solana" could not be sourced to a primary or credible
secondary. It was **omitted**, and the omission is noted in claim C-015 rather
than hidden. That is the rule in action.

---

## 4. Contradiction flag & resolve rule

When two credible sources disagree, we do **not** silently pick one.

1. **Flag** — create an entry in `data/contradictions.yaml` listing every
   position with its value, `as_of` date, `scope`, and `source_url`.
2. **Diagnose** — state *why* they differ. The usual four culprits:
   **DATE** (different snapshots), **SCOPE** (counting different assets),
   **METRIC** (a level vs a growth-rate; AUM vs market-cap), and
   **METHODOLOGY** (distributed vs represented value, chain coverage).
3. **Resolve — prefer primary + dated.** If a genuine gap remains, **report a
   RANGE and mark it `unresolved`** rather than manufacture a single answer.
4. **Link back** — each participating claim lists the contradiction id in its
   `contradicts:` field, so a reader can never see one number without the fight.

The flagship case (CONTRA-001) is the total RWA market size in mid-2026, reported
four different ways (~$19B / ~$22B / ~$28.9B / ~$32B, plus a "+589%" that isn't
even a dollar figure). That single example justifies the whole project.

---

## 5. Human-review workflow

1. Claim enters at **[D] / needs-review** (or [I]/[R]/[A] if weaker).
2. A human opens the `source_url` and checks the claim against it.
3. Outcome:
   - source proves it → **[V] / human-verified**;
   - source is weaker than thought → **downgrade** ([D]→[I]/[R]);
   - source contradicts it → move to `rejected.yaml` as **[X]**;
   - source is a different date/scope than a rival → open/append a
     **contradiction**.
4. `last_checked` is updated on every pass. `tools/source_check.py` flags claims
   whose `last_checked` has gone stale so nothing rots silently.

---

## 6. Plain-English rule

Every claim, contradiction, and rejection carries a `plain_english` field written
for a normal working person — no jargon, no hype, and where relevant an explicit
reality-check ("this was a single pilot, not a live service"). If it can't be
said plainly, it isn't understood well enough to publish.
