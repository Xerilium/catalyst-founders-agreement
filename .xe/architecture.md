# System Architecture for Catalyst Founders Agreement

## Overview

Defines the technical architecture for Catalyst Founders Agreement: technology choices, structure, and integration patterns. Feature-specific requirements are documented in individual feature specifications in the `.xe/features` folder.

For engineering principles and standards, see [`.xe/engineering.md`](engineering.md).

For the development process, see [`.xe/process/development.md`](process/development.md).

## Technology Stack

### Runtime Technologies

| Aspect                      | Details                                             |
| --------------------------- | --------------------------------------------------- |
| Runtime Env                 | Node.js 18+, Git, Markdown                          |
| App Platform                | GitHub template repository                          |
| Integration & Orchestration | GitHub Actions workflows, issues, and pull requests |
| Data & Analytics            | Git repository as the store and audit trail         |

### Development Technologies

| Aspect            | Details                              |
| ----------------- | ------------------------------------ |
| Languages         | TypeScript                           |
| AI Coding         | Claude Code with Catalyst            |
| Test Framework    | Jest                                 |
| DevOps Automation | GitHub Actions                       |
| Distribution      | GitHub template repository           |
| Package Manager   | pnpm                                 |

## Repository Structure

```text
# Template config and generation logic, plus GitHub automation

.xe/            # Catalyst specs, process, config
.github/        # Workflows and issue templates
docs/           # Founder guidance
```

## Technical Architecture Patterns

### Dependency Abstraction Pattern

Applies to every external dependency (APIs, CLIs, databases): isolate it behind an abstraction layer for testability, swappability, and consistent error handling.
