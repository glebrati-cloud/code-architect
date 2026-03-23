# Code Architect - Claude Skill

> **Staff-engineer-level architecture review for any codebase.** Not a linter. Not a checklist. A deep analysis grounded in CS theory.

[![Claude Skill](https://img.shields.io/badge/Claude-Skill-blueviolet?style=for-the-badge)](https://github.com/glebrati-cloud/code-architect)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)
[![Stars](https://img.shields.io/github/stars/glebrati-cloud/code-architect?style=for-the-badge)](https://github.com/glebrati-cloud/code-architect/stargazers)

---

## What is this?

A Claude skill that performs **deep software architecture analysis** at a level you would expect from a principal engineer or PhD in computer science. It goes far beyond "use more comments" or "this function is too long."

```
You:    "Review the architecture of this project"
Claude: *maps dependency graph, computes coupling metrics, identifies cyclic
         dependencies, detects anti-patterns, analyzes algorithmic complexity,
         evaluates resilience, produces a prioritized refactoring roadmap*
```

---

## The 6-Phase Analysis Framework

```
Phase 1: STRUCTURAL RECONNAISSANCE
  Dependency graph (DAG) + cycle detection
  Fan-in/fan-out coupling metrics
  Martin's instability metric (I = Ce/(Ca+Ce))
  Layer boundary violations
  Component cohesion (LCOM)

Phase 2: COMPLEXITY ANALYSIS
  Cyclomatic complexity mapping
  Cognitive complexity (nesting, state mutation)
  Asymptotic complexity (hidden O(n^2))
  Concurrency: deadlocks, race conditions, TOCTOU

Phase 3: DESIGN PATTERN ANALYSIS
  Pattern detection (GoF + architectural)
  Anti-pattern detection (God Object, Shotgun Surgery,
    Feature Envy, Distributed Monolith, etc.)
  Pattern appropriateness evaluation

Phase 4: API & INTERFACE DESIGN
  Interface segregation
  Contract honesty
  Type system utilization
  Hyrum's Law risk assessment

Phase 5: RESILIENCE & OPERABILITY
  Failure mode analysis (cascading failures)
  Circuit breakers, retry strategies
  Observability (logging, metrics, tracing)
  Data integrity (transactions, idempotency)

Phase 6: EVOLUTION & MAINTAINABILITY
  Change impact / blast radius analysis
  Technical debt classification (Fowler's quadrant)
  Prioritized refactoring roadmap with effort estimates
```

---

## Sample Output

```markdown
# Architecture Review: payment-service

## Executive Summary
Solid domain modeling but cyclic dependencies between billing
and notification modules create distributed monolith risk.
O(n^2) in batch processing will hit a wall at ~10K txns/day.

## Critical Findings
- Cyclic dependency: billing <-> notification (violates ADP)
- O(n^2) in BatchProcessor.reconcile()
- No circuit breaker on Stripe API calls

## Metrics
| Module  | Fan-in | Fan-out | Instability | Assessment      |
|---------|--------|---------|-------------|-----------------|
| billing |   8    |   12    |    0.60     | Unstable (ok)   |
| core    |  15    |    3    |    0.17     | Stable (ok)     |
| utils   |  22    |    0    |    0.00     | Too stable      |

## Refactoring Roadmap
1. Extract notification interface (2 days)
2. Add Stripe circuit breaker (1 day)
3. Index-based batch reconciliation (3 days)
4. Decompose utils into domain modules (1 week)
```

---

## Theoretical Foundations

| Principle | What it catches |
|-----------|----------------|
| **SOLID** (Martin) | Responsibility violations, rigid interfaces |
| **Package Principles** | Dependency cycles, stability issues |
| **Law of Demeter** | Excessive coupling chains |
| **Conway's Law** | Architecture-org misalignment |
| **Lehman's Laws** | Systems resisting evolution |
| **Parnas's Info Hiding** | Leaky abstractions |
| **Amdahl's Law** | Concurrency bottlenecks |
| **CAP Theorem** | Distributed system trade-off errors |
| **Hyrum's Law** | Fragile implicit contracts |

---

## Installation

```bash
claude skill install glebrati-cloud/code-architect
```

Or copy [`SKILL.md`](./SKILL.md) into your Claude skills directory.

---

## Usage

```
"Review the architecture of this project"
"What are the biggest code smells here?"
"Analyze coupling between modules"
"Is this ready to scale to 100x traffic?"
"Assess technical debt and propose a roadmap"
"Review this PR from an architecture perspective"
```

---

## Who this is for

- **Senior/Staff Engineers** wanting a second opinion
- **Tech Leads** evaluating codebase health
- **Engineering Managers** needing tech debt assessments
- **Developers** leveling up their architecture thinking
- **Anyone** inheriting a codebase and needing to understand it fast

---

## Contributing

PRs welcome! Especially new analysis heuristics, language-specific patterns, case studies, and academic references.

## License

MIT

---

<p align="center">
  <b>Built by <a href="https://github.com/glebrati-cloud">Gabriel Lebrati</a></b><br>
  <sub>Architecture review that thinks like a principal engineer</sub>
</p>
