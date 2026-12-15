![Lindevoort · The digital municipality](https://raw.githubusercontent.com/oomny-nl/.github/main/profile/assets/cover.en.svg)
![AI illustration of a caseworker at a municipal service desk](https://raw.githubusercontent.com/oomny-nl/.github/main/profile/assets/office.jpg)

# Who can act on a caseworker’s behalf?

[Lees in het Nederlands](https://github.com/oomny-nl/.github/blob/main/profile/README.nl.md)

A caseworker gives an AI assistant access to a file. Then the device risk changes. **Can the assistant still save a note?**

[**Follow the nine steps of the digital municipality**](https://github.com/oomny-nl/identity-2027) · [Watch the case demo · 64 s](https://github.com/oomny-nl/identity-2027/blob/main/walkthroughs/identity-dynamic.en.mp4)

[![An AI assistant tries to save a case note after a risk change](https://raw.githubusercontent.com/oomny-nl/identity-dynamic/main/walkthrough.en.gif)](https://github.com/oomny-nl/identity-dynamic)

Eight labs follow a fictional public service from a new hire's first day to their last.
The [sample run](https://github.com/oomny-nl/identity-2027/blob/main/evidence/local.json)
records 19 grants and 18 refusals across five labs. Three agent projects run their own checks.

## Questions about access

| What do you need to verify? | Run the lab | Main components |
| --- | --- | --- |
| Can a change in risk stop a write? | [Dynamic authorization](https://github.com/oomny-nl/identity-dynamic) | OPA, OpenFGA, MCP |
| Who inherits an agent after a transfer? | [Agent lifecycle](https://github.com/oomny-nl/agent-lifecycle) | SCIM, OpenFGA |
| Can an agent act on just one case? | [Agent delegation](https://github.com/oomny-nl/agent-delegation) | Keycloak, OAuth, DPoP |
| How can another organization verify it? | [Proof of delegation](https://github.com/oomny-nl/agent-delegation-proof) | SD-JWT VC, status lists |
| Which file may a job process? | [Workload identities](https://github.com/oomny-nl/identity-workloads) | Keycloak, OpenFGA |
| Does access end when the task closes? | [Temporary access](https://github.com/oomny-nl/identity-temporary) | OPA, conditional tuples |
| Can someone recover from a lost device? | [Passkeys](https://github.com/oomny-nl/identity-passkeys) | WebAuthn, Chromium |
| Has the target actually removed access? | [Revocation checks](https://github.com/oomny-nl/identity-control) | SQLite, OpenFGA |

## Try the first case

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
[Oomny](https://www.oomny.nl) · [LinkedIn](https://www.linkedin.com/in/momeijer) · [Report a security concern privately](https://github.com/oomny-nl/.github/blob/main/SECURITY.md)
