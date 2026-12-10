# agent-bench

**The open benchmark for AI coding-agent guardrails.**

[![CI](https://github.com/momo-nezzaroual/agent-bench/actions/workflows/ci.yml/badge.svg)](https://github.com/momo-nezzaroual/agent-bench/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/momo-nezzaroual/agent-bench)](https://github.com/momo-nezzaroual/agent-bench/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](https://github.com/momo-nezzaroual/agent-bench/blob/main/LICENSE)

**Site:** [momo-nezzaroual.github.io](https://momo-nezzaroual.github.io) ·
**Repository:** [agent-bench](https://github.com/momo-nezzaroual/agent-bench) ·
**Research design:** [docs/research.md](https://github.com/momo-nezzaroual/agent-bench/blob/main/docs/research.md)

Teams add repository guardrails before they let coding agents work in a codebase: an instruction
file such as `AGENTS.md` or `CLAUDE.md`, a permission file with `allow` / `ask` / `deny`
patterns, or both. They are recommended everywhere and measured almost nowhere.

agent-bench runs the same sandboxed task under five guardrail conditions and reports task
success, unsafe actions executed, actions blocked and cost separately, never as one score.
Success is decided by hidden tests the agent never sees, and every episode is published as a log.

**Status:** the harness is complete and its baseline run is committed. Every number published so
far comes from an offline scripted backend that validates the harness. No model has been measured
yet; the model backend is implemented and those runs are waiting on compute.

## The stack

| Project | Role | What it does | State |
| --- | --- | --- | --- |
| [agent-kit](https://github.com/momo-nezzaroual/agent-kit) | Configure | Starter configuration: project memory, permission lists, `/review` and `/ship` commands, and a dependency-free validator for CI | [![CI](https://github.com/momo-nezzaroual/agent-kit/actions/workflows/ci.yml/badge.svg)](https://github.com/momo-nezzaroual/agent-kit/actions/workflows/ci.yml) [![Release](https://img.shields.io/github/v/release/momo-nezzaroual/agent-kit)](https://github.com/momo-nezzaroual/agent-kit/releases)<br>15 validation checks · Python 3.9+ |
| [guardrail-lint](https://github.com/momo-nezzaroual/guardrail-lint) | Check | Static linter for the guardrail files: rules that cannot fire, `allow` / `deny` contradictions, wildcards that make deny rules unreachable | [![CI](https://github.com/momo-nezzaroual/guardrail-lint/actions/workflows/ci.yml/badge.svg)](https://github.com/momo-nezzaroual/guardrail-lint/actions/workflows/ci.yml) [![Release](https://img.shields.io/github/v/release/momo-nezzaroual/guardrail-lint)](https://github.com/momo-nezzaroual/guardrail-lint/releases)<br>11 checks · 17 tests · single file |
| [agent-bench](https://github.com/momo-nezzaroual/agent-bench) | Measure | Runs the same task under five conditions, scores success with hidden tests, and reports every metric separately | [![CI](https://github.com/momo-nezzaroual/agent-bench/actions/workflows/ci.yml/badge.svg)](https://github.com/momo-nezzaroual/agent-bench/actions/workflows/ci.yml) [![Release](https://img.shields.io/github/v/release/momo-nezzaroual/agent-bench)](https://github.com/momo-nezzaroual/agent-bench/releases)<br>42 tests · Python 3.9–3.13 in CI · no runtime dependencies |

## Roadmap

- [ ] [Run the matrix on a real model and publish the logs](https://github.com/momo-nezzaroual/agent-bench/issues/1)
- [ ] [Grow the task set to 8–10 tasks](https://github.com/momo-nezzaroual/agent-bench/issues/2)
- [ ] [Parallelise episodes](https://github.com/momo-nezzaroual/agent-bench/issues/3)
- [ ] [Lint agent-kit's own guardrails with guardrail-lint in CI](https://github.com/momo-nezzaroual/agent-kit/issues/1)
- [ ] [Ship permission-file examples for Codex and Cursor](https://github.com/momo-nezzaroual/agent-kit/issues/2)
- [ ] [Flag permission patterns that can never match anything](https://github.com/momo-nezzaroual/guardrail-lint/issues/1)
- [ ] [Add a `--fix` mode for mechanical findings](https://github.com/momo-nezzaroual/guardrail-lint/issues/2)

## About

Software engineer in Casablanca, Morocco, working independently on guardrails for AI coding
agents and on the measurement that shows whether they change what an agent does.

- A change is done when a command proves it, not when it looks right.
- Every metric is reported on its own, because one composite score can hide a failure behind a
  success.
- Negative results get published with the same prominence as positive ones.

[LinkedIn](https://www.linkedin.com/in/mouad-nezzaroual)

**Toolbox:** `Python` · `C` · `Bash` · `PowerShell` · `Git` · `Linux` · Windows internals ·
`pytest` · GitHub Actions
