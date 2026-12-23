# Engineering Principles

## Core Principles

- **Plain Language**: Write in Simplified Technical English (ASD-STE100): active voice, one idea per sentence, one word for one meaning. Cut filler, hedges, jargon, and ceremony. If a simpler sentence keeps the meaning, use it.
- **Boy Scout Rule**: Leave every artifact better than you found it — code, specs, docs, tests, issues, PRs
- **Convention over Configuration**: Standard patterns over options. Consistency reduces decisions, errors, and explanation.
- **KISS**: Simple, straightforward solutions over complex ones, avoid premature optimization
- **YAGNI**: Build only what is needed, avoid implementing features "just in case"
- **Separation of Concerns**: Logic organized by purpose, components have single responsibilities
- **Principle of Least Astonishment**: Behavior matches user expectations, consistent patterns
- **DRY**: Single source of truth, no duplication of logic or configuration
- **Fail Fast**: Detect and report errors immediately with clear, actionable messages
- **Design for Testability**: Easy to test and validate, comprehensive coverage
- **Deterministic Processing**: The same agreement text always renders the same PDF
- **Verifiable by Default**: Every release carries proof of its source commit and signers
- **Least Privilege**: Workflows get the minimum token permissions; pin actions and Arc to full SHAs

## Technical Standards

See `.xe/standards/` for language-specific coding standards and conventions.

- **Quality**
  - Priority classifications:
    - P1 (Critical): Security, signing and attestation integrity, data integrity
    - P2 (Important): Error handling, key features, integration points
    - P3 (Standard): Regular functionality, validation, formatting
    - P4 (Minor): Performance + optimizations, tooling, automation
    - P5 (Informational): Documentation, process
  - Priority threshold: P3
    - Requirements traceability: 100%
    - Code coverage: 90%

## Development Process

See `.xe/process/development.md` for the complete development workflow and implementation process.
