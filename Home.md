# Office365-Scoutnet-synk

Synkronisering av Scoutnets e-postlistor till Office 365.

Du kan med de här funktionerna synkronisera användarkonton med personer i
Scoutnet som har en funktionärsroll, synkronisera distributionslistor med
e-postlistor i Scoutnet samt skapa och synkronisera Microsoft 365-grupper och
Teams-team utifrån Scoutnets maillistor och roller.

Modulen `Office365-Scoutnet-synk` är tänkt att användas i [Microsoft Azure][azure-runbook],
och köras ifrån en runbook.

Modulen går även att köra på en dator som har minst Powershell 7.6 installerad.

Vid problem, fel, frågor eller tips på förbättringar eller fler funktioner
som du saknar; lägg ett ärende under [Issues][issues] eller mejla
<karl.thoren@scouterna.se>.

I bland kommer det ny funktionalitet, så håll utkik på en ny version genom
att trycka på knappen **Watch** uppe till höger på sidan
för att du kunna bli notifierad vid en ny version.

Du kan ladda ner den senaste versionen via [releases/latest][latest-release]
och där kan du också ser vilken funktionalitet som är ny i respektive version.

Eller via [www.powershellgallery.com/packages/Office365-Scoutnet-synk][powershell-gallery]
där senaste versionen alltid är publicerad.

Wikin innehåller instruktioner för installation, konfiguration och användning.

> **Obs:** Dokumentationen i wikin gäller för release 3.1 och nyare.

## Sätta upp och köra synkning

- [Använda Microsoft Azure][azure-runbook]
- [Använda lokal dator][lokal-dator]

## Manual

- [Manual][manual]
  - [Användarkonton][manual-users]
  - [Distributionsgrupper][manual-distribution]
  - [Microsoft 365-grupper][manual-m365]
  - [Delade mailboxar][manual-shared]
  - [Obligatoriska moment][manual-moments]

## Hjälp

- [Hjälp][support]
- [Ny version][new-version]
- [Testkörning][test]

## Utveckling ock teknik

- [Automatiserade tester][automated-tests]
- [Anonymisera nedladdade JSON-filer][anonymize-json]
- [Tekniska förtydliganden][technical-details]
- [Funktionsreferens][function-reference]

[function-reference]: https://scouterna.github.io/Office365-Scoutnet-synk/
[azure-runbook]: Microsoft-Azure-Runbook
[issues]: ../issues
[latest-release]: ../releases/latest
[powershell-gallery]: https://www.powershellgallery.com/packages/Office365-Scoutnet-synk
[manual]: Manual
[manual-users]: Manual-Användarkonton
[manual-distribution]: Manual-Distributionsgrupper
[manual-m365]: Manual-Microsoft-365-grupper
[manual-shared]: Manual-Delade-mailboxar
[manual-moments]: Manual-Obligatoriska-moment
[support]: Support
[new-version]: Ny-version
[test]: Test
[automated-tests]: Automatiserade-tester
[anonymize-json]: Anonymisera-nedladdade-JSON-filer
[technical-details]: Teknik
[lokal-dator]: Körning-på-dator
