# Bijdragen aan Oomny

[English](CONTRIBUTING.md) · [Gedragscode](CODE_OF_CONDUCT.md#gedragscode) · [Hulp](SUPPORT.md)

Open een issue bij de demo die je hebt geprobeerd. Nederlands en Engels zijn beide welkom.
Volg voor een beveiligingsmelding de [vertrouwelijke meldroute](SECURITY.md).

## Maak een beslissing reproduceerbaar

1. Gebruik een aparte clone en controleer de vereisten in de README.
2. Draai `make demo LANGUAGE=nl` of `make demo`. Noteer stap, verwachting en uitkomst.
3. Vermeld de versie (`git rev-parse --short HEAD`), je besturingssysteem en Docker Compose-versie.
4. Geef een klein fictief voorbeeld. Laat persoonsgegevens, tenantdetails, tokens en ruwe logs weg.
5. Draai `make down`. Sommige demo’s wissen lokale Docker-volumes. Houd andere gegevens apart.

## Dien een wijziging in

Beschrijf welke beslissing of instructie verandert. Voeg bij nieuw gedrag een regressietest toe
en voer de projectcontroles uit. Werk voor bezoekers beide taalversies bij. Houd simulaties
en proeven bij een leverancier uit elkaar. Controleer de licentie van het project.
Bij een documentatieverbetering volstaat een gecorrigeerd voorbeeld.
