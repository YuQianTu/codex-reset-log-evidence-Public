# Public evidence summary

Timezone: Asia/Shanghai, UTC+08:00.

Personal identifiers, local username, user IDs, account IDs, client keys, request IDs, and UUIDs were redacted before preparing this public summary.

## User timeline

The account is a ChatGPT Plus account.

Known received reward:

- Invite reward received on **2026-06-23**, expiring on **2026-07-23**.

Disputed missing system grant windows:

- **2026-06-17**
- **2026-06-26/27**
- **2026-07-01/02**
- **2026-07-13**

## Key judgment standard

The local logs can show whether the client failed to fetch balance/referral/rate-limit state. They cannot show the server-side reset grant ledger.

Therefore:

- A local fetch failure usually supports a client sync/display problem.
- A missing grant still requires OpenAI Support to inspect the account reset ledger.

## Findings by grant window

### system_grant_2026-06-11_12

- Relevant local events: 0
- Failures/errors: 0
- Successful retry/state-update records: 0
- Interpretation: no useful local evidence found for this window.

### system_grant_2026-06-17

- Relevant local events: 0
- Failures/errors: 0
- Successful retry/state-update records: 0
- Interpretation: no useful local evidence found for this window.

### invite_reward_2026-06-23

- Relevant local events: 0
- Failures/errors: 0
- Successful retry/state-update records: 0
- Interpretation: no useful local evidence found for this window.

### system_grant_2026-06-26_27

- Relevant local events: 0
- Failures/errors: 0
- Successful retry/state-update records: 0
- Interpretation: no useful local evidence found for this window.

### system_grant_2026-07-01_02

- Relevant local events: 65
- Failures/errors: 65
- Successful retry/state-update records: 0
- HTTP status codes observed: `403`, `500`

Notable examples:

```text
2026-07-01T11:45:06.511+08:00 | /wham/usage | status=500
2026-07-01T11:45:06.518+08:00 | /referrals/invite/eligibility | status=500
2026-07-01T21:24:48.099+08:00 | /wham/usage | status=500
2026-07-01T21:24:48.105+08:00 | /referrals/invite/eligibility | status=500
2026-07-02T10:48:01.223+08:00 | /wham/usage | status=500
```

Interpretation:

Local fetch or UI-sync failures occurred, with no clear successful retry in the scanned local records for this window. OpenAI Support should check the server-side reset ledger.

### system_grant_2026-07-13

- Relevant local events: 28
- Failures/errors: 3
- Successful retry/state-update records: 24
- HTTP status codes observed: `401`, `500`

Notable examples:

```text
2026-07-12T13:09:06.914+08:00 | /wham/usage | status=500
2026-07-14T17:54:30.454+08:00 | /wham/usage | status=401
2026-07-12T19:59:50+08:00 | account/rateLimits/updated
2026-07-13T13:38:57+08:00 | account/rateLimits/updated
2026-07-13T21:49:58+08:00 | account/rateLimits/updated
```

Interpretation:

Local fetch or UI-sync failures occurred, and there are also later state-update records. This supports a local retrieval/sync issue, but does not prove a grant-ledger failure.

