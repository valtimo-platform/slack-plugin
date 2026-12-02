# Release notes

Overzicht van wijzigingen per versie van de Slack-plugin.

## 7.0.0

Vereist Valtimo 13.57.0 of hoger. De plugin is bijgewerkt naar Spring Boot 4 en Jackson 3 en werkt daardoor niet
meer met eerdere Valtimo-versies.

## 6.1.2

Ondersteuning voor Valtimo 13.48.0.

## 6.1.1

Een dossier dat door een binnenkomend Slack-bericht wordt gestart, toont nu de gegevens van dat
bericht in plaats van leeg te blijven.

## 6.1.0

Nieuwe actie `receive-message`: een Slack-kanaal uitlezen en per bericht een dossier starten,
of een dossier vervolgen met het antwoord in de thread. Een planner leest alleen de kanalen
waar een proceskoppeling naar verwijst, slaat de geschiedenis van een kanaal over en houdt
per kanaal bij hoe ver het gelezen is. `post-message` legt daarnaast vast in welke thread het
bericht is geplaatst, zodat een dossier op de antwoorden kan wachten, en kan met de nieuwe
eigenschap *Thread* zelf in een bestaande thread antwoorden.

## 6.0.1

Valtimo bijgewerkt naar versie 13.41.0.

## 6.0.0
Ondergebracht in een eigen repository met voorbeeldapplicatie, aparte documentatie en een PR-checks workflow. Broncode gesynchroniseerd met de monorepo en ktlint-issues opgelost.

## 5.0.0
Eerste publieke release: berichten en bijlagen versturen naar een Slack-kanaal.
