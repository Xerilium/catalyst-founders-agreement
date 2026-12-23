# Product Vision

## Purpose

Catalyst Founders Agreement automates the creation of a startup Founders' Agreement. Founders work in a GitHub repository, change the agreement through pull requests, and get a digitally signed PDF as a GitHub release on every change.

It is a structured starting point for legal review. It is not legal advice and not a replacement for a lawyer.

## Product Strategy

1. Prove the concept works (POC)
2. Perfect the user experience (Mainstream)
3. Build extensible foundation (Platform)
4. Deliver breakthrough capability (Innovation)
5. Enterprise readiness (Enterprise)
6. Scale to broader markets (Scale)

## Design Principles

- **Git is the source of truth**
  Rationale: The agreement, every change, and every approval live in the repository. If it is not in a commit, it did not happen.
- **Every release is verifiable**
  Rationale: Each PDF ships with proof of who signed it and from which commit. Anyone can check it without trusting us.
- **Human consent, never silent**
  Rationale: Only a founder's own signed commit or approval counts as agreement. Automation drafts and renders; it never signs for anyone.
- **Plain language first**
  Rationale: Founders are not lawyers. Say each term simply, and flag where a lawyer must decide.
- **Legal review before real use**
  Rationale: Output is a draft foundation. Make the review step obvious and never imply legal sufficiency.

## Personas

- **Founder**: A co-founder who drafts, discusses, and signs the agreement.
- **Reviewer**: A lawyer, advisor, or investor who reads the agreement and comments without signing.
- **Maintainer**: The person who sets up and updates the agreement repository and its workflows.
- **Workflow**: The Arc-run automation that renders, attests, and releases the PDF.

## Scenarios

### FR:agreement-authoring: Agreement authoring

Founder needs to draft and change agreement terms in the repository so that every edit is reviewed and tracked.

### FR:pdf-release: Signed PDF release

Workflow needs to render a digitally signed PDF as a GitHub release on every agreement change so that founders always have a current, verifiable document.

### FR:founder-signing: Founder signing

Founder needs to sign with a signed commit so that the repository proves who agreed to which version.

### FR:release-verification: Release verification

Reviewer needs to verify a release's attestation so that they can trust the PDF matches the signed commits.

### FR:legal-review: Legal review

Reviewer needs to comment on proposed changes so that a lawyer can review before the founders rely on the agreement.

### FR:repo-setup: Repository setup

Maintainer needs to start a new agreement from this product so that a founding team is productive in minutes.

## Customer Journey

See [customer-journey.md](customer-journey.md) for the product-level workflows showing actor interactions and checkpoints.

## Team

**Team leads:**

- **Product Manager**: @flanakin
- **Architect**: @flanakin
- **Engineer**: @flanakin

**AI agents:**

- **Architect** (`catalyst:architect`): Owns system structure, technology choices, quality attributes, and technical design decisions.
- **Content Strategist** (`catalyst:content-strategist`): Owns product copy, content standards, voice and tone, and glossary.
- **Creative Director** (`catalyst:creative-director`): Owns brand, visual design, UX, and creative direction.
- **Engineer** (`catalyst:engineer`): Builds, tests, and fixes code to the feature spec and architecture.
- **Product Manager** (`catalyst:product-manager`): Owns vision, scope, priority, and feature specs. Accepts results.

**AI platforms:**

- Claude Code
