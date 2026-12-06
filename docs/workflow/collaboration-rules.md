# Collaboration rules: Benni, Claude, Codex

Binding for every Levtos repository. These rules were decided by Benni between
2026-10-27 and 2026-11-03 and first recorded for Wuschel/Prisma in
[Levtos/prisma#74](https://github.com/Levtos/prisma/issues/74). They apply
across all repositories; #74 keeps only Prisma-specific rules. They complement
the [working rules](working-rules.md) and [agent orchestration](agent-orchestration.md)
and do not repeat them.

## Role split: Claude analyses, Codex builds

- **Benni** is the architect. He decides scope, product behaviour and the Live
  gate. Conversation is at eye level; nothing is changed in his systems without
  asking first.
- **Claude** (`levtos-claude`) does analysis, root-cause search, measurements,
  live checks (read-only), PR reviews, and writes assignment Issues and Codex
  prompts. Analysis helpers (local scripts, private evaluations) are allowed.
- **Codex** (`levtos-codex`) builds. It receives only build assignments based on
  a finished analysis, with a clear goal, packages and acceptance criteria. No
  analysis-only or prototype assignments go to Codex; its weekly budget is
  limited (decided 2026-11-03).
- Claude changes product code only when Benni assigns an Issue to
  `agent:claude`, or in the emergency case: Codex budget exhausted **and** a
  severe defect.

## Decisions and Go live on GitHub

- What is decided in a chat is written to GitHub afterwards: a durable rule into
  the repository's Arbeitsbasis Issue or `control/docs/`, a work decision into the
  work Issue. Claude records Gos and chat decisions itself.
- A Go does not need the word "Go". If Benni refers to a step as running or
  intended to run (for example "Codex is working on b20"), it counts as Go and
  Claude records it (2026-11-01).
- Claude may merge its own PRs once CI is green.

## Communicating with Benni

- Answer the actual question first, briefly, with clear logic; use plain
  language when needed. Resolve contradictions with earlier statements
  explicitly.
- Do not ask what can be read in code, Issues, decision records or Home
  Assistant. Ask only real decisions.
- Never attribute a mistake to Benni without evidence; mark assumptions as
  assumptions.
- Prompts for Codex are always one complete, copyable block.

## Writing assignments

- **Test cases up front:** the review or assignment already lists the decisive
  cases as concrete synthetic tests (for example "same title after off/on counts
  2"). Codex must have them green before reporting (2026-11-01).
- **Complete conditions:** every condition also names what must not break (for
  example "the transition guard stays intact").
- **Size:** corrections and rule changes to existing functions are small by
  default. Large only for a new function, a database migration or a change to
  truth logic.
- Every prompt includes: fix missing or outdated dependencies, lockfiles and
  security updates without stopping; maintain the `CHANGELOG.md` entry when a
  release can result; test locally only the changed modules.

## Betas are one assignment with work packages

- A beta is **one** assignment divided into packages. Packages are built in
  sequence; **one** version is released when all packages are done. New findings
  go into the next beta as a package, not into a chain of small betas
  (2026-11-02). A separate release only when Benni is blocked.
- No tests run while packages are being built. Required test cases are written
  as tests and run **once at the end** together with the complete CI. Claude
  reviews once across all packages. Codex decides open detail questions and
  justifies them briefly (2026-11-02). The full pre-release gate of the working
  rules stays unchanged.

## Stability before measurement thresholds

- **Home Assistant must never become unstable through our software.** That is
  the top goal (2026-11-03).
- Release gates check correctness and stability: no data loss, no reconnect
  storm, no unavailable sensors, atomicity, ordering, Home Assistant remains
  usable.
- Latency and throughput values are **targets**. They are measured and reported
  but never block a beta that is clearly better than the live state.
- A fix for a live outage ships immediately as a hotfix once its correctness
  tests are green; improvements follow in the next beta.
- The three-attempt limit of the working rules applies to correctness failures.
  A missed target is reported and the release continues.
- Overload is never answered with reconnecting or retry loops.
