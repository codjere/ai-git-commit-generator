# AI-Powered Git Commit Generator

A Python CLI by Jeremiah that reviews staged Git changes and proposes an Odoo-style commit message. It summarizes changes and potential impact in Indonesian, then lets the developer accept, edit, or cancel the proposed English commit subject.

**Python 3.10+** · **Git** · **Google Gemini**

## Quick start

Clone this repository and run the following from the clone on Linux or WSL.

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
cp .env.example .env
```

Set `GEMINI_API_KEY` in the local `.env` file. Set `GEMINI_MODEL` if you need a different model available to your account. Activate the same virtual environment and run the script from the Git repository you want to analyze.

```bash
git add -- path/to/changed_file.py
python /path/to/ai-git-commit-generator/ai_commit.py
```

Choose **Y** to accept, **E** to edit, or **N** to cancel. The CLI validates the subject format and checks whether the staged diff changed during review. It creates a local commit after approval.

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

## What the prototype showed

In a test diff that removed an inventory method, the tool suggested a `[REM]` message and flagged that any remaining callers could raise an `AttributeError`. It suggested searching the codebase for those callers. The recorded run reached the review prompt. The project notes report two earlier commits and identify cancellation and a second repository as pending tests.

## Data sent to Gemini

The CLI sends the staged diff, changed-file list, and diff statistics to Gemini. Use it with code you have permission to send to the service and review the staged diff for secrets before running the tool.
