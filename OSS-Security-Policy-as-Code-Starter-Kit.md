# OSS Security Policy as Code Starter Kit

Pass/fail security policy gates for OSS repositories, with explicit assurance grading and framework mappings.

**Current release: v10.0.5** — 56 bundled profiles, 222 controls, 23 CLI commands, Python 3.12+.

---

## What this is

`oss-policy-kit` evaluates a **local repository clone**, plus optional evidence files you supply, and emits Markdown, JSON, and optional SARIF reports for humans and CI gates.

It answers one question honestly: *given what is visible in this clone and the evidence provided, which controls pass, which fail, and how much can each verdict be trusted?*

## What it is not

This matters more than the feature list, so it comes second rather than last:

- It **does not certify** CRA, SLSA, OSPS, SSDF, or AI Act compliance. It produces readiness signals.
- It **does not replace** SAST, SCA, secret scanning, threat modeling, secure code review, pentesting, or live platform review.
- It **does not prove** branch protection, rulesets, MFA, cloud posture, or registry settings unless you provide API-backed evidence.
- It **does not claim** SLSA Build L3.

A control that fires wrongly is worse than one that does not exist. Every control is labeled by assurance type — deterministic, signal, or evidence-backed — so a verdict can be argued with evidence rather than taken on faith.

## Start here

| You want to | Read |
|---|---|
| Run the first gate on a repository | [Tutorial: first PR gate](https://github.com/lucashgrifoni/OSS-Security-Policy-as-Code-Starter-Kit/blob/master/docs/tutorial-first-pr-gate.md) |
| A compact command reference | [15-minute quickstart](https://github.com/lucashgrifoni/OSS-Security-Policy-as-Code-Starter-Kit/blob/master/docs/quickstart-15-min.md) |
| Understand a report | [Results guide](https://github.com/lucashgrifoni/OSS-Security-Policy-as-Code-Starter-Kit/blob/master/docs/results-guide.md) |
| Choose a profile | [Profile overview](https://github.com/lucashgrifoni/OSS-Security-Policy-as-Code-Starter-Kit/blob/master/docs/profiles/overview.md) |
| Wire it into GitHub Actions | [Action reference](https://github.com/lucashgrifoni/OSS-Security-Policy-as-Code-Starter-Kit/blob/master/docs/github-action.md) |
| Know exactly what is claimed | [Positioning and limits](https://github.com/lucashgrifoni/OSS-Security-Policy-as-Code-Starter-Kit/blob/master/docs/positioning.md) |

```bash
pip install oss-policy-kit
python -m oss_policy_kit init --target . --with-evidence --with-workflow
python -m oss_policy_kit evaluate --target . --profile github-level-1 --fail-on fail
```

## What it covers

- **Platform posture** — GitHub, Azure DevOps, AWS CodeBuild/CodePipeline, and GitLab CI signals.
- **Regulatory readiness** — EU CRA Article 13/14 conformance-evidence and EU AI Act Annex IV signals.
- **AI and agent security** — source-side checks for AI agent repositories, MCP server security, and the OWASP Agentic ASI mapping.
- **Scanner composition** — ingests SARIF/JSON from zizmor, OSV-Scanner, Gitleaks, Scorecard, Semgrep and others as evidence.
- **Finding correlation** — `correlate-findings` merges every composed scanner into one deduplicated, KEV/EPSS-ranked `findings/1.0` artifact.
- **Interop exports** — CycloneDX VEX, OpenVEX, SPDX, OSCAL, Gemara Layer 5, in-toto, and CEL/Rego policy export.
- **Exceptions** — a waiver registry with owner, reason, scope, and expiry.

## Contracts you can pin

`reports/2.0` is the **only** report contract. The pre-2.0 contracts were removed in v9.0.0 under ADR-043 — `--report-json-contract` accepts only `2.0`, and any other value is a clean exit-2 error rather than a silent fallback.

External parsers should pin the public schemas under [`reports/schema/`](https://github.com/lucashgrifoni/OSS-Security-Policy-as-Code-Starter-Kit/tree/master/reports/schema), not the packaged copies inside the wheel.

| Exit code | Meaning |
|---:|---|
| 0 | Success; the configured fail threshold was not violated |
| 1 | Evaluation completed and the fail threshold was violated |
| 2 | Usage, validation, or load error |
| 3 | Unexpected internal error |

## Project status

**Maintenance.** v10.0.0 completed the planned end-state; releases since have been hardening and correctness fixes, not new surface. Issues and questions are still answered — there is simply no large roadmap queued behind them.

## Where to ask

- [Discussions](https://github.com/lucashgrifoni/OSS-Security-Policy-as-Code-Starter-Kit/discussions) — adoption questions, ideas, show and tell
- [Issues](https://github.com/lucashgrifoni/OSS-Security-Policy-as-Code-Starter-Kit/issues) — bugs and concrete tasks
- [SECURITY.md](https://github.com/lucashgrifoni/OSS-Security-Policy-as-Code-Starter-Kit/blob/master/SECURITY.md) — vulnerability reporting

False-positive reports are especially welcome.

---

Apache-2.0 · [Full documentation index](https://github.com/lucashgrifoni/OSS-Security-Policy-as-Code-Starter-Kit/blob/master/docs/README.md)
