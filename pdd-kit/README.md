# PDD Kit

PDD Kit is a proof-driven development skill and tooling suite from Microsoft Research and GitHub Next. It guides coding agents through clarifying behavior, writing and checking formal specifications, generating proofs, testing assumptions, and wiring verification into builds and CI.

## Why it qualifies

- Officially maintained by Microsoft Research and GitHub Next, with a clearly documented research-prototype status and limitations.
- Provides reusable `pdd-plan` and `pdd-prove` agent skills, verifier integrations, adversarial review, structured plans/research reports, and CI wiring.
- Supports formal verification workflows for Lean, Rust/Verus, TypeScript/LemmaScript, C, and C#, plus TLA+ model checking for protocols and state machines.
- Includes integrations for Claude Code, Codex, Copilot CLI, Gemini CLI, OpenCode, Amp, Pi, Atomic, Droid, and Kiro CLI.
- Released under the MIT License with installation, troubleshooting, contribution, security, and third-party-notice documentation.

## Source

- Original repository: [githubnext/pdd-kit](https://github.com/githubnext/pdd-kit)
- Project documentation: [PDD Kit README](https://github.com/githubnext/pdd-kit#readme)

## Install

Use the repository's cross-platform installer and select the coding agents to integrate. Review the generated plans, specifications, assumptions, and proof reports before relying on a result; the project explicitly warns that proofs cover only the rules captured by the specification.
