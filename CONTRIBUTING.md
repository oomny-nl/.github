# Contributing to Oomny

[Nederlands](CONTRIBUTING.nl.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md)

Use the issue tracker of the lab you tried. English and Dutch are equally welcome.
For a security concern, follow the [private reporting instructions](SECURITY.md).

## Reproduce a decision

1. Use a disposable checkout and the prerequisites in that project's README.
2. Run `make demo` or `make demo LANGUAGE=nl`. Note the step, expected outcome and actual outcome.
3. Include the revision (`git rev-parse --short HEAD`), OS and Docker Compose version.
4. Share a small synthetic example. Leave out personal data, tenant details, tokens and raw logs.
5. Run `make down`. Some labs reset local Docker volumes, so keep unrelated data separate.

## Submit a change

Explain which decision or instruction changes. Add a regression test for new behaviour
and run the project's checks. Update both language versions for user-facing changes.
Keep simulated results separate from tests against a real provider. Check the repository's
licence before contributing. For documentation improvements, a corrected example is enough.
