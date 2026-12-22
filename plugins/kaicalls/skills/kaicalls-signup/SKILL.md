---
name: kaicalls-signup
description: "Use when helping a new user create or connect a KaiCalls account through API-first signup, checkout, dashboard access, or the hosted MCP connector."
---

# KaiCalls Signup

Use this skill for onboarding a new KaiCalls account or connecting an existing account.

## Existing Account

For an existing account, prefer the hosted MCP connector:

```text
https://www.kaicalls.com/api/mcp
```

The user signs in with KaiCalls and approves access. Access is scoped to the authenticated account and linked businesses.

## New Account

Signup takes two requests to the same address, because KaiCalls emails the owner a code:

```text
POST https://www.kaicalls.com/api/v1/signup
```

Fields:

- `business_name`: required
- `email`: required. It must be a real inbox, because the code goes there
- `api_key_scopes`: the scopes the new key gets, for example `["calls:write", "calls:read", "agents:read"]`. This list is the whole list. Without it the key can't place calls
- `business_type`, `website`, `phone_forward_to`: optional

## Signup Workflow

1. Collect the business name and email, and get the user's approval to create the account.
2. Send the first request. The reply has `status: "otp_sent"` and a `challenge_id`. There is no key yet.
3. Ask the user for the six-digit code from their email.
4. Send the same fields again, plus `otp_code` and `challenge_id`. The reply has `api_key` and `agent_id`.
5. Have the user store the key right away. It is shown once.
6. Outbound calls work right away. To answer incoming calls, the user finishes setup and gets a phone number in the dashboard. Never fill in payment details.

## Safety Rules

- Do not create accounts with email addresses the user did not provide or approve.
- Do not expose returned API keys in logs, tickets, public messages, or source files.
- Do not assume a sandbox key prefix exists unless the live docs say it is available.
- Treat checkout and dashboard magic links as private.
