# Welke toegang verdween echt?

[English](RESULTS.md) · [Alle demo’s](profile/README.nl.md)

**15 tot en met 17 december 2026 · UTC**

[De achtergrondtaak](https://github.com/oomny-nl/identity-workloads/blob/main/CLOUD.nl.md) las hetzelfde rapport in drie clouds.
De [beheerder](https://github.com/oomny-nl/identity-temporary/blob/main/README.nl.md) vroeg tijdelijk leesrecht aan.
Bij de [dossierproef](https://github.com/oomny-nl/identity-dynamic/blob/main/README.nl.md) weigerde de lokale API de schrijfopdracht.
De cloudproeven toetsten afzonderlijk de aanmeldregels.

| Proef | Gemeten uitkomst | Wat staat nog open? |
| --- | --- | --- |
| Azure Blob Storage · live | [Eén GitHub-taak](https://github.com/oomny-nl/identity-workloads/actions/runs/50048553343) gebruikte één token. C-17 gaf 200, 403, 200 en 403. C-18 gaf steeds 403. De laatste weigering is 64 seconden na bevestiging van de rolverwijdering gemeten. | De precieze doorwerktijd tussen de metingen. |
| Google Cloud Storage · live | [Eén GitHub-taak](https://github.com/oomny-nl/identity-workloads/actions/runs/50035754078) las C-17 met hetzelfde token vóór afloop en na hernieuwde toegang. Na afloop en intrekking volgde 403. C-18 gaf vier keer 403. | De precieze doorwerktijd tussen de metingen. |
| Google IAM · live | IAM accepteerde een token en weigerde het 660 seconden later met `ACCESS_TOKEN_EXPIRED`. | Het precieze tijdstip waarop het token niet meer werkte. |
| AWS STS · live | AWS accepteerde de herbruikbare workflow en weigerde de rechtstreekse taak. Dezelfde sessie werkte vóór de eindtijd en gaf daarna `ExpiredToken`. | Het precieze omslagpunt tussen de twee controles. |
| Amazon S3 · live | [Eén GitHub-sessie](https://github.com/oomny-nl/identity-workloads/actions/runs/50058669772) las C-17, verloor toegang bij afloop, kreeg opnieuw toegang en verloor die na intrekking. S3 weigerde C-18 vier keer. | De precieze doorwerktijd. De laatste weigering is 36 seconden na de verwijderbevestiging gemeten. |
| AWS IAM · simulatie | C-17 was toegestaan bij aanvang en geweigerd op het eindtijdstip. C-18 werd alle vijf keer geweigerd. | Een simulatie alleen bewijst geen bestandstoegang. |
| Microsoft Entra PIM · live | Het groepslidmaatschap verscheen na verwerking en verdween na afloop en na eerdere intrekking. | Toegang tot een beveiligde applicatie. |
| Azure RBAC · live | Na goedkeuring kon de aanvrager één lege resourcegroep lezen. Na afloop en na eerdere beëindiging gaf Azure weer HTTP 403. | Onafhankelijke menselijke beoordeling en toegang tot blobs. |
| Conditional Access · What If | De regel in rapportagemodus gold alleen bij hoog risico. Bij laag en gemiddeld risico sloeg Microsoft de regel over. | Een echte aanmelding en een geblokkeerde schrijfopdracht tijdens de sessie. |
| Identity Protection · live API-controle | Beide lijsten en vier gefilterde opvragen gaven HTTP 200 zonder records. | Een risicowijziging tijdens een echte sessie en de reactie van de applicatie daarop. |
| Okta · live API-controle | De serviceapp kon het globale sessiebeleid en de regel lezen. De aanvraag voor applicatiebeleid gaf HTTP 403. | De leesrol geldt alleen voor het globale sessiebeleid. |
| Okta Adaptive MFA · live | Bij hoog risico vroeg de appregel opnieuw om MFA. Okta verifieerde een passkey. | Een risicowijziging tijdens een actieve sessie. |
| [Okta-passkeyherstel](https://github.com/oomny-nl/identity-passkeys/blob/main/README.nl.md) · live | Na het beëindigen van de herstelsessie gaf de nieuwe passkey van 1Password toegang tot het Okta-dashboard. | We hebben de oude passkey niet opnieuw aangeboden. |
| [Microsoft Entra-herstel](https://github.com/oomny-nl/identity-passkeys/blob/main/README.nl.md) · live | De gebruiker registreerde met een Temporary Access Pass een vervangende passkey en meldde zich na intrekking opnieuw aan. | De gebruikte sleutel is niet te identificeren in het aanmeldlog. |

## Welke regel vroeg om een passkey?

Okta beoordeelde beide aanmeldingen als hoog risico. We wijzigden de
risicovoorwaarde van één regel voor een tijdelijke native app met één
labgebruiker. Het globale sessiebeleid bleef gelijk.

| Risicovoorwaarde in de regel | Regel die Okta toepaste | Uitkomst in het systeemlog |
| --- | --- | --- |
| Laag | Vangnetregel | `ALLOW` |
| Hoog | Twee factortypen, bescherming tegen phishing en een nieuwe controle bij elke aanmelding | `CHALLENGE`, daarna WebAuthn `SUCCESS` |

De verificatie en de MFA-vraag hadden dezelfde aanvraag- en sessie-ID’s.
De lokale client weigerde bij beide pogingen de HTTP-headers van het formulier.

Bij de derde poging bleef de regel voor hoog risico actief. De app ontving de
autorisatiecode via de querystring. De client wisselde de code in met PKCE
(S256), controleerde de handtekening van het ID-token en vond `mfa` in de
claim `amr`. Het bewijs voor WebAuthn komt uit het systeemlog.

We verwijderden de testapp en controleerden dat er geen apps meer aan het
beleid gekoppeld waren. Daarna verwijderden we het beleid met de risicoregel.
De vijf oorspronkelijke aanmeldbeleidsregels voor apps bleven staan.

## Wanneer kon de aanvrager de resourcegroep lezen?

Eén persoon gebruikte twee labaccounts voor aanvraag en goedkeuring van de rol Reader
op één lege resourcegroep. We lazen op 17 december telkens dezelfde resourcegroep
via Azure Resource Manager. De nulmeting en beide metingen tijdens het wachten op
goedkeuring gaven 403. Alle tijden zijn in UTC.

| Einde | Goedgekeurd | Nog 403 | Eerste 200 | Laatste 200 | Volgende 403 |
| --- | --- | --- | --- | --- | --- |
| Verlopen om 10:37:49.793 | 10:31:49.126 | 10:31:50 | 10:31:59 | 10:37:38 | 10:37:51 |
| Gestopt om 10:48:59 | 10:43:22.211 | 10:43:23 | 10:43:32 | 10:48:59 | 10:49:12 |

De tweede toewijzing zou om 11:08:22.877 verlopen. We trokken de mogelijkheid
tot activeren in, herstelden de beleidsregel en controleerden de verwijdering van
de resourcegroep. Het exacte omslagpunt ligt tussen de metingen.

## Wanneer verdween het groepslidmaatschap?

Het auditlog en de groepsopvragen gaan over dezelfde testgebruiker en groep.
Alle tijden zijn in seconden vanaf de gebeurtenis in de eerste kolom.

| Start | Verwijdering in auditlog | PIM gereed | Laatste verzonden opvraag die het lid nog vond | Eerste antwoord zonder lid |
| --- | ---: | ---: | ---: | ---: |
| Geplande eindtijd | 0,986 | 6,227 | 8,773 | 13,094 |
| Verzoek om vervroegde intrekking | 1,521 | 7,002 | 10,315 | 13,613 |

De audittijden beschrijven de gebeurtenissen. De laatste twee kolommen gebruiken
de klok van de testcomputer. De tussenpozen, netwerktijd en klokverschillen
beïnvloeden de waarnemingen. Een aangesloten applicatie kan op een ander moment
reageren. Eén persoon beheerde beide accounts. De testgroep is na afloop verwijderd.

[Bekijk de geschoonde metingen](evidence/providers.json). De opnamen tonen de lokale demo’s.
