# Open-source identity and access labs

[Nederlands](https://github.com/oomny-nl/.github/blob/main/profile/README.nl.md) · [Cloud results](https://github.com/oomny-nl/.github/blob/main/RESULTS.md) · [Contributing](https://github.com/oomny-nl/.github/blob/main/CONTRIBUTING.md) · [Security](https://github.com/oomny-nl/.github/blob/main/SECURITY.md)

Test what an AI agent, a workload or an administrator can do on someone else’s behalf. Each of the ten labs includes runnable code and tests with synthetic data. Nine also have a 64-second recording.

## Ten labs you can run

| Lab | What can you verify? |
| --- | --- |
| [Dynamic authorization](https://github.com/oomny-nl/identity-dynamic) | Can a change in risk stop a write? |
| [Agent lifecycle](https://github.com/oomny-nl/agent-lifecycle) | Who inherits an agent after a transfer? |
| [Agent delegation](https://github.com/oomny-nl/agent-delegation) | Can an agent act on just one case? |
| [Proof of delegation](https://github.com/oomny-nl/agent-delegation-proof) | How can another organization verify it? |
| [Workload identities](https://github.com/oomny-nl/identity-workloads) | Which file may a job process? |
| [Temporary access](https://github.com/oomny-nl/identity-temporary) | Does access end when the task closes? |
| [Passkey recovery](https://github.com/oomny-nl/identity-passkeys) | Who can register a replacement after a device is lost? |
| [Identity continuity](https://github.com/oomny-nl/identity-continuity) | Can staff keep working when Entra ID is unavailable? |
| [Access reviews](https://github.com/oomny-nl/identity-control) | Does a revoked right still work? |
| [Managed identities](https://github.com/oomny-nl/agent-authorization) | Who can become Owner through a pull request? |

[Read the nine transcripts](https://github.com/oomny-nl/.github/blob/main/ACCESSIBILITY.md)

## Try the case desk

A caseworker in the fictional municipality of Lindevoort gives an AI assistant access to a file. The device risk changes mid-task. **Can the assistant still save a note?**

![Lindevoort · The digital municipality](https://raw.githubusercontent.com/oomny-nl/.github/main/profile/assets/cover.en.svg)

**[Watch the case demo · 64 s](https://github.com/oomny-nl/identity-dynamic/blob/main/walkthroughs/identity-dynamic.en.mp4)** · [Read the transcript](https://github.com/oomny-nl/identity-dynamic/blob/main/walkthroughs/identity-dynamic.en.md)

[![An AI assistant tries to save a case note after a risk change](https://raw.githubusercontent.com/oomny-nl/identity-dynamic/main/walkthrough.en.gif)](https://github.com/oomny-nl/identity-dynamic)

In the fictional municipality of Lindevoort, the counter stays at **zero notes** until a caseworker reviews the device. The assistant can then save one note. When the caseworker leaves, the counter stays at one.

### Run locally

Use Git, Make and Docker Compose. The default scenarios need no cloud account or paid model.

```sh
git clone https://github.com/oomny-nl/identity-dynamic.git
cd identity-dynamic
make demo
make test
make down
```

Run `make desk` to try the [interactive case desk](https://github.com/oomny-nl/identity-dynamic) on your machine. All records are synthetic.

## Get involved

Did a check give a different result? [Report it for the case desk](https://github.com/oomny-nl/identity-dynamic/issues/new/choose) or open an issue in the lab you ran. We welcome reports and pull requests in English and Dutch.

[Code of conduct](https://github.com/oomny-nl/.github/blob/main/CODE_OF_CONDUCT.md) · [Support](https://github.com/oomny-nl/.github/blob/main/SUPPORT.md) · [Oomny](https://www.oomny.nl/en/)
