# Who can act on your behalf?

[Lees in het Nederlands](https://github.com/oomny-nl/.github/blob/main/profile/README.nl.md) · [Oomny](https://www.oomny.nl)

A caseworker asks an AI assistant to update a file. The device becomes untrusted.
The caseworker is still signed in. **Can the assistant save the next note?**

[![An AI assistant tries to save a case note after a risk change](https://raw.githubusercontent.com/oomny-nl/identity-dynamic/main/walkthrough.en.gif)](https://github.com/oomny-nl/identity-dynamic)

[**Follow the nine steps of the digital municipality →**](https://github.com/oomny-nl/identity-2027)

Eight labs follow a fictional public service from a new hire's first day to their last.
The [sample run](https://github.com/oomny-nl/identity-2027/blob/main/evidence/local.json)
records 19 grants and 18 refusals across five labs. Three agent projects run their own checks.

### Start with a question

| What do you need to verify? | Run the lab | Main components |
| --- | --- | --- |
| Can a change in risk stop a write? | [Dynamic authorisation](https://github.com/oomny-nl/identity-dynamic) | OPA, OpenFGA, MCP |
| Who inherits an agent after a transfer? | [Agent lifecycle](https://github.com/oomny-nl/agent-lifecycle) | SCIM, OpenFGA |
| Can a mandate cover just one case? | [Agent delegation](https://github.com/oomny-nl/agent-delegation) | Keycloak, OAuth, DPoP |
| How can another organisation verify it? | [Proof of delegation](https://github.com/oomny-nl/agent-delegation-proof) | SD-JWT VC, status lists |
| Which file may a job process? | [Workload identities](https://github.com/oomny-nl/identity-workloads) | Keycloak, OpenFGA |
| Does access end when the task closes? | [Temporary access](https://github.com/oomny-nl/identity-temporary) | OPA, conditional tuples |
| Can someone recover from a lost device? | [Passkeys](https://github.com/oomny-nl/identity-passkeys) | WebAuthn, Chromium |
| Has the target actually removed access? | [Revocation checks](https://github.com/oomny-nl/identity-control) | SQLite, OpenFGA |

### Try the first case

Use Git, Make and Docker Compose. The default scenarios need no cloud account or paid model.

```sh
git clone https://github.com/oomny-nl/identity-dynamic.git
cd identity-dynamic
make demo
make test
make down
```

Look for the refused write, then the single note after reassessment. Compare
[local checks, simulations and vendor coverage](https://github.com/oomny-nl/identity-2027/blob/main/PLATFORMS.md).

If you want to find a lab again, **star its repository**. To help improve it,
[share a reproducible result](https://github.com/oomny-nl/.github/blob/main/CONTRIBUTING.md).

Michael Owen Meijer builds identity systems and AI agents for government and cloud services.
[LinkedIn](https://www.linkedin.com/in/momeijer) · [Report a security concern privately](https://github.com/oomny-nl/.github/blob/main/SECURITY.md)
