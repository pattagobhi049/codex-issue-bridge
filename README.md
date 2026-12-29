# codex-issue-bridge

> An open-source agent that turns labeled GitHub issues into reviewed draft PRs using the Codex SDK — sandboxed, human-approved, maintainer-first.

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Status: alpha](https://img.shields.io/badge/status-alpha-orange.svg)](#status)

---

## What it does

`codex-issue-bridge` automates the most repetitive loop in open-source maintenance: turning a well-described issue into a draft pull request.

When a maintainer applies the `codex-agent` label to an issue, the agent:

1. Reads the issue and the repository context.
2. Plans a minimal, testable fix.
3. Implements the change inside an isolated worktree.
4. Runs the project's test suite.
5. Opens a **draft** pull request that links back to the issue.

No external write happens without explicit human approval. The PR is always a draft, so a maintainer remains the final decision-maker.

---

## Why

Maintainers spend a large share of their time on triage and first-draft work: reproducing issues, sketching a fix, writing a PR description. That work is repetitive, well-scoped, and exactly the kind of task an agent can prepare — **as long as a human still reviews and merges**.

`codex-issue-bridge` is deliberately narrow. It is not a general coding assistant and it does not merge code. It reduces first-draft workload while keeping maintainers in control.

---

## How it works

```
Issue labeled "codex-agent"
        │
        ▼
┌───────────────────────────────┐
│  GitHub Action (workflow)     │
│  - checks out repo            │
│  - creates isolated worktree  │
└───────────────┬───────────────┘
                ▼
┌───────────────────────────────┐
│  Codex SDK (sandboxed)        │
│  Sandbox.workspace_write      │
│  ApprovalMode.deny_all        │
│  - plan → edit → run tests    │
└───────────────┬───────────────┘
                ▼
┌───────────────────────────────┐
│  Human approval gate          │
│  - diff shown                 │
│  - explicit "yes" required    │
└───────────────┬───────────────┘
                ▼
┌───────────────────────────────┐
│  Deterministic harness        │
│  - git commit / push          │
│  - open DRAFT pull request    │
└───────────────────────────────┘
```

The model writes code. Everything that touches the outside world — commit, push, PR creation — is handled by ordinary Python code in the harness, so every external action is auditable and independent of model behavior.

---

## Quick start

### 1. Add the workflow

Copy `.github/workflows/codex-issue.yml` into your repository.

### 2. Add repository secrets

| Secret | Purpose |
|---|---|
| `OPENAI_API_KEY` | Codex SDK authentication |
| `GITHUB_TOKEN` | Provided automatically by GitHub Actions |

### 3. Label an issue

Create a label named `codex-agent` and apply it to an issue. The workflow runs, and a draft PR appears when the run completes.

---

## Configuration

| Variable | Required | Description |
|---|---|---|
| `OPENAI_API_KEY` | Yes | Codex SDK API key |
| `GITHUB_TOKEN` | Yes | GitHub token with `contents: write`, `issues: write`, `pull-requests: write` |
| `GITHUB_REPOSITORY` | Yes | Set automatically by Actions (`owner/repo`) |
| `ISSUE_NUMBER` | Yes | Set automatically by Actions |
| `ALLOW_PUSH` | No | In CI, must be `true` for the agent to push. Default: `false` (stops after staging) |

---

## Safety model

`codex-issue-bridge` is built around three guardrails:

- **Bounded execution** — the agent runs in an isolated worktree with `Sandbox.workspace_write` and `ApprovalMode.deny_all`. It can edit files but cannot escape the workspace or trigger external side effects.
- **Human-in-the-loop by default** — the agent stops before any push and requires explicit approval. In CI it only pushes when `ALLOW_PUSH=true` is set.
- **Draft-only output** — every PR is opened as a draft. A human must mark it ready for review and merge it.

The agent never runs `git push` or opens a PR through the model. Those steps are deterministic harness code.

---

## Project structure

```
codex-issue-bridge/
├── agent.py                        # Core agent: issue → plan → code → draft PR
├── .github/workflows/
│   └── codex-issue.yml             # Label-triggered GitHub Action
├── requirements.txt
├── LICENSE
└── README.md
```

---

## Local usage

```bash
pip install -r requirements.txt

export OPENAI_API_KEY="..."
export GITHUB_TOKEN="..."
export GITHUB_REPOSITORY="owner/repo"
export ISSUE_NUMBER="123"

python agent.py
```

In local mode the agent prints the diff and waits for an interactive `yes` before committing or pushing.

---

## Roadmap

- [ ] Multi-language test detection
- [ ] Configurable approval policy (label-based, comment-based, or interactive)
- [ ] Review-comment handling for existing draft PRs
- [ ] Support for issue templates with structured reproduction steps
- [ ] Opt-in telemetry for maintainer feedback (off by default)

---

## Status

Alpha (`v0.1.0`). The Codex SDK is evolving; the exact class names, hook signatures, and sandbox constants used in `agent.py` should be verified against the current SDK documentation before production use. The overall architecture — sandboxed execution, human approval, draft-only PRs — is stable and intentionally conservative.

---

## Contributing

Issues and pull requests are welcome. Please read `CONTRIBUTING.md` before opening a PR. For changes that affect the approval or sandbox model, open an issue first so the design can be discussed.

---

## License

Apache-2.0. See [LICENSE](LICENSE).
