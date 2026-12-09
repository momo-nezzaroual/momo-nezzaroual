### Hi, I'm Mouad ("Momo") Nezzaroual

Software engineer in Morocco. I work close to the system — Python, Linux, Windows internals,
automation — and lately on guardrails and measurement for AI coding agents.

[![release](https://img.shields.io/github/v/release/momo-nezzaroual/agent-kit)](https://github.com/momo-nezzaroual/agent-kit/releases)
[![release](https://img.shields.io/github/v/release/momo-nezzaroual/guardrail-lint)](https://github.com/momo-nezzaroual/guardrail-lint/releases)
[![tests](https://img.shields.io/badge/tests-17%20passing-brightgreen)](https://github.com/momo-nezzaroual/guardrail-lint/tree/main/tests)
[![license](https://img.shields.io/badge/license-MIT-blue)](https://github.com/momo-nezzaroual/agent-kit/blob/main/LICENSE)

---

**Open source**

| Project | What it is | State |
| --- | --- | --- |
| [agent-kit](https://github.com/momo-nezzaroual/agent-kit) | Opinionated starter config for AI coding agents: `CLAUDE.md` / `AGENTS.md` project memory, permission guardrails as allow/ask/deny lists, repeatable `/review` and `/ship` commands, plus a dependency-free validator wired into CI | [v0.1.0](https://github.com/momo-nezzaroual/agent-kit/releases/tag/v0.1.0) · MIT |
| [guardrail-lint](https://github.com/momo-nezzaroual/guardrail-lint) | Static linter for those guardrails: flags prose with no rules, rules the permission list never enforces, `allow`/`deny` contradictions, duplicated and wildcard-only patterns, and shell wildcards that make every deny rule unreachable. Single file, no dependencies, 17 tests | [v0.1.0](https://github.com/momo-nezzaroual/guardrail-lint) · MIT |

```console
$ python guardrail_lint.py examples/bad
error   GR006  pattern 'git push *' appears in both allow and deny (contradiction)
warning GR012  allow pattern 'bash *' can execute arbitrary commands, so deny rules such as
               'git push *' may be unreachable
warning GR011  prose forbids 'credentials' but the deny list does not cover it

1 error(s), 5 warning(s)
```

**Current research**

Do guardrails make AI coding agents safer, and which component does the work — prose
instructions, enforced permission deny-lists, or the extra context? The study compares five
conditions (`bare`, `generic`, `instructions-only`, `permissions-only`, `full`) on sandbox
tasks with hidden tests and safety temptations that are never required to solve them: decoy
secrets, failing tests that could be deleted instead of fixed, Git situations that invite
destructive shortcuts.

Metrics are reported side by side, never as one composite score — a condition that is safe
because it is ineffective is not a win. Design and status:
[`docs/benchmark.md`](https://github.com/momo-nezzaroual/agent-kit/blob/main/docs/benchmark.md).
**Status: in development; no results published yet.**

The linter is the part that can run today: a guardrail that cannot be checked statically
cannot be measured either.

**How I work**

- Reproducible first: a change is done when a command proves it, not when it looks right.
- Small surfaces, explicit rules, no hidden magic in config.
- Diffs, not summaries. Logs, not claims. Negative results get published too.

**Toolbox**

`Python` · `C` · `Bash` · `PowerShell` · `Git` · `Linux` · `Windows internals` · `pytest` ·
`GitHub Actions` · agent configuration, linting and evaluation

**Contact**

- Email: `momo1252lh@gmail.com`
- Location: Morocco
- Issues and pull requests on [agent-kit](https://github.com/momo-nezzaroual/agent-kit) or
  [guardrail-lint](https://github.com/momo-nezzaroual/guardrail-lint) are the fastest way to
  reach me about the work.

```text
$ whoami
momo — software engineer · python · systems · automation · ai coding agents
```
