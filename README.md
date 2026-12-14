# AI-Powered Git Commit Generator

A Python CLI proof of concept by Jeremiah that reviews staged Git changes and proposes an Odoo-style commit message. It gives developers a structured summary of the diff and a chance to review the suggestion before creating a local commit.

## How it works

```mermaid
flowchart LR
    A[Staged Git changes] --> B[Python CLI]
    B --> C[Gemini analysis]
    C --> D[Review suggestion]
    D -->|Accept or edit| E[Local Git commit]
    D -->|Cancel| F[Keep changes staged]
```

The CLI collects the staged diff, file list, and change statistics from the active repository. Gemini returns a change summary, potential functional impact, testing suggestions, and a message in the form `[TAG] module: description`. The review prompt supports accepting, editing, or cancelling the suggested message.

**Stack** · Python, Git, Bash, Gemini API, WSL Ubuntu

## What the prototype showed

In a test diff that removed an inventory method, the tool suggested a `[REM]` message and flagged that any remaining callers could raise an `AttributeError`. It suggested searching the codebase for those callers. The recorded run reached the review prompt. The project notes report two earlier commits and identify cancellation and a second repository as pending tests.

Gemini receives the staged diff, so the proof of concept was intended for sample code and other content approved for external processing. A proposed production version would add secret scanning, size limits, and error handling.
