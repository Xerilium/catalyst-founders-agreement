# System Architecture for Catalyst Founders Agreement

## Overview

Defines the technical architecture for Catalyst Founders Agreement: technology choices, structure, and integration patterns. Feature-specific requirements are documented in individual feature specifications in the `.xe/features` folder.

For engineering principles and standards, see [`.xe/engineering.md`](engineering.md).

For the development process, see [`.xe/process/development.md`](process/development.md).

## Technology Stack

### Runtime Technologies

| Aspect                      | Details                                                                                  |
| --------------------------- | ---------------------------------------------------------------------------------------- |
| Runtime Env                 | GitHub Actions runners; no servers                                                       |
| App Platform                | GitHub repository, pull requests, releases                                               |
| Integration & Orchestration | Arc playbooks run the processes (pinned to an Arc commit SHA until Arc releases)         |
| Data & Analytics            | Agreement source as Markdown in git; release assets hold the rendered PDF                |
| Observability               | GitHub Actions run logs                                                                  |

Signing in v1 is GitHub-attested: signed commits plus a GitHub artifact attestation on each release PDF.

### Development Technologies

| Aspect            | Details                                                    |
| ----------------- | ---------------------------------------------------------- |
| Languages         | Markdown, YAML (Arc playbooks and workflows), TypeScript for any tooling |
| Dev Env           | Node.js >=22, pnpm                                         |
| AI Coding         | Claude Code with the Catalyst plugin                       |
| Test Framework    | Vitest, when code exists                                   |
| DevOps Automation | GitHub Actions, Dependabot                                 |
| Distribution      | GitHub template repository and GitHub releases             |

## Repository Structure

```text
# Agreement content in git; automation as Arc playbooks and workflows

{root}/
├── agreement/      # Agreement text, one Markdown file per section
├── playbooks/      # Arc playbooks (render, sign, release)
├── .github/        # Workflows that call Arc, issue and PR templates
├── docs/           # User guide and legal-review notes
└── .xe/            # Catalyst specs, features, and process
```

## Technical Architecture Patterns

### Dependency Abstraction Pattern

Applies to every external dependency (Arc, PDF renderer, attestation service): isolate it behind an abstraction layer for testability, swappability, and consistent error handling.
