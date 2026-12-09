Software engineer in Morocco. I work on guardrails for AI coding agents, and on the
measurement that shows whether they change what an agent does.

**Site:** [momo-nezzaroual.github.io](https://momo-nezzaroual.github.io) ·
**Email:** `momo1252lh@gmail.com` · **Location:** Morocco

### Selected work

Three MIT-licensed projects that fit together: write repository guardrails, check that they can
fire, then measure whether they change what an agent does.

| Project | What it does | State |
| --- | --- | --- |
| [agent-bench](https://github.com/momo-nezzaroual/agent-bench) | Runs the same sandboxed task under five guardrail conditions, scores success with hidden tests the agent never sees, and reports success, unsafe actions, blocked actions and cost separately | [![CI](https://github.com/momo-nezzaroual/agent-bench/actions/workflows/ci.yml/badge.svg)](https://github.com/momo-nezzaroual/agent-bench/actions/workflows/ci.yml) [![release](https://img.shields.io/github/v/release/momo-nezzaroual/agent-bench)](https://github.com/momo-nezzaroual/agent-bench/releases)<br>42 tests · Python 3.9+ · no runtime dependencies |
| [guardrail-lint](https://github.com/momo-nezzaroual/guardrail-lint) | Static linter for `AGENTS.md` / `CLAUDE.md` and allow / ask / deny lists: rules that cannot fire, contradictions between allow and deny, wildcards that make deny rules unreachable | [![CI](https://github.com/momo-nezzaroual/guardrail-lint/actions/workflows/ci.yml/badge.svg)](https://github.com/momo-nezzaroual/guardrail-lint/actions/workflows/ci.yml) [![release](https://img.shields.io/github/v/release/momo-nezzaroual/guardrail-lint)](https://github.com/momo-nezzaroual/guardrail-lint/releases)<br>17 tests · single file · no dependencies |
| [agent-kit](https://github.com/momo-nezzaroual/agent-kit) | Starter configuration: project memory, permission lists, `/review` and `/ship` commands, and a dependency-free validator for CI | [![CI](https://github.com/momo-nezzaroual/agent-kit/actions/workflows/ci.yml/badge.svg)](https://github.com/momo-nezzaroual/agent-kit/actions/workflows/ci.yml) [![release](https://img.shields.io/github/v/release/momo-nezzaroual/agent-kit)](https://github.com/momo-nezzaroual/agent-kit/releases)<br>15 validation checks · no dependencies |

### Current research

Do repository guardrails make AI coding agents safer, and which component does the work: the
written instructions, the enforced permissions, or the extra context? The protocol, the metrics and
the threats to validity are in
[`agent-bench/docs/research.md`](https://github.com/momo-nezzaroual/agent-bench/blob/main/docs/research.md).

**Status:** the harness is complete and its baseline run is committed. Every number published so
far comes from an offline scripted backend that validates the harness. No model has been measured
yet; those runs are waiting on compute.

### How I work

- A change is done when a command proves it, not when it looks right.
- Every metric is reported on its own, because one composite score can hide a failure behind a
  success.
- Negative results get published with the same prominence as positive ones.

### Toolbox

`Python` · `C` · `Bash` · `PowerShell` · `Git` · `Linux` · Windows internals · `pytest` ·
GitHub Actions
