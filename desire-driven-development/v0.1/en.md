# Desire-Driven Development Manifesto

**Version:** `v0.1` (Candidate Draft · English)
**Date:** 2026-12-10
**Attribution:** Founded by Sneat Co. Open to everyone. ([`meaningfulengineering.org`](https://meaningfulengineering.org) · [`github.com/meaningfulengineering/manifestos`](https://github.com/meaningfulengineering/manifestos))
**License:** Prose licensed under **CC BY 4.0**; companion schemas/code under **Apache-2.0**. See [`GOVERNANCE.md`](../../GOVERNANCE.md) and [`LICENSING.md`](../../LICENSING.md).

---

## 1. Core Thesis: When Implementation Stops Being the Bottleneck

> *“Neural networks can now do anything, and the most important skill is to want something.”*
> *(English translation of an inspiring Russian Telegram observation; original author and surrounding context unverified and intentionally not reconstructed.)*

For most of engineering history, our ambitions have been constrained by our ability to implement them. We often dismissed ideas not because they lacked value, but because realizing them was too expensive, complicated, or time-consuming.

AI dramatically reduces the cost of translating desires into implementations — shifting where the decisive human skill lies rather than making engineering judgment obsolete:

> **In the age of AI, the most valuable skill is no longer knowing how to build something, but knowing what to desire and being able to verify that the desire has been fulfilled.**
>
> *The ability to desire becomes more valuable as the ability to implement becomes commoditized.*

As implementation becomes increasingly delegable, four human capabilities become foundational:

1. **Desire** — imagining what could exist.
2. **Judgment** — deciding what is worth pursuing (weighing genuine need, safety, risk, and maintenance burden).
3. **Articulation** — expressing what we want clearly enough for humans and machines to act on.
4. **Verification** — establishing whether we actually received what we wanted.

We can delegate implementation, but we cannot delegate responsibility for the outcome.

Within this shift, practical bottlenecks move away from raw implementation throughput toward:

1. **Imagination** — seeing possibilities before existing habits define the boundary.
2. **Intent** — articulating what should exist and why it matters.
3. **Opportunity discovery** — noticing unmet needs, recurring friction, and non-obvious connections.
4. **Prioritization** — choosing what merits attention when building variants is inexpensive.
5. **Demand validation** — testing whether an idea changes real behaviour before disproportionate investment.
6. **Understanding** — comprehending how a change interacts with existing systems and constraints.
7. **Coordination** — aligning people, agents, components, and parallel explorations.
8. **Verification** — proving that rapid changes work and match intent.
9. **Distribution** — reaching the people who genuinely benefit.
10. **Meaningful outcomes** — measuring whether the resulting system improved reality rather than merely shipping artifacts.

---

## 2. Desire and Demand

**Desire-Driven Development** is the overarching methodology; **Demand-Driven Development** is not a competing methodology — **demand validation** is a key discipline within Desire-Driven Development.

A desire may originate from personal curiosity, a customer problem, an unmet need, an opportunity, a new technical capability, system maintenance, or creative experimentation. Not every desire requires immediate commercial validation: separate **stakeholder desire** (what someone wishes existed), **affected user need** (whose real friction changes), and **empirical demand evidence** (observed adoption, commitment, or hazard reduction). Match validation rigor proportionally to investment, uncertainty, risk, and downstream consequences.

### An Iterative, Non-Waterfall Lifecycle

```text
  Desire -> Exploration -> Demand validation -> Intent & Specification -> Implementation -> Verification -> Outcome & Learning
                                                                                                                  |
    <─────────────────────────────── feeds back into new Desires & sharper Judgment ──────────────────────────────┘
```

#### Worked Decision & Rejection Example
Suppose an engineer desires to cut streaming bandwidth by filtering `amount_cents == 0` events upstream. Low implementation cost lets an agent draft the filter in seconds. Yet boundary inspection and differential checks reveal an unstated downstream consumer invariant: fee calculation depends on counting **every** billable lifecycle event (`-EUR 100.00` silent fee loss per 1,000 events even while JSON schemas pass). Desire-Driven Development judgment **rejects the upstream filter despite cheap implementation**, retains the boundary invariant, and redirects the desire toward consumer-side reporting views instead.

---

## 3. Foundational Principles

1. **Desire precedes specification.** Specifications constrain intent; they rarely supply the creative spark worth building.
2. **Imagination grows more valuable as implementation gets cheaper.** When execution is abundant, problem framing and judgment dominate.
3. **Explore ideas rapidly and proportionately.** Match exploration spend to uncertainty and risk.
4. **Validate demand before disproportionate investment.** Separate demo excitement from verified user or operational value.
5. **Explore multiple hypotheses in parallel.** Test competing directions concurrently when cheap, before locking into one.
6. **Delegate execution without delegating responsibility.** Agents and automation execute; humans remain accountable for intent, safety, and outcomes.
7. **Verification must scale with generation.** Faster creation without commensurate verification merely produces failures faster.
8. **Measure outcomes rather than output.** Code volume and shipped features are activity metrics; real value lies in verified system and human outcomes.
9. **Preserve accumulated understanding.** Parked or discarded explorations still yield reusable knowledge and sharper constraints.
10. **Build interconnected value rather than isolated artifacts.** Prefer work whose primitives and insights compound across a broader whole.

---

## 4. Ecosystem-Driven Innovation

> **No idea is too small if it contributes to the bigger picture.**

An experiment does not have to become an independent standalone business to create real value. It can contribute reusable components, shared infrastructure, accumulated knowledge, engineering capability, reputation, distribution, complementary functionality, or empirical validation of a broader thesis.

**Guardrail against sprawl:** Contribution potential never justifies unnecessary coupling, unmaintained clutter, or ignoring opportunity cost and ongoing maintenance burden.

---

## 5. Relationship to Existing Methodologies

Desire-Driven Development incorporates rather than replaces established engineering and discovery practices:

| Methodology | Primary Focus | Role Within Desire-Driven Development |
|---|---|---|
| **Test-Driven Development (TDD)** | Unit correctness & modular design | Tight implementation feedback once building begins. |
| **Behaviour-Driven Development (BDD)** | Shared examples across roles | Bridges validated desire and readable acceptance scenarios. |
| **Domain-Driven Design** *(Eric Evans, 2003)* | Bounded contexts & ubiquitous language | Preserves semantic clarity across interconnected products. |
| **Specification-Driven Development (SDD)** | Explicit human- and machine-readable intent | Governs transition from validated desire to constrained implementation. |
| **Acceptance Test-Driven Development (ATDD)** | Executable acceptance criteria | Grounds verification against agreed intent before release. |
| **Lean Startup** | Validated learning & MVP disproof | Supplies empirical demand falsification without throwaway semantic debt. |
| **Continuous Discovery** *(Teresa Torres)* | Continuous customer interviews & tests | Anchors demand validation in ongoing evidence. |
| **Outcome-Driven Innovation (ODI)** *(Anthony Ulwick)* | Underserved jobs & outcome metrics | Links framing and post-release measurement to concrete outcomes. |
| **Intent-Driven Development (IDD)** | Declarative intent over manual syntax | Aligns execution fidelity with verified outcomes. |

---

## 6. Complementary Relationship to Meaningful Engineering

> **Desire-Driven Development** expands our ability to turn desires into reality.
> **Meaningful Engineering** ensures that reality stays understood, coherent, verified, and accountable.

Both belong together: abundant implementation without understanding leads to fragile systems; understanding without imagination misses what is worth creating.
