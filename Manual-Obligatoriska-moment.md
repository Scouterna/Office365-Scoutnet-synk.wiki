## Rapport över obligatoriska moment

Modulen stödjer att skicka en HTML-rapport till de adresser som anges i
`$conf.MandatoryMomentReportRecipients` i [`MaillistSynk.ps1`][maillist-synk]. Rapporten
innehåller
separata avsnitt för **Trygga möten** (`pc_course_89`) och **Registerutdrag**
(`latest_police_check`). Varje avsnitt visar en konfigurerbar beskrivning,
efternamn, förnamn, senaste datum samt roller i kåren och på avdelning.
Beskrivningarna ställs in med `$conf.MandatoryMomentCourseDescription` och
`$conf.MandatoryMomentPoliceCheckDescription`.
Före varje tabell anges varför medlemmar tas med: åldersgränsen, kravet på en
ej exkluderad roll samt att momentet saknas eller behöver förnyas enligt
giltighetstiden eller upphör inom det konfigurerade antalet dagar.
Roller som inte i sig ska göra att en medlem tas med kan anges i
`$conf.MandatoryMomentExcludedRoles` som en lista med rollnamn. En medlem med
minst en annan, ej exkluderad roll tas fortfarande med; rapporten visar då alla
medlemmens roller. Exkluderingen matchar Scoutnets namn på rollen.
T.ex om rollen `Övrig ledare` inte ska generera rapport så sätt
`MandatoryMomentExcludedRoles = @("Övrig ledare")`.

Som standard omfattar rapporten medlemmar som är äldre än 15 år, har minst en
roll i kåren eller på en avdelning och inte har utfört momentet inom de senaste
tre åren. Saknat datum räknas som att momentet aldrig utförts. Dessa regler kan
ändras med `$conf.MandatoryMomentMinimumAge` och
`$conf.MandatoryMomentValidityYears`. 

Rapporten inkluderar även medlemmar vars moment upphör inom ett visst antal 
dagar, vilket ställs in med `$conf.MandatoryMomentDaysBefore` (standard 30 dagar).
Detta möjliggör att påminna i förväg innan giltighetstiden löper ut.

Lämna mottagarlistan tom för att inte
skicka rapporten. Medlemmar utan födelsedatum kan inte ålderskontrolleras och
tas inte med.

Rapporten skickas enligt `$conf.MandatoryMomentReportFrequency`: `Monthly`
(standard, när minst 30 dagar gått sedan senaste lyckade körning), `Weekly`
(när minst 7 dagar gått) eller `Daily` (högst en gång per dag). Rapporten
skickas vid första synkkörningen när tidsgränsen passerat. Om synken till
exempel körs var tredje dag skickas en månadsrapport vid första körningen efter
30 dagar, och en veckorapport vid första körningen efter 7 dagar. För att hålla
koll på när rapporten ska skickas igen behöver datumet för senaste körningen sparas.
[`MaillistSynk.ps1`][maillist-synk] har exempel på hur den informationen kan
sparas.

Alla mottagare måste vara användarkonton med postlåda i den anslutna Microsoft 365-klienten.
Adresser i `MandatoryMomentReportRecipients` valideras mot klientens postlådor. För
`MandatoryMomentReportRecipientsRole` hämtas medlemmens primära SMTP-adress från
Microsoft 365-kontot som är kopplat till Scoutnet-medlemsnumret i `CustomAttribute1`.
Rapporten skickas inte om en manuellt angiven adress inte kan kopplas till en postlåda
i klienten.

### Inställningar för rapport

| Inställning | Standard | Beskrivning |
| --- | --- | --- |
| `MandatoryMomentMinimumAge` | `15` | Åldersgräns. Medlemmar yngre än detta tas inte med i rapporten |
| `MandatoryMomentValidityYears` | `3` | Giltighetstid i år för ett utfört moment |
| `MandatoryMomentDaysBefore` | `30` | Antal dagar innan giltighetstiden går ut som medlemmar tas med i rapporten |
| `MandatoryMomentReportFrequency` | `Monthly` | `Monthly`, `Weekly` eller `Daily` |
| `MandatoryMomentExcludedRoles` | tom | Roller som inte ska orsaka att en medlem tas med |
| `MandatoryMomentCourseExemptMembers` | tom | Medlemsnummer som är undantagna från Trygga möten |
| `MandatoryMomentPoliceCheckExemptMembers` | tom | Medlemsnummer som är undantagna från Registerutdrag |
| `MandatoryMomentCourseDescription` | beskrivande text | Text som visas ovanför Trygga möten-tabellen |
| `MandatoryMomentPoliceCheckDescription` | beskrivande text | Text som visas ovanför Registerutdrag-tabellen |
| `MandatoryMomentReportRecipients` | tom | Adresser till Microsoft 365-användarkonton som får rapporten. Adresser valideras mot klientens postlådor. |
| `MandatoryMomentReportRecipientsRole` | tom | Scoutnet-roller vars medlemmars primära SMTP-adress i Microsoft 365 också får rapporten |

### Undantag för enskilda medlemmar

Medlemmar som kommer med i rapporten men som inte behöver göra ett moment, eller
där det hanteras på annat sätt, kan undantas med medlemsnummer. Det finns en
lista för varje moment:

```powershell
$conf.MandatoryMomentCourseExemptMembers = @("1234", "5678")      # Trygga möten
$conf.MandatoryMomentPoliceCheckExemptMembers = @("1234")         # Registerutdrag
```

Undantaget gäller bara det momentet och både rapporten och påminnelserna.
Medlemmen kan alltså fortfarande vara med för det andra momentet.

## Påminnelser till ledare

Funktionen `Send-SNSMandatoryMomentReminder` skickar ett mail till varje ledare
som behöver göra eller förnya ett moment. Ledaren får ett enda mail som listar
alla moment som behöver åtgärdas, med datum för när momentet senast utfördes
och när giltighetstiden går ut. Anropet finns i [`MaillistSynk.ps1`][maillist-synk].

Påminnelserna använder som standard samma urval som rapporten: frekvensen
`MandatoryMomentReportFrequency`, åldersgränsen `MandatoryMomentMinimumAge`,
giltighetstiden `MandatoryMomentValidityYears`, `MandatoryMomentDaysBefore` och
`MandatoryMomentExcludedRoles`. Vill du ha andra värden för påminnelserna
anger du motsvarande inställning nedan. Är den inte konfigurerad (tom eller `0`)
används rapportens värde. Avsändare är `EmailFromAddress`.
Mailet skickas till medlemmens `email` i Scoutnet, och till
`contact_alt_email` om huvudadressen saknas. Saknas båda loggas en varning och
medlemmen hoppas över.

Inget skickas förrän anropet i körskriptet är avkommenterat (det är
kommenterat som standard). Inställningar:

| Inställning | Standard | Beskrivning |
| --- | --- | --- |
| `MandatoryMomentReminderFrequency` | tom | `Monthly` (minst 30 dagar sedan senaste körning), `Weekly` (minst 7 dagar sedan senaste körning) eller `Daily`. Tom betyder `MandatoryMomentReportFrequency` |
| `MandatoryMomentReminderMinimumAge` | `0` | Åldersgräns. `0` betyder `MandatoryMomentMinimumAge` |
| `MandatoryMomentReminderValidityYears` | `0` | Giltighetstid i år. `0` betyder `MandatoryMomentValidityYears` |
| `MandatoryMomentReminderExcludedRoles` | tom | Roller som inte ska påminnas. Tom betyder `MandatoryMomentExcludedRoles` |
| `MandatoryMomentReminderDaysBefore` | `0` | Antal dagar innan giltighetstiden går ut som påminnelsen börjar skickas. `0` betyder `MandatoryMomentDaysBefore` |
| `MandatoryMomentReminderCc` | tom | Adresser, till exempel ansvariga, som får kopia på varje påminnelse |

Alla som behöver en påminnelse får den vid varje körning som är aktuell enligt
frekvensen, tills momentet är utfört. Rapport och påminnelser använder ett
gemensamt senast-körd-datum i Automation-variabeln
`MandatoryMomentReportLastSent`. Ett misslyckat utskick till en medlem loggas
som fel och stoppar inte övriga. Antalet skickade påminnelser visas i
[sammanfattningen av körningen][sammanfattning].

### Texterna i mailet

Texterna i modulen är korta och ska ändras så att mailet blir komplett.
`{FirstName}`, `{LastName}` och `{Name}` ersätts med medlemmens namn. All text
visas som vanlig text, och radbrytningar bevaras.

| Inställning | Beskrivning |
| --- | --- |
| `MandatoryMomentReminderSubject` | Ämnesrad |
| `MandatoryMomentReminderHeading` | Rubrik i mailet |
| `MandatoryMomentReminderIntro` | Inledande text |
| `MandatoryMomentCourseReminderText` | Text för Trygga möten |
| `MandatoryMomentCourseReminderLinks` | Länkar till informationssidor om Trygga möten |
| `MandatoryMomentPoliceCheckReminderText` | Text för Registerutdrag |
| `MandatoryMomentPoliceCheckReminderLinks` | Länkar till informationssidor om registerutdrag |
| `MandatoryMomentReminderFooter` | Avslutande text, till exempel kontaktuppgifter |

Länkar anges som `Text|https://...` eller bara som en webbadress. Endast
adresser som börjar med `http://` eller `https://` godtas, och ett felaktigt
värde ger ett fel innan något skickas.

```powershell
# Grundinställningar för rapport och påminnelser
$conf.MandatoryMomentMinimumAge = 15
$conf.MandatoryMomentValidityYears = 3
$conf.MandatoryMomentDaysBefore = 30  # Använd för både rapport och påminnelser

# Inställningar specifika för påminnelser (använder rapportens värden om inte konfigurerat)
$conf.MandatoryMomentReminderDaysBefore = 60  # Åsidosätter MandatoryMomentDaysBefore för påminnelser
$conf.MandatoryMomentReminderCc = @("ansvarig@example.se")
$conf.MandatoryMomentReminderSubject = "Dags att förnya dina obligatoriska moment"
$conf.MandatoryMomentReminderIntro = "Hej {FirstName}! Scoutkåren behöver att du gör eller förnyar följande moment."
$conf.MandatoryMomentCourseReminderText = "Trygga möten: gör om kursen i Scouternas utbildningsportal."
$conf.MandatoryMomentCourseReminderLinks = @("Om Trygga möten|https://example.se/trygga-moten")
$conf.MandatoryMomentPoliceCheckReminderText = "Registerutdrag: begär ett nytt utdrag ur belastningsregistret."
$conf.MandatoryMomentPoliceCheckReminderLinks = @("Så gör du|https://example.se/registerutdrag")
$conf.MandatoryMomentReminderFooter = "Hälsningar scoutkåren"
```

`Invoke-SNSMandatoryMomentReportAndReminder` kör både rapporten och påminnelserna
som standard. Den returnerar ett datum när minst en av funktionerna har
hanterats; spara detta gemensamma datum i `MandatoryMomentReportLastSent`.
Påminnelserna och rapporten använder samma kördatum. Om deras frekvenser skiljer
sig loggas en varning och båda följer rapportens frekvens. `-NoReport` eller
`-NoReminder` stänger av respektive del. För en testkörning av påminnelserna kan
`-TestEmailAddress` anges.

```powershell
$lastSent = Get-AutomationVariable -Name 'MandatoryMomentReportLastSent'
$lastSentDate = Invoke-SNSMandatoryMomentReportAndReminder -Configuration $conf -LastSentValue $lastSent
if ($null -ne $lastSentDate)
{
    Set-AutomationVariable -Name 'MandatoryMomentReportLastSent' -Value $lastSentDate.ToString('o')
}
```

Testa först med testadressen: `-TestEmailAddress` skickar alla påminnelser till
den angivna adressen i stället för till medlemmarna, och
`MandatoryMomentReminderCc` används inte. Ett varningsmeddelande loggas.
Lägg till `-NoReport` om rapporten inte ska skickas under testet. Vid upprepade
test anges ett gammalt värde för `-LastSentValue`.

```powershell
Invoke-SNSMandatoryMomentReportAndReminder -Configuration $conf -NoReport `
    -LastSentValue "0001-01-01T00:00:00" -TestEmailAddress "test@example.se"
```

[sammanfattning]: Manual-Körningssammanfattning
[maillist-synk]: ../blob/master/MaillistSynk.ps1
