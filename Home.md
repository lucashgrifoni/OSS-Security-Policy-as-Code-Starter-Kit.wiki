# OSS Security Policy as Code Starter Kit

[![PyPI](https://img.shields.io/pypi/v/oss-policy-kit?label=PyPI&color=success)](https://pypi.org/project/oss-policy-kit/)
[![Python](https://img.shields.io/pypi/pyversions/oss-policy-kit)](https://pypi.org/project/oss-policy-kit/)
[![License](https://img.shields.io/github/license/lucashgrifoni/OSS-Security-Policy-as-Code-Starter-Kit?color=informational)](https://github.com/lucashgrifoni/OSS-Security-Policy-as-Code-Starter-Kit/blob/master/LICENSE)
[![CI](https://github.com/lucashgrifoni/OSS-Security-Policy-as-Code-Starter-Kit/actions/workflows/github-ci-cd.yml/badge.svg)](https://github.com/lucashgrifoni/OSS-Security-Policy-as-Code-Starter-Kit/actions/workflows/github-ci-cd.yml)

Pass/fail security policy gates for OSS repositories — with **explicit assurance grading**, so every verdict says how much it can be trusted.

> **v10.0.5** · 56 profiles · 222 controls · 23 CLI commands · Python 3.12+

---

## The idea in one diagram

```mermaid
flowchart LR
    A[Repository clone] --> C{evaluate}
    B[Evidence files<br/>optional, API-backed] --> C
    S[Scanner output<br/>SARIF / JSON] --> C
    W[Waivers<br/>owner, reason, expiry] --> C
    C --> D[evaluation-report.md<br/>for humans]
    C --> E[evaluation-report.json<br/>reports/2.0]
    C --> F[results.sarif<br/>code scanning]
    C --> G{exit 0 or 1}
    G --> H[CI gate]
```

The kit reads what is **visible in a clone**. Anything it cannot see from there — branch protection, MFA, org settings — it will not claim, unless you hand it API-backed evidence.

## Three minutes to a working gate

```bash
pip install oss-policy-kit
python -m oss_policy_kit init --target . --with-evidence --with-workflow
python -m oss_policy_kit evaluate --target . --profile github-level-1 --fail-on fail
```

That writes `evaluation-report.md` to read, `evaluation-report.json` to automate against, and exits non-zero when the threshold is crossed — which is what makes it a gate rather than a report.

## What it will not do

This section comes early on purpose. A security tool that oversells is worse than none.

| It does not | Because |
|---|---|
| Certify CRA, SLSA, OSPS, SSDF or AI Act compliance | It produces **readiness signals**, not conformity assessments |
| Replace SAST, SCA, secret scanning, pentesting or threat modeling | It **composes** their output as evidence; it is not a scanner |
| Prove branch protection, rulesets, MFA or cloud posture | Not visible in a clone — supply API-backed evidence and it will |
| Claim SLSA Build L3 | The real trust model is written down in [supply-chain-verification.md](https://github.com/lucashgrifoni/OSS-Security-Policy-as-Code-Starter-Kit/blob/master/docs/supply-chain-verification.md) |

Every control carries an assurance label — **deterministic**, **signal**, or **evidence-backed** — so a false positive can be argued with evidence instead of taken on faith. False-positive reports are genuinely welcome.

## Pick a starting profile

| Profile | Use when |
|---|---|
| `github-level-1` | First gate on a public GitHub repository |
| `github-level-2` | Stricter governance and CI/CD posture |
| `oss-publish-readiness-1` | About to publish or release an OSS package |
| `appsec-sast-sca-1` | You already have scanner output to compose |
| `osps-baseline-2026-1` | Reviewing against the OpenSSF OSPS Baseline |
| `cra-eu-conformance-evidence-1` | EU CRA Article 13/14 evidence signals |
| `ai-agent-baseline-1` | The repository ships an AI agent |
| `appsec-mcp-server-1` | The repository ships an MCP server |

`python -m oss_policy_kit profiles` lists all 56.

## Contracts you can pin

`reports/2.0` is the **only** report contract. The pre-2.0 contracts were removed in v9.0.0 under ADR-043 — `--report-json-contract` accepts only `2.0`, and anything else is a clean exit-2 error rather than a silent fallback.

Downstream parsers should pin the public schemas under [`reports/schema/`](https://github.com/lucashgrifoni/OSS-Security-Policy-as-Code-Starter-Kit/tree/master/reports/schema), never the packaged copies inside the wheel.

| Exit code | Meaning |
|---:|---|
| `0` | Success — the configured fail threshold was not crossed |
| `1` | Evaluation completed and the threshold **was** crossed |
| `2` | Usage, validation, or load error |
| `3` | Unexpected internal error |

Exit codes are a supported contract and are covered by tests. Automate against them.

## Beyond the basics

- **`correlate-findings`** merges every composed scanner into one deduplicated, KEV/EPSS-ranked `findings/1.0` artifact — one ranked list instead of five tool-shaped ones.
- **Interop exports** — CycloneDX VEX, OpenVEX, SPDX, OSCAL, Gemara Layer 5, in-toto, and CEL/Rego policy export.
- **Waivers** with owner, reason, scope and expiry, so an exception is visible rather than silent.
- **Multi-platform** — GitHub, Azure DevOps, AWS CodeBuild/CodePipeline and GitLab CI.

## Project status

**Maintenance.** v10.0.0 completed the planned end-state; releases since have been hardening and correctness work, not new surface. Issues and questions still get answered — there is simply no large roadmap queued behind them.

---

Apache-2.0 · [Repository](https://github.com/lucashgrifoni/OSS-Security-Policy-as-Code-Starter-Kit) · [Documentation index](https://github.com/lucashgrifoni/OSS-Security-Policy-as-Code-Starter-Kit/blob/master/docs/README.md) · [Changelog](https://github.com/lucashgrifoni/OSS-Security-Policy-as-Code-Starter-Kit/blob/master/CHANGELOG.md)
