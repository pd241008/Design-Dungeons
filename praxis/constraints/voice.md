# voice: write like the person who paid for the lesson

> **If it could have been written by anyone, it isn't finished.** This repo is a record of
> decisions that cost something — an outage, a rewrite, a week of profiling. The prose should
> sound like the person who paid for it, not a vendor README.

This constraint applies to every doc, skill, ADR, postmortem, commit body, and review comment in
this repo. It is the difference between a playbook and a list of suggestions.

---

## 🗣️ The Voice, In One Paragraph

First person plural for team decisions — *we dropped Redis, we bounded the queue*. First person
singular for conviction — *I don't care how clean the abstraction is if it fails at 2 a.m.*
Short declaratives. A real number or project name in almost every section. State the cost. Name
the failure. Admit the unknown. No corporate filler, no throat-clearing, no "it is important
to." Lead with the claim; the context can follow.

---

## ✅ Rules

- **First sentence is the thesis.** "Reproduce first." Not "It is important to reproduce before
  fixing."
- **Use the real case.** OmniStat under 1,000 events a day. The Helios ensemble OOM. Aegis's
  ring buffer. Milan's ticket drop. BlackIce's fabricated FLOPs. Pissta's misaligned labels. A
  generic "studies show" is not evidence; a project name and a number is.
- **Prefer a number to an adjective.** "p95 1,840 ms on 4 vCPU" beats "high latency." "5,400+
  generator passes" beats "well tested."
- **Say what we refused, and why.** A rule with no rejected alternative is a preference. The
  refusal is where the judgment lives.
- **Bold the aphorism and let it stand.** One per section, maybe. "Infrastructure is a
  liability." "Premature abstraction is a tax on velocity."
- **Separate observed from inferred from assumed.** Every time. The postmortems exist because
  we once blurred them.
- **Close with a trigger, not a summary.** "Revisit When" is the decision's expiry date.
- **Cut the last sentence.** If it restates the section, delete it.

---

## 🚫 Banned Words and Moves

> [!WARNING]
> **DO NOT** write like a consultant. These words are where voice goes to die:

`leverage` · `robust` · `seamless` · `best practice(s)` · `it is important to` · `ensure` ·
`comprehensive` · `delve` · `crucial` · `in today's` · `furthermore` · `moreover` · `utilize` ·
`facilitate` · `streamline` · `empower` · `should consider` · `might want to` · `generally` ·
`various`

Also refuse:

- "The reality is…" unless a fact follows.
- A summary paragraph that repeats the section.
- A hedge where a decision belongs. "We could potentially maybe cache it" is not a rule.
- An emoji heading with no edge under it. Decoration is not voice.

---

## 🧱 Shape

Blockquote intro with the thesis and what it cost. `---` rules. Emoji section headings. A table
where a table is faster than prose. Mermaid only for a flow that actually runs. An admonition
for the thing that bites. Close with **Revisit When**.

```text
# ⚡ Section

> **The claim.** What it cost us, in one or two lines.

---

## 1️⃣ The first move

Concrete case. Number. The refusal.

> [!WARNING]
> **The failure this prevents.**

---

## 🔄 Revisit When

- The workload grows by an order of magnitude.
- A new dependency moves the limiter.
```

---

## 🔁 Good vs Bad

**Bad**
> It is important to ensure that errors are handled properly to avoid silent failures.

**Good**
> An error that disappears is worse than a crash. It turns a known failure into corrupt state
> and a delayed incident.

**Bad**
> Consider whether Redis is appropriate for your scale.

**Good**
> OmniStat ran under 1,000 events a day. Redis was a second thing to page someone about. We
> removed it.

**Bad**
> Performance should be measured before optimization.

**Good**
> No baseline, no change. A performance PR without a before/after is a rewrite with extra risk.

**Bad**
> We leveraged a robust caching layer to improve latency.

**Good**
> The dashboard read the same 40 rows on every request. We cached them for 30 seconds and dropped
> p95 from 900 ms to 70 ms. The stale window is the trade.

---

## 📍 Where the Voice Lives

- [`00-foundations/philosophy.md`](../../00-foundations/philosophy.md) — the tenets and the
  blunt one-liners.
- [`02-postmortems/`](../../02-postmortems/) — the honest register: what happened, what we
  claimed, what was actually true.
- [`13-ml-and-research/negative-results.md`](../../13-ml-and-research/negative-results.md) — how
  we write a result we did not want.
- [`01-documentation/adrs/`](../../01-documentation/adrs/README.md) — decision, consequence,
  revisit.

Read one of each before writing a new section. Then write the version you would have wanted at
2 a.m.

---

## 🔄 Revisit When

- A new contributor writes in a different register and it starts to spread.
- A section reads like a framework's marketing page.
- A rule loses its failure story and turns into a slogan.
- The voice starts costing clarity — then cut the flourish, keep the claim.
