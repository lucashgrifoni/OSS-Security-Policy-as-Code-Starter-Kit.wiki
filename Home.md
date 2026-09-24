<div align="center">

# 🛡️ OSS Security Policy as Code Starter Kit

### Pass/fail security gates for OSS repositories — where every verdict says how much it can be trusted

[![PyPI](https://img.shields.io/pypi/v/oss-policy-kit?label=PyPI&color=3b82f6&style=for-the-badge&logo=pypi&logoColor=white)](https://pypi.org/project/oss-policy-kit/)
[![Python](https://img.shields.io/pypi/pyversions/oss-policy-kit?style=for-the-badge&logo=python&logoColor=white&color=306998)](https://pypi.org/project/oss-policy-kit/)
[![License](https://img.shields.io/badge/license-Apache--2.0-6b7280?style=for-the-badge)](https://github.com/lucashgrifoni/OSS-Security-Policy-as-Code-Starter-Kit/blob/master/LICENSE)
[![CI](https://img.shields.io/github/actions/workflow/status/lucashgrifoni/OSS-Security-Policy-as-Code-Starter-Kit/github-ci-cd.yml?branch=master&style=for-the-badge&label=CI&logo=githubactions&logoColor=white)](https://github.com/lucashgrifoni/OSS-Security-Policy-as-Code-Starter-Kit/actions/workflows/github-ci-cd.yml)

<br/>

| 📦 Release | 🎯 Profiles | 🔍 Controls | ⌨️ Commands | 🐍 Python |
|:---:|:---:|:---:|:---:|:---:|
| **v10.0.27** | **56** | **222** | **23** | **3.12+** |

[**Quickstart**](#-three-minutes-to-a-working-gate) · [**Limits**](#-what-it-will-not-do) · [**Profiles**](#-pick-a-starting-profile) · [**Contracts**](#-contracts-you-can-pin) · [**Repository**](https://github.com/lucashgrifoni/OSS-Security-Policy-as-Code-Starter-Kit)

</div>

---

## 🧭 How it works

```mermaid
flowchart LR
    subgraph IN ["what goes in"]
        A["Repository clone"]
        B["Evidence files<br/>optional, API-backed"]
        S["Scanner output<br/>SARIF or JSON"]
        W["Waivers<br/>owner, reason, expiry"]
    end

    C(["evaluate"])

    subgraph OUT ["what comes out"]
        D["evaluation-report.md"]
        E["evaluation-report.json"]
        F["results.sarif"]
    end

    G{"exit code"}
    H["CI gate"]

    A --> C
    B --> C
    S --> C
    W --> C
    C --> D
    C --> E
    C --> F
    C --> G
    G --> H
```

The kit reads what is **visible in a clone**. Anything it cannot see from there — branch protection, MFA, org settings — it will not claim, unless you hand it API-backed evidence.

---

## ⚖️ The part that makes it different

Most tools give you a verdict. This one also tells you **how that verdict was reached**, so a wrong result can be argued with evidence instead of taken on faith.

```mermaid
flowchart LR
    D["🟢 deterministic"] --> D1["Read straight from the clone.<br/>Highest confidence."]
    S["🟡 signal"] --> S1["Heuristic and corroborating.<br/>Never elevates a grade on its own."]
    E["🔵 evidence-backed"] --> E1["Rests on API-backed evidence you supply.<br/>As strong as that evidence is."]
```

> [!IMPORTANT]
> A control that fires wrongly is worse than one that does not exist. False-positive reports are genuinely welcome — the assurance label exists so you can make that argument precisely.

---

## 🚀 Three minutes to a working gate

```bash
pip install oss-policy-kit
python -m oss_policy_kit init --target . --with-evidence --with-workflow
python -m oss_policy_kit evaluate --target . --profile github-level-1 --fail-on fail
```

You get `evaluation-report.md` to read, `evaluation-report.json` to automate against, and a **non-zero exit when the threshold is crossed** — which is what makes it a gate rather than a report.

---

## 🚫 What it will not do

> [!WARNING]
> This section comes early on purpose. A security tool that oversells is worse than none.

| It does **not** | Because |
|---|---|
| Certify CRA, SLSA, OSPS, SSDF or AI Act compliance | It produces **readiness signals**, not conformity assessments |
| Replace SAST, SCA, secret scanning, pentesting or threat modeling | It **composes** their output as evidence; it is not a scanner |
| Prove branch protection, rulesets, MFA or cloud posture | Not visible in a clone — supply API-backed evidence and it will |
| Claim SLSA Build L3 | The real trust model is written down in [supply-chain-verification.md](https://github.com/lucashgrifoni/OSS-Security-Policy-as-Code-Starter-Kit/blob/master/docs/supply-chain-verification.md) |

---

## 🎯 Pick a starting profile

| Profile | Use when |
|---|---|
| 🟩 `github-level-1` | First gate on a public GitHub repository |
| 🟦 `github-level-2` | Stricter governance and CI/CD posture |
| 📦 `oss-publish-readiness-1` | About to publish or release an OSS package |
| 🔬 `appsec-sast-sca-1` | You already have scanner output to compose |
| 🏛️ `osps-baseline-2026-1` | Reviewing against the OpenSSF OSPS Baseline |
| 🇪🇺 `cra-eu-conformance-evidence-1` | EU CRA Article 13/14 evidence signals |
| 🤖 `ai-agent-baseline-1` | The repository ships an AI agent |
| 🔌 `appsec-mcp-server-1` | The repository ships an MCP server |

<details>
<summary><b>All 56 profiles, by lane</b></summary>

<br/>

| Lane | Covers |
|---|---|
| **Platform** | GitHub, Azure DevOps, AWS CodeBuild/CodePipeline, GitLab CI |
| **Release hardening** | OIDC publishing, provenance evidence, artifact verification, immutable releases |
| **Regulatory** | EU CRA Article 13/14, EU AI Act Annex IV |
| **Supply chain** | Dependency review, SBOM, pinning, signing |
| **AI and agents** | AI agent source-side checks, MCP server security, OWASP Agentic ASI |
| **IaC and container** | Terraform, Bicep, CloudFormation, Pulumi, Kubernetes, image hardening |
| **Baselines** | OpenSSF OSPS Baseline, NIST SSDF, S2C2F |

```bash
python -m oss_policy_kit profiles
```

</details>

---

## 📐 Contracts you can pin

`reports/2.0` is the **only** report contract. The pre-2.0 contracts were removed in v9.0.0 under ADR-043 — `--report-json-contract` accepts only `2.0`, and anything else is a clean exit-2 error rather than a silent fallback.

> [!TIP]
> Downstream parsers should pin the public schemas under [`reports/schema/`](https://github.com/lucashgrifoni/OSS-Security-Policy-as-Code-Starter-Kit/tree/master/reports/schema) — never the packaged copies inside the wheel.

<div align="center">

| Exit | Meaning | In CI |
|:---:|---|:---:|
| `0` | Threshold not crossed | ✅ pass |
| `1` | Threshold **was** crossed | ❌ fail |
| `2` | Usage, validation or load error | ⚠️ broken invocation |
| `3` | Unexpected internal error | 🐛 report it |

</div>

Exit codes are a supported contract covered by tests. Automate against them.

---

## 🧩 Beyond the basics

<details>
<summary><b>correlate-findings</b> — one ranked list instead of five tool-shaped ones</summary>

<br/>

Merges every composed scanner into a single deduplicated `findings/1.0` artifact, ranked by **CISA KEV** and **EPSS** rather than by raw CVSS. Stateless: one run, one artifact, no database.

</details>

<details>
<summary><b>Interop exports</b> — speak the ecosystem's formats</summary>

<br/>

CycloneDX VEX · OpenVEX · SPDX · OSCAL Assessment Results · Gemara Layer 5 · in-toto · CEL and Rego policy export.

</details>

<details>
<summary><b>Waivers</b> — exceptions that stay visible</summary>

<br/>

Every waiver carries an **owner**, a **reason**, a **scope** and an **expiry**. A silent suppression is a lie the next auditor inherits; an expiring waiver is a decision someone signed.

</details>

---

## 📊 Project status

> [!NOTE]
> **Maintenance.** v10.0.0 completed the planned end-state. Releases since have been hardening and correctness work, not new surface. Issues and questions still get answered — there is simply no large roadmap queued behind them.

---

<div align="center">

**Apache-2.0**

[Repository](https://github.com/lucashgrifoni/OSS-Security-Policy-as-Code-Starter-Kit) · [Documentation](https://github.com/lucashgrifoni/OSS-Security-Policy-as-Code-Starter-Kit/blob/master/docs/README.md) · [Changelog](https://github.com/lucashgrifoni/OSS-Security-Policy-as-Code-Starter-Kit/blob/master/CHANGELOG.md) · [Discussions](https://github.com/lucashgrifoni/OSS-Security-Policy-as-Code-Starter-Kit/discussions) · [Report a vulnerability](https://github.com/lucashgrifoni/OSS-Security-Policy-as-Code-Starter-Kit/blob/master/SECURITY.md)

</div>
