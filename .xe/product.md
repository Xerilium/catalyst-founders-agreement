# Product Vision

## Purpose

Catalyst Founders Agreement is a GitHub template that guides early-stage founders through writing, negotiating, and finalizing a founders agreement entirely in GitHub. Founders work section by section in issues and pull requests, then export a legal-ready document. It is not a legal service or a replacement for legal counsel; it gives lawyers a structured starting point.

## Product Strategy

1. Prove one founder team can finish an agreement end to end (POC)
2. Make each section easy for non-technical founders (Mainstream)
3. Add AI guidance for options, trade-offs, and validation (Innovation)
4. Support startup types and industries by configuration (Platform)
5. Export to standard legal document formats (Enterprise)
6. Reach more founders and markets (Scale)

## Design Principles

- **Founders decide: AI suggests, humans agree**
  Rationale: Every clause needs consensus from all founders. AI never decides content.
- **GitHub native: Collaborate where the work is**
  Rationale: Issues, PRs, and reviews give a clear audit trail. No extra tools for founders to learn.
- **Plain for non-technical users: Hide the tooling**
  Rationale: Founders are not engineers. Guide them step by step.
- **Configuration over code: One template, many startups**
  Rationale: Startup type and preferences drive content. Do not fork the template.

## Personas

**Founder**: Co-owns the startup and needs to agree on terms with co-founders.

**Founder Lead**: Founder who instantiates the template and drives the process.

**Legal Reviewer**: Lawyer who reviews the exported agreement before signing.

## Scenarios

### FR:setup: Set up the agreement

Founder Lead needs to create a repository from the template and invite co-founders so that everyone can collaborate.

### FR:configure: Configure for the startup

Founder Lead needs to choose startup type, industry, and preferences so that the agreement fits the startup.

### FR:draft: Draft each section

Founder needs to complete agreement sections with guided options so that every founder understands and agrees on each term.

### FR:review: Review and approve

Founder needs to review and approve each section so that the agreement reflects consensus.

### FR:export: Export for legal review

Legal Reviewer needs the finished agreement in a standard document format so that they can review and finalize it.

## Team

**Roles:**

- **Product Manager**: Michael Flanakin (@flanakin)
- **Architect**: Michael Flanakin (@flanakin)
- **Engineer**: Michael Flanakin (@flanakin)

**AI Reviewers:**

- Claude Code
- GitHub Copilot
