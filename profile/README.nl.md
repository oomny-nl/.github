![Lindevoort · De digitale gemeente](https://raw.githubusercontent.com/oomny-nl/.github/main/profile/assets/cover.nl.svg)
![Illustratie met AI van een medewerker aan een gemeentebalie](https://raw.githubusercontent.com/oomny-nl/.github/main/profile/assets/office.jpg)

# Wie mag namens een medewerker handelen?

[Read in English](https://github.com/oomny-nl)

Een medewerker geeft een AI-assistent toegang tot een dossier. Dan verandert het risico van de werkplek. **Mag de assistent nog een notitie opslaan?**

[**Volg de negen stappen van de digitale gemeente**](https://github.com/oomny-nl/identity-2027/blob/main/README.nl.md) · [Bekijk de dossierdemo · 64 s](https://github.com/oomny-nl/identity-2027/blob/main/walkthroughs/identity-dynamic.nl.mp4)

[![Een assistent probeert na een risicomelding een notitie op te slaan](https://raw.githubusercontent.com/oomny-nl/identity-dynamic/main/walkthrough.nl.gif)](https://github.com/oomny-nl/identity-dynamic/blob/main/README.nl.md)

Acht demo’s volgen een medewerker van de fictieve gemeente Lindevoort, van de eerste werkdag tot uitdiensttreding.
In de [voorbeeldrun](https://github.com/oomny-nl/identity-2027/blob/main/evidence/local.json)
gaven vijf demo’s 19 keer toegang en weigerden die 18 keer. Drie agentprojecten voerden hun eigen controles uit.

## Vragen over toegang

| Wat wil je toetsen? | Bekijk de demo | Techniek |
| --- | --- | --- |
| Stopt een schrijfopdracht na een risicomelding? | [Dynamische autorisatie](https://github.com/oomny-nl/identity-dynamic/blob/main/README.nl.md) | OPA, OpenFGA, MCP |
| Wat gebeurt er met een agent als de eigenaar van team wisselt? | [Levenscyclus van agents](https://github.com/oomny-nl/agent-lifecycle/blob/main/README.nl.md) | SCIM, OpenFGA |
| Geldt een mandaat voor precies één dossier? | [Agentmandaat](https://github.com/oomny-nl/agent-delegation/blob/main/README.nl.md) | Keycloak, OAuth, DPoP |
| Hoe controleert een andere organisatie het mandaat? | [Mandaatbewijs](https://github.com/oomny-nl/agent-delegation-proof/blob/main/README.nl.md) | SD-JWT VC, statuslijsten |
| Welk bestand mag een taak verwerken? | [Machine-identiteiten](https://github.com/oomny-nl/identity-workloads/blob/main/README.nl.md) | Keycloak, OpenFGA |
| Stopt toegang zodra de taak sluit? | [Tijdelijke toegang](https://github.com/oomny-nl/identity-temporary/blob/main/README.nl.md) | OPA, tijdsvoorwaarden |
| Hoe herstel je toegang na verlies van een apparaat? | [Passkeys](https://github.com/oomny-nl/identity-passkeys/blob/main/README.nl.md) | WebAuthn, Chromium |
| Is het recht echt weg in het doelsysteem? | [Intrekking controleren](https://github.com/oomny-nl/identity-control/blob/main/README.nl.md) | SQLite, OpenFGA |

## Probeer de eerste casus

Gebruik Git, Make en Docker Compose. De standaardscenario’s werken zonder cloudaccount of betaald model.

```sh
git clone https://github.com/oomny-nl/identity-dynamic.git
cd identity-dynamic
make demo LANGUAGE=nl
make test
make down
```

Let op de geweigerde schrijfopdracht en de ene notitie na herbeoordeling. Bekijk
[wat lokaal is getest, gesimuleerd en nog openstaat](https://github.com/oomny-nl/identity-2027/blob/main/PLATFORMS.nl.md).

Wil je een demo later terugvinden? Geef die repository een **ster**. Help mee door een
[reproduceerbaar resultaat te delen](https://github.com/oomny-nl/.github/blob/main/CONTRIBUTING.nl.md).

Michael Owen Meijer bouwt identityoplossingen en AI-agents voor overheid en cloud.
[Oomny](https://www.oomny.nl) · [LinkedIn](https://www.linkedin.com/in/momeijer) · [Vertrouwelijk melden](https://github.com/oomny-nl/.github/blob/main/SECURITY.md)
