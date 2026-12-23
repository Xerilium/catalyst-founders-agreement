# Customer Journey

## Draft and sign

A Founder proposes a change to the agreement in a pull request. Other Founders and Reviewers comment. Founders sign by committing with signed commits, then merge. The Workflow renders and releases a signed PDF.

```mermaid
sequenceDiagram
    actor Founder
    actor Reviewer
    participant Workflow

    Founder->>Workflow: Open PR with agreement change
    Reviewer-->>Founder: Comment on terms
    Founder->>Workflow: Sign commits and merge
    Workflow-->>Founder: Release signed PDF with attestation
```

## Verify a release

A Reviewer or Founder checks that a released PDF is authentic before relying on it.

```mermaid
sequenceDiagram
    actor Reviewer
    participant Workflow

    Reviewer->>Workflow: Download PDF and attestation from release
    Reviewer->>Workflow: Verify attestation against signed commits
    Workflow-->>Reviewer: Valid or invalid result
```
