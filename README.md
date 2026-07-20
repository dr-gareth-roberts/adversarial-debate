<div align="center">

<img src="github_adv_testing.jpg" alt="Adversarial Debate hero" width="100%" />

# Adversarial Debate

### AI Red Team Security Testing Framework

**A multi-agent mesh that finds security vulnerabilities in code, debates them, and returns an auditable verdict.**

[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![CI](https://github.com/dr-gareth-roberts/adversarial-debate/actions/workflows/ci.yml/badge.svg)](https://github.com/dr-gareth-roberts/adversarial-debate/actions/workflows/ci.yml)
[![Licence: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Code style: ruff](https://img.shields.io/badge/code%20style-ruff-000000.svg)](https://github.com/astral-sh/ruff)
[![Type Checked: mypy](https://img.shields.io/badge/type%20checked-mypy-blue.svg)](https://mypy-lang.org/)
[![Security: bandit](https://img.shields.io/badge/security-bandit-yellow.svg)](https://bandit.readthedocs.io/)

[Quickstart](#quickstart) •
[Architecture](#architecture) •
[Documentation](docs/index.md) •
[Examples](examples/) •
[Contributing](CONTRIBUTING.md)

</div>

---

## What it does

Adversarial Debate analyses source code with a mesh of specialised LLM agents, each probing from a different angle — exploits, logic bugs, resilience failures, and crypto weaknesses. A cross-examination pass debates the raw findings, and an **Arbiter** consolidates them into a single prioritised verdict with confidence scoring. Every step is recorded to an append-only audit ledger so any run can be replayed and inspected.

It ships with a **deterministic demo mode** (mock provider) that needs no API keys, so the full pipeline can be run and its output reproduced byte-for-byte.

## Design principles

- **Fail-closed safety.** When an agent errors, times out, or returns malformed output, the pipeline degrades to a safe state rather than silently dropping findings. A run that cannot complete its checks does not report "clean".
- **Deterministic auditability.** The mock provider produces identical findings on every run, and every agent action is appended to an immutable JSONL ledger (`0600`-permissioned, idempotency-keyed) for after-the-fact review.
- **Pipeline reliability.** Agents run in parallel under a concurrency limit with per-agent isolation, so a single failing agent cannot abort the run.
- **Supply-chain hygiene.** Dependencies are pinned via `uv.lock`, scanned with `pip-audit` and `bandit` in CI, and tracked by Dependabot.

## Key capabilities

- **Multi-agent architecture** covering OWASP Top 10, logic bugs, resilience failures, and crypto weaknesses
- **Confidence scoring** with severity and exploitability assessment
- **Cross-examination + Arbiter** to deduplicate, debate, and prioritise findings into one verdict
- **Hardened Docker sandbox** for safe execution of untrusted code
- **Event-sourced audit trail** via the append-only bead ledger
- **Pluggable providers**: Anthropic, OpenAI, Azure OpenAI, Ollama, and a deterministic mock
- **Multiple output formats**: JSON, Markdown, HTML, and SARIF (for code-scanning integrations)

## Architecture

```mermaid
flowchart TD
    Target["Target code<br/>(file or directory)"] --> CLI["CLI / Pipeline service"]
    CLI --> Orchestrator["ChaosOrchestrator<br/>builds AttackPlan"]

    Orchestrator --> Exploit["ExploitAgent<br/>security vulns"]
    Orchestrator --> Break["BreakAgent<br/>logic & edge cases"]
    Orchestrator --> Chaos["ChaosAgent<br/>resilience"]
    Orchestrator --> Crypto["CryptoAgent<br/>crypto & auth"]

    Exploit --> Debate["CrossExaminationAgent<br/>debates findings"]
    Break --> Debate
    Chaos --> Debate
    Crypto --> Debate

    Debate --> Arbiter["Arbiter<br/>dedupe + prioritise + verdict"]
    Arbiter --> Formatters["Formatters<br/>JSON · Markdown · HTML · SARIF"]

    Provider["LLM Provider<br/>Anthropic · OpenAI · Azure · Ollama · Mock"] -.-> Exploit
    Provider -.-> Break
    Provider -.-> Chaos
    Provider -.-> Crypto
    Provider -.-> Debate
    Provider -.-> Arbiter

    Ledger[("BeadStore<br/>append-only audit ledger")]
    Orchestrator -.records.-> Ledger
    Arbiter -.records.-> Ledger
    Sandbox["SandboxExecutor<br/>hardened Docker isolation"] -.optional.-> Exploit
```

The four analysis agents run in parallel; cross-examination and the verdict step are optional and can be skipped via CLI flags.

## Quickstart

### Requirements

- Python 3.11+
- Docker (only required for the hardened code-execution sandbox)
- An LLM provider API key (**not required** for the `mock` provider)

### Install

```bash
git clone https://github.com/dr-gareth-roberts/adversarial-debate.git
cd adversarial-debate
uv sync --extra dev          # or: pip install -e ".[dev]"
```

The package is also published for direct install:

```bash
uv add adversarial-debate    # or: pip install adversarial-debate
```

### Deterministic demo (no API key)

Run the whole pipeline against a bundled intentionally-vulnerable app using the mock provider. This is the fastest way to see the tool end-to-end:

```bash
make demo
```

Or run the individual commands directly:

```bash
# Single agent on one file
LLM_PROVIDER=mock adversarial-debate analyze exploit examples/mini-app/app.py
```

Expected output:

```text
============================================================
ExploitAgent Analysis Results
============================================================
Confidence: 82%

Findings: 2
  [HIGH] SQL injection in user lookup
  [HIGH] Command injection via report runner
```

```bash
# Full pipeline (orchestrate → analyze → debate → verdict)
LLM_PROVIDER=mock adversarial-debate run examples/mini-app/ --output output
```

Expected output:

```text
============================================================
Run Complete
============================================================
Output Dir: output/run-<timestamp>
Bundle: output/run-<timestamp>/bundle.json
Attack Plan: output/run-<timestamp>/attack_plan.json
Exploit Findings: output/run-<timestamp>/exploit_findings.json
Break Findings: output/run-<timestamp>/break_findings.json
Chaos Findings: output/run-<timestamp>/chaos_findings.json
Combined Findings: output/run-<timestamp>/findings.json

VERDICT: WARN
Blocking Issues: 0
Warnings: 1
Passed: 0
False Positives: 0
```

### Run against your own code

```bash
# Analyse a single file for exploits (uses your configured provider)
adversarial-debate analyze exploit src/api/users.py

# Create a coordinated attack plan for a directory
adversarial-debate orchestrate src/

# Run the full pipeline
adversarial-debate run src/api/ --output results/
```

Set the provider and credentials via environment variables (see [`.env.example`](.env.example)):

```bash
export LLM_PROVIDER=anthropic
export ANTHROPIC_API_KEY=sk-...
```

## Outputs

A pipeline run writes artefacts to a timestamped `run-<timestamp>/` directory under the output path:

- `attack_plan.json`
- `exploit_findings.json`, `break_findings.json`, `chaos_findings.json`, `crypto_findings.json`
- `findings.json` (combined) and `findings.debated.json` (if cross-examination ran)
- `verdict.json` (unless `--skip-verdict`)
- `bundle.json` (canonical bundle; override with `--bundle-file`)

## Python API

```python
import asyncio
from datetime import UTC, datetime

from adversarial_debate import (
    AgentContext,
    BeadStore,
    ExploitAgent,
    get_provider,
)

async def analyse_code(code: str, file_path: str):
    provider = get_provider("mock")  # deterministic; use "anthropic" for real analysis
    store = BeadStore()
    exploit = ExploitAgent(provider, store)

    context = AgentContext(
        run_id="analysis-001",
        timestamp_iso=datetime.now(UTC).isoformat(),
        policy={},
        thread_id="analysis-001",
        task_id="security-review",
        inputs={
            "code": code,
            "file_path": file_path,
            "language": "python",
        },
    )

    return await exploit.run(context)

result = asyncio.run(
    analyse_code(
        "def get_user(id): return db.execute(f'SELECT * FROM users WHERE id={id}')",
        "app.py",
    )
)
```

## Hardened sandbox

`SandboxExecutor` runs untrusted code in an isolated Docker container with strict resource limits and no network access by default.

```python
import asyncio
from adversarial_debate import SandboxConfig, SandboxExecutor

config = SandboxConfig(
    timeout_seconds=30,
    memory_limit="512m",
    cpu_limit=0.5,
    network_enabled=False,
    docker_image="python:3.11-slim",
)

executor = SandboxExecutor(config)

async def run_in_sandbox() -> None:
    result = await executor.execute_python("print('Hello from the sandbox')")
    print(result.output)

asyncio.run(run_in_sandbox())
```

## Project layout

```
src/adversarial_debate/
├── agents/        # Orchestrator, analysis agents, cross-examiner, arbiter
├── providers/     # Anthropic, OpenAI, Azure, Ollama, mock
├── services/      # Pipeline orchestration
├── store/         # Append-only bead audit ledger
├── sandbox/       # Hardened Docker execution
├── formatters/    # JSON, Markdown, HTML, SARIF output
├── knowledge/     # CWE patterns, dangerous-sink catalogue
├── cache/         # Content-addressed result caching
└── cli*.py        # Command-line interface
docs/              # Full documentation set
examples/          # Runnable examples + intentionally-vulnerable demo app
tests/             # Unit, integration, property, and benchmark suites
```

## Testing & CI

CI runs on Python 3.11 and 3.12 and gates every pull request on: `ruff` lint + format, `mypy --strict`, an import-cycle check, the full test suite, ≥80% coverage, and `bandit` + `pip-audit` security scans.

```bash
make test        # run the test suite
make lint        # ruff lint
make format      # ruff format
make typecheck   # mypy --strict
make demo        # deterministic end-to-end demo (no API key)
```

## Documentation

Start here: [`docs/index.md`](docs/index.md).

- Getting started: [`docs/getting-started/quickstart.md`](docs/getting-started/quickstart.md)
- CLI reference: [`docs/guides/cli-reference.md`](docs/guides/cli-reference.md)
- Configuration: [`docs/guides/configuration.md`](docs/guides/configuration.md)
- Output formats: [`docs/guides/output-formats.md`](docs/guides/output-formats.md)
- CI/CD integration: [`docs/integration/ci-cd.md`](docs/integration/ci-cd.md)
- Developer guides: [`docs/developers/`](docs/developers/)

## Safety & authorised use

> [!CAUTION]
> **This framework is for authorised security testing only.** It simulates real attacks and its sandbox can execute untrusted code. Obtain explicit, written permission from the system owner before testing any code you do not own, run untrusted code only inside the hardened sandbox, and comply with the laws of your jurisdiction. See [`SECURITY.md`](SECURITY.md) for the full policy and vulnerability reporting process.

## Licence

Licensed under the MIT Licence. See [`LICENSE`](LICENSE) for details.

## Links

- Repository: https://github.com/dr-gareth-roberts/adversarial-debate
- Issues: https://github.com/dr-gareth-roberts/adversarial-debate/issues
- Discussions: https://github.com/dr-gareth-roberts/adversarial-debate/discussions
