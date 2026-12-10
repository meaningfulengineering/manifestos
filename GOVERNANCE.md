# Governance & Evolution

**Attribution:** Founded by Sneat Co. Open to everyone.
**Disclosure:** No separate independent legal foundation or nonprofit entity exists at this stage. This repository maintains an open, vendor-neutral philosophical baseline separate from commercial product roadmaps.

## 1. Version Immutability

Every published version of a manifesto resides at an immutable versioned path (for example, [`meaningful-engineering/v0.1/en.md`](./meaningful-engineering/v0.1/en.md) and [`desire-driven-development/v0.1/en.md`](./desire-driven-development/v0.1/en.md)).

- Once tagged or published as a release baseline, a versioned file is **never silently rewritten**.
- Substantive changes advance the version (`v0.1` -> `v0.2` -> `v0.9` -> `v1.0`) and are recorded with rationale in [`CHANGELOG.md`](./CHANGELOG.md).

## 2. Ratification, Quorum, Dissent & Recusal Procedure

### Draft & Candidate Progression (`v0.1` -> `v1.0`)
1. **Proposal Window:** Any proposed amendment is opened as a public pull request referencing affected clauses and accompanying `CHANGELOG.md` entry. Substantive changes require a public comment period of at least **14 days** during `v0.x` drafts and **30 days** for a `v1.0` ratification candidate.
2. **Ratification Quorum:** A version tag advances to `ratified` only when approved by the designated editorial lead plus a **>= 2/3 supermajority of voting stewards** (when 3 or more independent stewards are seated) after passing independent critical review with zero unresolved blocking technical contradictions.
3. **Dissent & Disposition Record:** Every substantive critique, counterexample, or dissenting objection submitted during a comment window receives an explicit disposition (`accepted`, `deferred-with-rationale`, or `declined-with-technical-reply`) logged in `CHANGELOG.md`. Documented dissent is preserved rather than erased.
4. **Conflict-of-Interest Recusal:** Stewards or reviewers commercially affiliated with Sneat Co. (or any sponsoring vendor) **must recuse** from tie-breaking votes on matters affecting commercial product exclusivity, vendor neutrality, or attribution carveouts.

### Stewardship Transition Trigger
Once **>= 3 independent organizations** maintain conformant open implementations or adopt the companion specifications in production workflows, Sneat Co. commits to initiating a multi-party steward council (with independent maintainer representation or neutral fiscal hosting) so no single commercial vendor exercises unilateral control over manifesto or core specification direction.

## 3. Multi-Language Support Roadmap

- **`v0.1` Baseline:** Published in **English only** (`*/v0.1/en.md`) to keep one canonical baseline across independent reviews without divergent translations drifting during rapid `v0.x` iteration.
- **`v0.2+` Localization Plan:** Follow the `<version>/<locale>.md` convention (matching [`specscore.md`](https://specscore.md)'s Astro locale-subtree `src/pages/<locale>/...` routing and reciprocal `hreflang` sitemaps). Localized editions may quote non-English primary source material natively alongside English translations.
