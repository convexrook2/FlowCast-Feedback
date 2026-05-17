# FlowCast Feedback

Public feedback and bug reports for FlowCast.

This repository is used by the FlowCast in-app feedback system.

## What Gets Submitted

FlowCast may submit:

- feedback type
- user-written comments
- app version
- launch mode
- current screen/context
- optional sanitized diagnostics

## Privacy

FlowCast is designed as a local-first financial workspace.

The feedback system is intentionally designed to avoid sending sensitive financial data.

The app does NOT intentionally submit:

- account numbers
- balances
- transaction amounts
- transaction memos
- imported file contents
- passwords
- recovery keys
- OAuth tokens
- cookies
- raw local storage
- raw logs

If diagnostics are included, they are sanitized before submission.

## Feedback Types

Examples:

- Bug reports
- UI/UX issues
- Import issues
- Reconciliation issues
- Suggestions
- Workflow confusion
- Performance concerns

## Important

This repository is for FlowCast feedback only.

Do not post:
- sensitive financial information
- passwords
- recovery keys
- account details
- private personal information

## Architecture

FlowCast feedback flow:

```text
FlowCast App
→ Cloudflare Worker
→ GitHub Issues
