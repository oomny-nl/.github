![Lindevoort · The digital municipality](https://raw.githubusercontent.com/oomny-nl/.github/main/profile/assets/cover.en.svg)
![AI illustration of a caseworker at a municipal service desk](https://raw.githubusercontent.com/oomny-nl/.github/main/profile/assets/office.jpg)

# Who can act on a caseworker’s behalf?

[Lees in het Nederlands](https://github.com/oomny-nl/.github/blob/main/profile/README.nl.md)

A caseworker gives an AI assistant access to a file. Then the device risk changes. **Can the assistant still save a note?**

**[Watch the case demo · 64 s](https://github.com/oomny-nl/identity-dynamic/blob/main/walkthroughs/identity-dynamic.en.mp4)** · [Read the transcript](https://github.com/oomny-nl/identity-dynamic/blob/main/walkthroughs/identity-dynamic.en.md) · [Compare cloud results](https://github.com/oomny-nl/.github/blob/main/RESULTS.md)

[![An AI assistant tries to save a case note after a risk change](https://raw.githubusercontent.com/oomny-nl/identity-dynamic/main/walkthrough.en.gif)](https://github.com/oomny-nl/identity-dynamic)

In the fictional municipality of Lindevoort, the counter stays at **zero notes** until a caseworker reviews the device. The assistant can then save one note. When the caseworker leaves, the counter stays at one.

## Six labs you can run

| Lab | What can you verify? |
| --- | --- |
| [Dynamic authorization](https://github.com/oomny-nl/identity-dynamic) | Can a change in risk stop a write? |
| [Agent lifecycle](https://github.com/oomny-nl/agent-lifecycle) | Who inherits an agent after a transfer? |
| [Agent delegation](https://github.com/oomny-nl/agent-delegation) | Can an agent act on just one case? |
| [Proof of delegation](https://github.com/oomny-nl/agent-delegation-proof) | How can another organization verify it? |
| [Workload identities](https://github.com/oomny-nl/identity-workloads) | Which file may a job process? |
| [Temporary access](https://github.com/oomny-nl/identity-temporary) | Does access end when the task closes? |

## Try the first case

Use Git, Make and Docker Compose. The default scenarios need no cloud account or paid model.

```sh
git clone https://github.com/oomny-nl/identity-dynamic.git
cd identity-dynamic
make demo
make test
make down
```

Run `make desk` to try the [interactive case desk](https://github.com/oomny-nl/identity-dynamic) on your machine. All records are synthetic.

If you want to find a lab again, **star its repository**. To help improve it,
[share a reproducible result](https://github.com/oomny-nl/.github/blob/main/CONTRIBUTING.md).

Michael Owen Meijer builds identity systems and AI agents for government and cloud services.
[Oomny](https://www.oomny.nl) · [LinkedIn](https://www.linkedin.com/in/momeijer) · [Report a security concern privately](https://github.com/oomny-nl/.github/blob/main/SECURITY.md)
