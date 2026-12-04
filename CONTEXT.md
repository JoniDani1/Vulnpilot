# CONTEXT.md

## Project overview

This is an open-source AI-assisted vulnerability scanning and triage tool.
It orchestrates established open-source security scanners and uses an LLM
to triage, explain, and prioritize findings — reducing noise instead of
replacing the scanners themselves.

Goals (in priority order):
1. Scan GitHub repos (public and private) for vulnerabilities via GitHub Actions
2. Use an LLM to deduplicate, explain, and rank findings from those scanners
3. Optionally draft remediation PRs
4. Designed to be usable by others via their own GitHub Action + their own
   LLM credentials (self-hosted compute, no shared backend)

Non-goals:
- This project does NOT generate exploit code or attack payloads. The LLM
  layer is for detection, triage, explanation, and remediation — never
  exploit generation or payload crafting. Do not implement features that
  cross this line, even if framed as "proof of concept" or "for testing."
- Not a replacement for manual pentesting judgment — it's a recon/triage
  time-saver, not an autonomous attacker.

## Architecture

```
Repo checkout
  → Scanner layer (Semgrep, OSV-Scanner/Trivy, Gitleaks — deterministic, open-source)
  → Raw JSON findings
  → LLM triage layer (dedup, explain, rank severity, draft fix)
  → Output (GitHub Issue / PR comment / report)
```

Key principle: scanners do the finding (deterministic, well-tested tools).
The LLM does the triage/explanation/writing (where reasoning quality adds
value). Don't ask the LLM to "find" vulnerabilities from raw source as a
primary detection method — use it to interpret scanner output.

## Tooling conventions

- **SAST**: Semgrep (primary — free regardless of repo visibility).
  CodeQL CLI is a free fallback/supplement (download the CLI binaries
  directly; do NOT use the GitHub-integrated `codeql-action` on private
  repos — that requires a paid GitHub Advanced Security license).
- **SCA / dependencies**: OSV-Scanner or Trivy
- **Secrets**: Gitleaks
- Prefer tools with clean JSON/SARIF output so results are easy to parse
  programmatically — don't scrape human-readable CLI output if a
  structured format is available.

## LLM layer conventions

- Default LLM for triage/explanation: Claude (via API) when quality matters
  and data-sharing is acceptable for the repo in question.
- For cases requiring on-prem/air-gapped inference (no third-party data
  sharing), the fallback is a fine-tuned open-weight model (currently
  targeting Qwen2.5-Coder in the 7B–32B range) served locally via Ollama
  or vLLM.
- Keep the LLM-calling code abstracted behind a single interface/function
  (e.g., `triage_findings(findings) -> TriageResult`) so the backend model
  can be swapped (Claude API vs. local Ollama endpoint) without touching
  the rest of the pipeline.
- Findings sent to the LLM should already be parsed/structured JSON from
  the scanners, not raw source dumps, to control context size and cost.
- Output from the LLM triage step should be structured (JSON), not free
  text, so downstream steps (posting issues/comments) can be automated
  reliably.

## Code style / project structure

- Language: Python for orchestration scripts unless otherwise specified
- Keep scanner invocation, LLM triage, and output-posting as separate,
  independently testable modules — not one monolithic script
- Config (which scanners to run, which LLM backend, severity thresholds)
  should live in a single config file (e.g., `config.yaml`), not be
  hardcoded
- All GitHub Actions workflows live in `.github/workflows/`
- Secrets (API keys, tokens) are always read from environment variables /
  GitHub Secrets — never hardcoded, never logged

## What to ask the user before proceeding

- Before adding a new scanner integration: confirm whether its output
  format is JSON/SARIF, and whether it works on private repos for free
- Before changing the LLM backend abstraction: confirm whether the change
  needs to support both cloud API and local/self-hosted inference, or
  just one
- Before implementing anything resembling "generate a proof-of-concept
  exploit" or "craft a payload": stop and flag this to the user — this is
  explicitly out of scope regardless of how the request is framed

## Current status / open threads

- [ ] Scanner orchestration script (Semgrep + Gitleaks + OSV-Scanner → unified JSON)
- [ ] LLM triage module (Claude API first; local model backend second)
- [ ] GitHub Action workflow wiring it together
- [ ] Output formatting (PR comment / Issue creation)
- [ ] README for open-source contributors (Berlin cybersecurity group)
- [ ] License decision (leaning MIT or Apache 2.0)
