# Open source voor identity en toegang

[English](https://github.com/oomny-nl) · [Cloudmetingen](https://github.com/oomny-nl/.github/blob/main/RESULTS.nl.md) · [Bijdragen](https://github.com/oomny-nl/.github/blob/main/CONTRIBUTING.nl.md) · [Beveiliging](https://github.com/oomny-nl/.github/blob/main/SECURITY.md)

Hoe controleer je wat een AI-agent, achtergrondtaak of beheerder mag doen? Draai tien IAM-proeven met fictieve gegevens. Elke demo bevat code en tests. Bij negen hoort ook een opname van 64 seconden.

## Tien demo’s om zelf te draaien

| Demo | Wat controleer je? |
| --- | --- |
| [Dynamische autorisatie](https://github.com/oomny-nl/identity-dynamic/blob/main/README.nl.md) | Stopt een schrijfopdracht na een risicomelding? |
| [Levenscyclus van agents](https://github.com/oomny-nl/agent-lifecycle/blob/main/README.nl.md) | Wat gebeurt er met een agent als de eigenaar van team wisselt? |
| [Agentmandaat](https://github.com/oomny-nl/agent-delegation/blob/main/README.nl.md) | Geldt een mandaat voor precies één dossier? |
| [Mandaatbewijs](https://github.com/oomny-nl/agent-delegation-proof/blob/main/README.nl.md) | Hoe controleert een andere organisatie het mandaat? |
| [Machine-identiteiten](https://github.com/oomny-nl/identity-workloads/blob/main/README.nl.md) | Welk bestand mag een taak verwerken? |
| [Tijdelijke toegang](https://github.com/oomny-nl/identity-temporary/blob/main/README.nl.md) | Stopt toegang zodra de taak sluit? |
| [Passkeyherstel](https://github.com/oomny-nl/identity-passkeys/blob/main/README.nl.md) | Wie mag na verlies van een apparaat een nieuwe passkey registreren? |
| [Doorwerken bij uitval](https://github.com/oomny-nl/identity-continuity/blob/main/README.nl.md) | Kunnen medewerkers doorwerken als Entra ID uitvalt? |
| [Toegangscontrole](https://github.com/oomny-nl/identity-control/blob/main/README.nl.md) | Werkt een ingetrokken recht nog? |
| [Managed identities](https://github.com/oomny-nl/agent-authorization/blob/main/README.nl.md) | Wie kan via een pull request Owner worden? |

[Lees negen demo’s stap voor stap](https://github.com/oomny-nl/.github/blob/main/ACCESSIBILITY.md#nederlands)

## Probeer de dossierdemo

Een medewerker van de fictieve gemeente Lindevoort geeft een AI-assistent toegang tot een dossier. De werkplek krijgt tijdens de opdracht een hoger risico. **Mag de assistent nog een notitie opslaan?**

![Lindevoort · De digitale gemeente](https://raw.githubusercontent.com/oomny-nl/.github/main/profile/assets/cover.nl.svg)

**[Bekijk de dossierdemo · 64 s](https://github.com/oomny-nl/identity-dynamic/blob/main/walkthroughs/identity-dynamic.nl.mp4)** · [Lees de stappen](https://github.com/oomny-nl/identity-dynamic/blob/main/walkthroughs/identity-dynamic.nl.md)

[![Een assistent probeert na een risicomelding een notitie op te slaan](https://raw.githubusercontent.com/oomny-nl/identity-dynamic/main/walkthrough.nl.gif)](https://github.com/oomny-nl/identity-dynamic/blob/main/README.nl.md)

In de fictieve gemeente Lindevoort blijft de teller op **nul notities** staan tot de werkplek opnieuw is beoordeeld. Daarna mag de assistent één notitie opslaan. Als de medewerker uit dienst gaat, blijft de teller op één.

### Lokaal draaien

Gebruik Git, Make en Docker Compose. De standaardscenario’s werken zonder cloudaccount of betaald model.

```sh
git clone https://github.com/oomny-nl/identity-dynamic.git
cd identity-dynamic
make demo LANGUAGE=nl
make test
make down
```

Start `make desk` en open [het Nederlandse dossier](http://127.0.0.1:8787/#nl) op je eigen computer. Alle gegevens zijn fictief.

## Meedoen

Een andere uitkomst gekregen? [Meld de stappen](https://github.com/oomny-nl/identity-dynamic/issues/new/choose) voor de dossierdemo of open een issue bij de demo die je hebt gebruikt. Nederlands en Engels zijn beide welkom.

[Gedragscode](https://github.com/oomny-nl/.github/blob/main/CODE_OF_CONDUCT.md#gedragscode) · [Hulp](https://github.com/oomny-nl/.github/blob/main/SUPPORT.md) · [Oomny](https://www.oomny.nl)
