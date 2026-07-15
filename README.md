# Codex banked reset grant evidence

This public repository summarizes a suspected Codex banked rate-limit reset grant issue and the related local client logs.

## What this is

I am a ChatGPT Plus user. I clearly received one invite reward on **June 23, 2026**, expiring on **July 23, 2026**. However, several reported system-wide Codex banked reset grants did not appear in my account balance.

This repository is intended as a public, sanitized reference for discussion and support escalation.

## Privacy note

The full local evidence package is not published here by default. Local logs can reveal client behavior timing, endpoints, and sync state even after redaction.

This public version includes:

- A summary of the suspected missing grants.
- Sanitized local log findings.
- A draft issue for the official `openai/codex` repository, if maintainers want a client-side bug report.

## Timeline

| Expected expiration | Source |
|---|---|
| July 11, 2026 | System grant from June 11-12 |
| July 17, 2026 | System grant from June 17 |
| July 23, 2026 | Invite reward from June 23 |
| July 26, 2026 | System grant from June 26-27 |
| July 31, 2026 | System grant from July 1-2 |
| Around August 12, 2026 | System grant from July 13 |

As of **July 14, 2026**, only the July 11 reset should have expired. If the later grants had been credited and unused, they should still have been available.

## Local evidence summary

The local logs can distinguish client-side balance/referral fetch failures from server-side grant ledger issues only partially:

- Around **July 1-2**, logs show repeated `/wham/usage` and `/referrals/invite/eligibility` failures, mainly HTTP 500, with no clear successful retry in the scanned local records.
- Around **July 13**, logs show a smaller number of usage-fetch failures, but later `account/rateLimits/updated` state-update events are present.
- The logs do **not** expose the server-side reset ledger.
- The logs do **not** prove that an entitlement or grant write failed.

## Current interpretation

There are two separate questions:

1. **Client-side sync/fetch issue:** the desktop client sometimes failed to fetch usage/referral/rate-limit state.
2. **Server-side grant issue:** the missing banked resets may require OpenAI Support to inspect the account reset ledger.

The public logs support the first point. The second point cannot be proven from local logs alone.

## Component and version

The relevant local logs are from the Codex/ChatGPT desktop app:

- Component: Codex desktop / ChatGPT desktop Codex surface
- Relevant logged release: `codex@26.707.72221`
- Relevant logged app version: `26.707.72221`
- Current installed Windows package observed locally: `OpenAI.Codex 26.707.9981.0`
- Platform: Windows 10 Home China, 10.0.22000.1696, x64

This evidence is **not** from Codex CLI or an IDE extension.

## Files

- [`PUBLIC_EVIDENCE_SUMMARY.md`](PUBLIC_EVIDENCE_SUMMARY.md)
- [`OPENAI_SUPPORT_ISSUE.md`](OPENAI_SUPPORT_ISSUE.md)
- [`OFFICIAL_CODEX_ISSUE_DRAFT.md`](OFFICIAL_CODEX_ISSUE_DRAFT.md)

