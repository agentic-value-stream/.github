# Contributing to Agentic Value Stream

Thank you for your interest in contributing to Agentic Value Stream. This document describes the governance workflow this organization uses, the templates you will need, and the standards we hold contributions to.

This organization develops one concept: the Agentic Value Stream. Every repository here exists to ensemble and grow that concept, and only that concept. The canonical structured record in `agentic-value-stream` is the single source of truth. Every other repository supports it.

## Governance workflow

Every change to a normative artifact flows through the same sequence:

```text
Finding   : candidate hypotheses from existing work
   |
   v
ADR       : governed architectural decision (in agentic-value-stream-governance)
   |
   v
CR        : change request against the implementation (in agentic-value-stream-governance)
   |
   v
PR        : pull request against the target repository
   |
   v
CI        : conformance + schema validation
   |
   v
Release   : semantic version tag on the authority repository
```

A **Finding** captures a hypothesis from existing work. An **ADR** (Architecture Decision Record) governs an architectural decision. A **CR** (Change Request) implements that decision. A **PR** delivers the change. **CI** verifies conformance. A **Release** tags the published semantic version.

Seed content is candidate until proven. Published content is normative only when its lifecycle state says so. Authority requires the appropriate semantic lifecycle state.

## Repository routing

| Change type | Where it lands |
|-------------|----------------|
| Concept definition, identifier, relationship assertion, provenance | `agentic-value-stream` (the authority repo) |
| Specification, conformance requirement, serialization format | `agentic-value-stream-spec` |
| ADR, CR, Finding, workflow template | `agentic-value-stream-governance` |
| Worked agentic value stream model, reference application | `agentic-value-stream-examples` |
| Mapping assertion (AVS to Enterprise-Semantics, AVS to WSF, AVS to OpenDEA) | `agentic-value-stream-mappings` |
| Diagram source (Mermaid, PlantUML, SVG) | `agentic-value-stream-visuals` |
| Conformance test, schema, validation harness | `agentic-value-stream-test-probe` |
| Organization profile and shared community files | `.github` |

Mappings are mappings, not copies. Reference upstream standards; never vendor their content.

If unsure, open a discussion on `agentic-value-stream-governance` and the maintainers will route.

## Templates

The `agentic-value-stream-governance` repository hosts the canonical templates:

- Finding template: `docs/finding/0000-template.md`
- ADR template: `docs/adr/0000-template.md`
- CR template: `docs/cr/0000-template.md`

All three templates are dash-normalized: en-dash and em-dash become colons or semicolons. Original sources that predate the rule stay verbatim in the local working workspace under `00_inbox/`.

## Pull request process

1. Fork the relevant repository.
2. Create a feature branch: `git checkout -b feature/<short-description>`.
3. Commit atomically: one logical change per commit. Use the commit message format `<type>: <imperative description>` (for example `feat: add Agentic Value Stream concept record`, `fix: correct inverse relationship on Value Stage`).
4. Run the local conformance check before pushing (see below).
5. Push and open a pull request. The PR description should reference the Finding / ADR / CR that authorizes the change.
6. A maintainer will review. Expect at least one round of revision for any non-trivial change.

## Local conformance

The conformance harness lives in `agentic-value-stream-test-probe`. Before opening a PR against the authority repository, run the harness against that repository as its source:

```bash
python3 agentic-value-stream-test-probe/tools/validate.py \
  --source agentic-value-stream
```

The harness verifies:

- Schema conformance of the canonical record
- Unique concept identifiers
- Broken-reference detection
- Mapping integrity
- Lifecycle validity

A failing harness is a blocker. Fix the source, not the harness.

## Style and language

- All normative documents use **spec tone**: no "We should..." and no first-person narration in body prose.
- En-dash and em-dash **do not appear** in newly authored content. Use colons and semicolons consistently.
- Every concept carries: `concept_id`, `canonical_name`, `definition`, `status`, `version`, `relationships`, `aliases`, `classifications`, `provenance`, and `mappings` where applicable.
- Every relationship carries: subject, predicate, object, status, provenance, and rationale, plus `inverse` where applicable.
- Every diagram source is reproducible and versioned in `agentic-value-stream-visuals`, beside the concept it describes.

## Authorship and approval

All commits are authored by [@emmanuel-a-otchere](https://github.com/emmanuel-a-otchere). Proposing agents may prepare changes; the human is the approver. An agent-prepared change is reviewed and merged by the human owner before it lands.

## Reporting issues

- Security issues: open a private security advisory on the affected repository, and notify [@emmanuel-a-otchere](https://github.com/emmanuel-a-otchere).
- Bugs and feature requests: open an issue in the relevant repository.
- General questions: open a discussion on `agentic-value-stream-governance`.

## License

By contributing, you agree that your contributions will be licensed under the Apache License 2.0. All repositories in this organization are licensed under the Apache License 2.0.
