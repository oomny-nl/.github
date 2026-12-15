# Identity engineering for public services and cloud platforms

[Nederlands](README.nl.md)

When an AI assistant opens a case, who authorised it? What changes if the caseworker moves to
another team? These labs use synthetic municipal records to make each decision visible.

## The digital municipality

[Explore all eight labs](https://github.com/oomny-nl/identity-2027) in English or Dutch.
The nine-step case follows a new employee, an agent and a reporting job from enrolment to
offboarding. It also checks passkey recovery, temporary access and the time between a
revocation decision and the target system's refusal.

## Run a case locally

| Question | Working example | What to look for |
| --- | --- | --- |
| Who can delegate a case? | [Agent delegation](https://github.com/oomny-nl/agent-mandaat) | A new decision for every tool call, with Keycloak, OAuth and MCP |
| Who is responsible when a team changes? | [Agent lifecycle](https://github.com/oomny-nl/agent-levenscyclus) | SCIM changes, OpenFGA checks and the next request after departure |
| How can another organisation verify permission? | [Cross-organisation mandates](https://github.com/oomny-nl/agent-mandaatbewijs) | Selective disclosure and the delay before revocation becomes visible |

Clone a repository and run `make demo` with Docker Compose. Use `make down` to remove its local lab.
The default scenarios run without a paid model or cloud account.

## About Oomny

Michael Owen Meijer designs and implements identity systems and builds AI agents.
The repositories document their assumptions, tests and limits.

[Oomny](https://www.oomny.nl) · [LinkedIn](https://www.linkedin.com/in/momeijer)
