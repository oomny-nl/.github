![Lindevoort · De digitale gemeente](https://raw.githubusercontent.com/oomny-nl/.github/main/profile/assets/cover.nl.svg)
![Illustratie met AI van een medewerker aan een gemeentebalie](https://raw.githubusercontent.com/oomny-nl/.github/main/profile/assets/office.jpg)

# Wie mag namens een medewerker handelen?

[Read in English](https://github.com/oomny-nl)

Een medewerker geeft een AI-assistent toegang tot een dossier. Dan verandert het risico van de werkplek. **Mag de assistent nog een notitie opslaan?**

**[Bekijk de dossierdemo · 64 s](https://github.com/oomny-nl/identity-dynamic/blob/main/walkthroughs/identity-dynamic.nl.mp4)** · [Lees de stappen](https://github.com/oomny-nl/identity-dynamic/blob/main/walkthroughs/identity-dynamic.nl.md) · [Vergelijk de cloudproeven](https://github.com/oomny-nl/.github/blob/main/RESULTS.nl.md)

[![Een assistent probeert na een risicomelding een notitie op te slaan](https://raw.githubusercontent.com/oomny-nl/identity-dynamic/main/walkthrough.nl.gif)](https://github.com/oomny-nl/identity-dynamic/blob/main/README.nl.md)

In de fictieve gemeente Lindevoort blijft de teller op **nul notities** staan tot de werkplek opnieuw is beoordeeld. Daarna mag de assistent één notitie opslaan. Als de medewerker uit dienst gaat, blijft de teller op één.

## Zes demo’s om zelf te draaien

| Demo | Wat controleer je? |
| --- | --- |
| [Dynamische autorisatie](https://github.com/oomny-nl/identity-dynamic/blob/main/README.nl.md) | Stopt een schrijfopdracht na een risicomelding? |
| [Levenscyclus van agents](https://github.com/oomny-nl/agent-lifecycle/blob/main/README.nl.md) | Wat gebeurt er met een agent als de eigenaar van team wisselt? |
| [Agentmandaat](https://github.com/oomny-nl/agent-delegation/blob/main/README.nl.md) | Geldt een mandaat voor precies één dossier? |
| [Mandaatbewijs](https://github.com/oomny-nl/agent-delegation-proof/blob/main/README.nl.md) | Hoe controleert een andere organisatie het mandaat? |
| [Machine-identiteiten](https://github.com/oomny-nl/identity-workloads/blob/main/README.nl.md) | Welk bestand mag een taak verwerken? |
| [Tijdelijke toegang](https://github.com/oomny-nl/identity-temporary/blob/main/README.nl.md) | Stopt toegang zodra de taak sluit? |

## Probeer de eerste casus

Gebruik Git, Make en Docker Compose. De standaardscenario’s werken zonder cloudaccount of betaald model.

```sh
git clone https://github.com/oomny-nl/identity-dynamic.git
cd identity-dynamic
make demo LANGUAGE=nl
make test
make down
```

Start `make desk` en open [het Nederlandse dossier](http://127.0.0.1:8787/#nl) op je eigen computer. Alle gegevens zijn fictief.

Wil je een demo later terugvinden? Geef die repository een **ster**. Help mee door een
[reproduceerbaar resultaat te delen](https://github.com/oomny-nl/.github/blob/main/CONTRIBUTING.nl.md).

Michael Owen Meijer bouwt identityoplossingen en AI-agents voor overheid en cloud.
[Oomny](https://www.oomny.nl) · [LinkedIn](https://www.linkedin.com/in/momeijer) · [Vertrouwelijk melden](https://github.com/oomny-nl/.github/blob/main/SECURITY.md)
