# Missing Codex banked rate-limit reset grants

Hi OpenAI Support,

I am a ChatGPT Plus user and I believe several Codex banked rate-limit reset grants were not credited to my account.

I successfully received one invite reward on **June 23, 2026**, expiring on **July 23, 2026**. However, I do not appear to have received multiple system-wide Codex reset grants that should still have been valid as of **July 14, 2026**, if credited and unused.

## Expected timeline

| Expected expiration | Source |
|---|---|
| July 11, 2026 | System grant from June 11-12 |
| July 17, 2026 | System grant from June 17 |
| July 23, 2026 | Invite reward from June 23 |
| July 26, 2026 | System grant from June 26-27 |
| July 31, 2026 | System grant from July 1-2 |
| Around August 12, 2026 | System grant from July 13 |

As of **July 14, 2026**, only the July 11 reset should have expired. The resets expiring on July 17, July 23, July 26, July 31, and around August 12 should theoretically still be available if they were credited and unused.

## Issue

I only clearly received the **June 23 invite reward**. The system grants from **June 17**, **June 26-27**, **July 1-2**, and **July 13** do not appear to have been credited to my account.

## Local log evidence

The public summary is in `PUBLIC_EVIDENCE_SUMMARY.md`.

Key local observations:

- Around **July 1-2**, the logs show repeated `/wham/usage` and `/referrals/invite/eligibility` failures, mainly HTTP 500, with no clear successful retry in the scanned local records.
- Around **July 13**, the logs show a small number of usage-fetch failures, but later `account/rateLimits/updated` state-update events are present.
- The local logs do not expose the server-side reset ledger and do not clearly prove whether the grant write itself failed.

## Request

Could you please check my account's Codex banked reset ledger and confirm whether:

1. My Plus account was excluded from system grant eligibility for the disputed windows.
2. The system grants were generated but failed to be delivered/credited.
3. The client only failed to fetch/display the balance while the server-side ledger is correct.

Thank you.

