# When did access actually end?

[Nederlands](RESULTS.nl.md) · [All labs](profile/README.md)

**15–17 December 2026 · UTC**

[One reporting job](https://github.com/oomny-nl/identity-workloads/blob/main/CLOUD.md) read the same file in three clouds.
[An operator](https://github.com/oomny-nl/identity-temporary) requested temporary read access.
In the [case desk](https://github.com/oomny-nl/identity-dynamic), the local API refused the write.
The cloud tests checked sign-in policies separately.

| Test | Observed outcome | What remains open |
| --- | --- | --- |
| Azure Blob Storage · live | [One GitHub job](https://github.com/oomny-nl/identity-workloads/actions/runs/50048553343) used one token. C-17 returned 200, 403, 200 and 403. C-18 returned 403 every time. The final refusal was observed 64 seconds after Azure accepted role removal. | Exact propagation time between samples. |
| Google Cloud Storage · live | [One job](https://github.com/oomny-nl/identity-workloads/actions/runs/50035754078) read C-17 with one token before expiry and again after renewal. Expiry and early removal each gave 403. C-18 gave four 403 responses. | Exact propagation time between samples. |
| Google IAM · live | IAM accepted a token and rejected it 660 seconds later with `ACCESS_TOKEN_EXPIRED`. | The exact time the token stopped working. |
| AWS STS · live | AWS accepted the reusable workflow and refused the direct job. The same session worked before its deadline and returned `ExpiredToken` afterwards. | The exact cutoff between the two checks. |
| Amazon S3 · live | [One GitHub session](https://github.com/oomny-nl/identity-workloads/actions/runs/50058669772) verified C-17, lost access at expiry, regained it and lost it again after policy removal. S3 denied C-18 four times. | Exact propagation time. The last denial was observed 36 seconds after removal was acknowledged. |
| AWS IAM · simulation | C-17 was allowed at the start and denied at the end of the window. All five cases denied C-18. | The simulator alone cannot establish file access. |
| Microsoft Entra PIM · live | Group membership appeared after provisioning and disappeared after expiry and early removal. | Access to a protected application. |
| Azure RBAC · live | Reader could read one empty resource group after approval. Both expiry and early deactivation restored HTTP 403. | Independent human review and blob access. |
| Conditional Access · What If | The report-only rule matched high risk. It skipped low and medium risk. | A real sign-in and a blocked write during the session. |
| Identity Protection · live API reads | Both lists and four filtered queries returned HTTP 200 with no records. | A risk change during a live session and an application decision based on it. |
| Okta · live API reads | The service app could read the global session policy and its rule. A query for application policies returned HTTP 403. | The role only covers the global session policy. |
| Okta Adaptive MFA · live | At high risk, the app rule required fresh MFA. Okta verified a passkey. | A change of risk during an active session. |
| [Okta passkey recovery](https://github.com/oomny-nl/identity-passkeys) · live | After we revoked the recovery session, the new 1Password passkey opened the Okta Dashboard. | We did not resubmit the old passkey. |
| [Microsoft Entra recovery](https://github.com/oomny-nl/identity-passkeys) · live | The user enrolled a replacement with a Temporary Access Pass and signed in again after session revocation. | The sign-in log did not identify the specific key. |

## Which rule prompted for a passkey?

Okta rated both sign-ins as high risk. We changed the risk condition on one
rule for a temporary native app assigned to one lab user. The global session
policy stayed the same.

| Risk condition on the rule | Rule Okta applied | System Log outcome |
| --- | --- | --- |
| Low | Catch-all | `ALLOW` |
| High | Two factor types, phishing resistance and a fresh check at every sign-in | `CHALLENGE`, then WebAuthn `SUCCESS` |

We matched the challenge to the verification by authentication request and
session IDs. The local client rejected the headers on both form submissions.

On the third attempt, the app kept the High rule and received the authorization
code through the query string. The client exchanged the code using PKCE (S256),
verified the ID token signature, and found `mfa` in the `amr` claim.
The WebAuthn evidence comes from the System Log.

We removed the test app, checked that no apps were linked to its policy, then
deleted the policy and its rule. The original five app sign-in policies remained.

## When did Azure actually allow the read?

Two lab accounts controlled by one person requested and approved Reader access
on one empty resource group. Each sample is a response to the same Azure Resource
Manager read on 17 December, in UTC. The baseline and both pending requests gave 403.

| End condition | Approved | Still 403 | First 200 | Last 200 | Next 403 |
| --- | --- | --- | --- | --- | --- |
| Expired at 10:37:49.793 | 10:31:49.126 | 10:31:50 | 10:31:59 | 10:37:38 | 10:37:51 |
| Stopped at 10:48:59 | 10:43:22.211 | 10:43:23 | 10:43:32 | 10:48:59 | 10:49:12 |

The second grant would have expired at 11:08:22.877. We removed eligibility,
restored the scoped policy and verified deletion of the resource group.
The samples bound the transition without identifying the exact instant.

## When did membership disappear?

The directory audit and membership queries refer to the same test user and group.
Each row gives seconds since the event in the first column.

| Start | Removal in audit | PIM completed | Last query sent that still found the member | First response without the member |
| --- | ---: | ---: | ---: | ---: |
| Scheduled expiry | 0.986 | 6.227 | 8.773 | 13.094 |
| Early removal requested | 1.521 | 7.002 | 10.315 | 13.613 |

Audit times describe the events. The last two columns use the test machine's clock.
Polling, network time and clock differences affect these observations. A protected
application may update at a different time. One person controlled both accounts.
The lab deleted the group after the tests.

[Inspect the sanitised observations](evidence/providers.json). The recordings show the local labs.
