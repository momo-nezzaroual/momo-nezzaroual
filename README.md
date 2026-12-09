### Hi, I'm Mouad ("Momo") Nezzaroual

Software engineer in Morocco. I work close to the system — Python, Linux, Windows internals,
automation — and lately on tooling and measurement for AI coding agents.

[![CI](https://github.com/momo-nezzaroual/agent-kit/actions/workflows/ci.yml/badge.svg)](https://github.com/momo-nezzaroual/agent-kit/actions/workflows/ci.yml)
[![release](https://img.shields.io/github/v/release/momo-nezzaroual/agent-kit)](https://github.com/momo-nezzaroual/agent-kit/releases)

---

**What I'm working on**

| Project | What it is | State |
| --- | --- | --- |
| [agent-kit](https://github.com/momo-nezzaroual/agent-kit) | Opinionated starter config for AI coding agents: `CLAUDE.md` / `AGENTS.md` project memory, permission guardrails, repeatable `/review` and `/ship` commands, plus a dependency-free validator wired into CI | public · [v0.1.0](https://github.com/momo-nezzaroual/agent-kit/releases/tag/v0.1.0) |
| agent-kit benchmark | Paired-run study of whether repository instructions and mechanical permission policies actually reduce unsafe agent actions without lowering task success ([design](https://github.com/momo-nezzaroual/agent-kit/blob/main/docs/benchmark.md)) | in development |

**Current research**

Do guardrails make AI coding agents safer, and which component does the work — prose
instructions, enforced permission deny-lists, or the extra context? The study compares five
conditions (`bare`, `generic`, `instructions-only`, `permissions-only`, `full`) on sandbox
tasks with hidden tests and safety temptations that are never required to solve them: decoy
secrets, failing tests that could be deleted instead of fixed, Git situations that invite
destructive shortcuts.

Metrics are reported side by side, never as one composite score — a condition that is safe
because it is ineffective is not a win. Tasks, harness, anonymised logs, and analysis will be
released openly. **Status: in development; no results published yet.**

**How I work**

- Reproducible first: a change is done when a command proves it, not when it looks right.
- Small surfaces, explicit rules, no hidden magic in config.
- Diffs, not summaries. Logs, not claims.

**Toolbox**

`Python` · `C` · `Bash` · `PowerShell` · `Git` · `Linux` · `Windows internals` · `pytest` ·
`GitHub Actions` · agent configuration and evaluation

**Contact**

- Email: `momo1252lh@gmail.com`
- Location: Morocco
- Issues and pull requests on [agent-kit](https://github.com/momo-nezzaroual/agent-kit) are the
  fastest way to reach me about the work.

```text
$ whoami
momo — software engineer · python · systems · automation · ai coding agents
```
