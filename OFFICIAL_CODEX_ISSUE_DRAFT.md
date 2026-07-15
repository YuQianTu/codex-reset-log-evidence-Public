# Codex desktop usage/referral state fetch failures obscure banked reset balance after grant windows

## Description

I am seeing repeated local failures when the Codex/ChatGPT desktop app fetches usage, referral eligibility, and rate-limit state around Codex banked reset grant windows.

This issue is **not** a confirmed server-side reset ledger bug. The local logs do not expose the server-side grant ledger. However, they do show repeated client-side fetch/sync failures for endpoints that appear related to displaying or reconciling Codex usage and referral state.

The practical result is that a Plus user may be unable to tell whether missing banked resets are:

1. Actually absent from the server-side reset ledger.
2. Present on the server but not displayed due to client fetch/sync failure.
3. A mix of both.

## Component and version

- Component: Codex desktop / ChatGPT desktop Codex surface
- Relevant logged release: `codex@26.707.72221`
- Relevant logged app version: `26.707.72221`
- Current installed Windows package observed locally: `OpenAI.Codex 26.707.9981.0`
- Platform: Windows 10 Home China, 10.0.22000.1696, x64
- Evidence source: local Codex/ChatGPT desktop logs

This evidence is **not** from Codex CLI or an IDE extension.

## What happened

The account clearly received one invite reward on **June 23, 2026**, expiring on **July 23, 2026**. Several reported system-wide banked reset grant windows did not appear in the account balance.

Relevant expected grant windows:

- June 17, 2026
- June 26-27, 2026
- July 1-2, 2026
- July 13, 2026

## Local log findings

Around **July 1-2**, local logs show repeated failures for:

```text
/wham/usage
/referrals/invite/eligibility
```

Examples:

```text
2026-07-01T11:45:06.511+08:00 | /wham/usage | status=500
2026-07-01T11:45:06.518+08:00 | /referrals/invite/eligibility | status=500
2026-07-01T21:24:48.099+08:00 | /wham/usage | status=500
2026-07-01T21:24:48.105+08:00 | /referrals/invite/eligibility | status=500
2026-07-02T10:48:01.223+08:00 | /wham/usage | status=500
```

In the scanned local records for that window, I did not find a clear successful retry for those same state-fetch operations.

Around **July 13**, there were fewer failures:

```text
2026-07-12T13:09:06.914+08:00 | /wham/usage | status=500
2026-07-14T17:54:30.454+08:00 | /wham/usage | status=401
```

There were also later state-update events:

```text
2026-07-12T19:59:50+08:00 | account/rateLimits/updated
2026-07-13T13:38:57+08:00 | account/rateLimits/updated
2026-07-13T21:49:58+08:00 | account/rateLimits/updated
```

## Expected behavior

When usage/referral/rate-limit state fetches fail around grant windows, the client should:

- retry or reconcile successfully,
- surface a clear client-side sync error if balance cannot be refreshed,
- avoid making the user infer whether the issue is local display/sync vs. server-side grant ledger state.

## Actual behavior

The desktop client logs show repeated state-fetch failures around the grant windows. The UI did not make it clear whether the missing banked reset balance was caused by:

- a local usage/referral fetch failure,
- a stale cached state,
- an authentication/session issue,
- or a missing server-side grant.

## Public evidence

Public sanitized summary:

https://github.com/YuQianTu/codex-reset-log-evidence-Public

## Additional notes

The full support evidence package is not public by default because even sanitized logs can expose client behavior timing and local sync state. The public repository contains a redacted summary only.

OpenAI Support likely still needs to check the account's server-side reset ledger to determine whether the missing banked resets were actually credited.

