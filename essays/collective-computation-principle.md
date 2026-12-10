# The Collective Computation Principle

*Companion essay to **Principle 6 (`Make understanding cumulative`)** of the [Meaningful Engineering Manifesto](../meaningful-engineering/v0.1/en.md).*

> **Compute privately where necessary.**
> **Compute collectively where possible.**
> **Never repeat computation unnecessarily.**

---

## 1. Optimization Principle, Not Unconditional Guarantee

Modern engineering workflows waste immense compute and inference repeatedly indexing the same dependencies, parsing unchanged structures, and rediscovering system boundaries from scratch across every session, developer, worktree, and agent run.

However, **"Never repeat computation unnecessarily"** is strictly an **optimization objective**, not a blind caching mandate. Recomputation remains mandatory whenever:

- **Correctness** or transitive dependency changes put cached assumptions in doubt.
- **Verification** requires clean execution against fresh inputs or candidate builds (`Rehearse` assurance).
- **Freshness** constraints expire or underlying repositories advance beyond the recorded digest.
- **Security, licensing, or privacy** boundaries forbid cross-scope sharing or demand short TTLs / deletion propagation.
- **Reproducibility** requires an uncached rebuild or clean environment run.
- **Changed assumptions** alter consumer expectations, business invariants, or compiler rules.

If an optimization compromises trust, recompute.

## 2. Privacy & Trust Boundaries

1. **Private by default:** Source code, internal dependency graphs, private specifications, and organization-specific artifacts remain strictly within private scope (`session`, `worktree`, `repo`, `team`, `org`) unless explicitly authorized for wider sharing.
2. **Content hashes do not create privacy:** Hashing a secret file produces a deterministic confirmation oracle if exposed in an unsalted shared lookup key. Private cache lookups must bind tenant/project isolation and access checks rather than relying on hash opacity.
3. **Verified provenance against poisoning:** Shared artifacts must carry cryptographic or deterministic digest provenance binding exact inputs, compiler/model versions, and dependencies so unverified third-party claims cannot quietly substitute for verified facts.
4. **Value before network effects:** Cumulative computation must pay for itself immediately across local developer sessions, worktrees, CI runs, and teams before assuming any cross-organization collective network exists.
