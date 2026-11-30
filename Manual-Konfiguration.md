## Konfiguration och inloggning

Inställningarna för synkroniseringen samlas i ett konfigurationsobjekt som
skapas med `New-SNSConfiguration`. Exemplet [`MaillistSynk.ps1`][maillist-synk]
visar hur det används.

### New-SNSConfiguration

Skapar konfigurationen och sparar den i modulen. Parametern `-LicenseAssignment`
är obligatorisk. Övriga parametrar behåller sitt standardvärde om de utelämnas.
Inställningarna kan anges som parametrar eller ändras på det returnerade
objektet.

```powershell
$conf = New-SNSConfiguration -LicenseAssignment $LicenseAssignment `
    -UserSyncMailListId '1234'
$conf.DomainName = 'scoutkaren.se'
$conf.EnableTimingLog = $true
# Valfritt: visa Scoutnet-smeknamn i användarnas visningsnamn.
$conf.IncludeNicknameInDisplayName = $true
```

Följande inställningar kan även anges som parametrar till
`New-SNSConfiguration`: `CredentialMemberlist`, `CredentialCustomlists`,
`MailListSettings`, `Microsoft365GroupSettings`, `SharedMailboxSettings`,
`DomainName`,
`LicenseAssignment`, `UserSyncMailListId`, `IncludeNicknameInDisplayName`,
`LogFilePath`, `JsonFileDirectory`, `SaveJsonFiles`, `EnableTimingLog`,
`AllUsersGroupName`, `SignatureText`, `SignatureHtml`, `NewUserEmailSubject`,
`NewUserEmailText`, `NewUserEmailContentType`, `NewUserInfoEmailSubject`,
`NewUserInfoEmailText`, `NewUserInfoEmailContentType` och
`DisabledAccountsAutoReplyText`.
Övriga inställningar i tabellen nedan ändras på objektet efter att det skapats.

### Inställningar

| Inställning | Standard | Beskrivning |
| --- | --- | --- |
| `DomainName` | | Kårens domän för Office 365-adresser. |
| `LicenseAssignment` | | Licensinställningar för nya konton. Krävs. |
| `UserSyncMailListId` | | Id för e-postlistan som användarkonton synkas mot. Se [användarkonton][anvandarkonton]. |
| `CredentialMemberlist` | | Uppgifter för `api/group/memberlist` i Scoutnet. |
| `CredentialCustomlists` | | Uppgifter för `api/group/customlists` i Scoutnet. |
| `MailListSettings` | | Regler för [distributionsgrupper][distributionsgrupper]. |
| `Microsoft365GroupSettings` | | Regler för [Microsoft 365-grupper][m365-grupper]. |
| `SharedMailboxSettings` | | Regler för [delade mailboxar][delade-mailboxar]. |
| `EnableTimingLog` | `$false` | Loggar tidsåtgång för distributionsgruppernas synkronisering. |
| `IncludeNicknameInDisplayName` | `$false` | Visar Scoutnet-smeknamn inom parentes mellan för- och efternamn i Office 365. |
| `LogFilePath` | `scoutnetSync.log` | Sökväg till loggfilen. |
| `SaveJsonFiles` | `$false` | Sparar nerladdad JSON från Scoutnet, se [Anonymisera nedladdade JSON-filer][anonymisera]. |
| `JsonFileDirectory` | `ScoutnetJson` | Katalog för de sparade JSON-filerna. |
| `AllUsersGroupName` | | Distributionsgrupp som alla nya konton läggs i. Gruppen måste finnas. |
| `SyncGroupName` | `scoutnet` | Säkerhetsgrupp för konton som hanteras av synkroniseringen. |
| `SyncGroupDisabledUsersName` | `scoutnetDisabledUsers` | Säkerhetsgrupp för avaktiverade konton. |
| `SyncGroupDescription` | | Beskrivning som sätts när gruppen `SyncGroupName` skapas. |
| `SyncGroupDisabledUsersDescription` | | Beskrivning som sätts när gruppen `SyncGroupDisabledUsersName` skapas. |
| `PreferredLanguage` | `sv-SE` | Språk för nya konton. |
| `UsageLocation` | `SE` | Användningsplats för nya konton. |
| `WaitMailboxCreationMaxTime` | `1200` | Högsta tid i sekunder att vänta på att en ny brevlåda skapas. |
| `WaitMailboxCreationPollTime` | `30` | Sekunder mellan kontrollerna av den nya brevlådan. |
| `EmailFromAddress` | | Avsändaradress för alla mejl. Kontot som loggar in måste få skicka som adressen. |
| `SignatureText`, `SignatureHtml` | | Standardsignatur för nya användare. Fungerar inte automatiskt i OWA om Outlook roaming signatures är aktiverat i organisationen, se [Microsofts dokumentation][mailboxmessageconfiguration]. |
| `NewUserEmailSubject`, `NewUserEmailText`, `NewUserEmailContentType` | `Text` | Välkomstbrev till medlemmens primära e-postadress. Innehållstyp är `Text` eller `Html`. |
| `NewUserInfoEmailSubject`, `NewUserInfoEmailText`, `NewUserInfoEmailContentType` | `Text` | Informationsbrev till användarens nya adress. |
| `DisabledAccountsAutoReplyText` | | Autosvar för avaktiverade konton. Html stöds. |
| `MandatoryMomentReportRecipients` | tom | Microsoft 365-användarkonton som får [rapporten över obligatoriska moment][moment]. Adresser valideras mot klientens postlådor. |
| `MandatoryMomentReportRecipientsRole` | tom | Scoutnet-roller vars medlemmar också får rapporten till sin primära SMTP-adress i Microsoft 365. |
| `MandatoryMomentReportFrequency` | `Monthly` | `Monthly`, `Weekly` eller `Daily`. |
| `MandatoryMomentMinimumAge` | `15` | Åldersgräns för rapporten. |
| `MandatoryMomentValidityYears` | `3` | Giltighetstid i år. |
| `MandatoryMomentCourseDescription`, `MandatoryMomentPoliceCheckDescription` | | Beskrivningar i rapporten. |
| `MandatoryMomentExcludedRoles` | tom | Roller som inte ensamma ger en plats i rapporten. |
| `MandatoryMomentCourseExemptMembers`, `MandatoryMomentPoliceCheckExemptMembers` | tom | Medlemsnummer som undantas för Trygga möten respektive Registerutdrag. |
| `MandatoryMomentReminderFrequency` | tom | `Monthly`, `Weekly` eller `Daily`. Tom betyder `MandatoryMomentReportFrequency`. |
| `MandatoryMomentReminderMinimumAge`, `MandatoryMomentReminderValidityYears` | `0` | Egen åldersgräns och giltighetstid för påminnelserna. `0` betyder rapportens värden. |
| `MandatoryMomentReminderExcludedRoles` | tom | Egna undantagna roller för påminnelserna. Tom betyder `MandatoryMomentExcludedRoles`. |
| `MandatoryMomentReminderDaysBefore` | `30` | Dagar innan giltighetstiden går ut som påminnelsen börjar skickas. |
| `MandatoryMomentReminderCc` | tom | Adresser som får kopia på påminnelserna. |
| `MandatoryMomentReminderSubject`, `MandatoryMomentReminderHeading`, `MandatoryMomentReminderIntro`, `MandatoryMomentReminderFooter` | | Ämne, rubrik, inledning och avslutning i påminnelsen. |
| `MandatoryMomentCourseReminderText`, `MandatoryMomentCourseReminderLinks` | | Text och länkar för Trygga möten i påminnelsen. |
| `MandatoryMomentPoliceCheckReminderText`, `MandatoryMomentPoliceCheckReminderLinks` | | Text och länkar för Registerutdrag i påminnelsen. |

`ApiGroupMemberlistCache` används internt av modulen för att inte hämta samma
medlemslista flera gånger och ska inte ändras.

### Set-SNSConfiguration

Byter ut konfigurationen som modulen har sparad mot en annan, till exempel en
som skapats på annat sätt. Stöder `-WhatIf` och `-Confirm`.

```powershell
Set-SNSConfiguration -Configuration $conf
```

### Connect-SnSOffice365

Loggar in mot Microsoft Graph och Exchange Online. Kör den en gång innan
synkroniseringsfunktionerna. Exchange Online ansluts bara med de kommandon som
modulen behöver.

| Parameter | Beskrivning |
| --- | --- |
| `-Configuration` | Konfigurationen som ska användas. Kan utelämnas om en konfiguration redan angetts i sessionen. |
| `-ManagedIdentity` | Loggar in med den hanterade identiteten för Azure Automation-kontot. Används i en runbook. |

- Utan `-ManagedIdentity` används inloggning med enhetskod för båda
  tjänsterna. Följ instruktionen i konsolen och logga in med ett konto som får
  göra ändringarna.
- Med `-ManagedIdentity` behöver identiteten Graph-behörigheterna,
  `Exchange.ManageAsApp` och rollen Exchange Administrator. De läggs till av
  [`setupAzure.ps1`][setup-azure-script].
- Funktionen avbryter med ett fel om ingen konfiguration finns eller om
  inloggningen misslyckas.

```powershell
# I en runbook
Connect-SnSOffice365 -ManagedIdentity -Configuration $conf -ErrorAction Stop

# På en dator
Connect-SnSOffice365 -Configuration $conf
```

### Disconnect-SnSOffice365

Loggar ut från Exchange Online och Microsoft Graph. Kör den när synkroniseringen
är klar. Misslyckas utloggningen från Exchange Online loggas felet. Misslyckas
utloggningen från Microsoft Graph loggas felet och funktionen avbryter med ett
fel.

```powershell
Disconnect-SnSOffice365
```

[maillist-synk]: ../blob/master/MaillistSynk.ps1
[setup-azure-script]: ../blob/master/setupAzure.ps1
[anvandarkonton]: Manual-Användarkonton
[distributionsgrupper]: Manual-Distributionsgrupper
[m365-grupper]: Manual-Microsoft-365-grupper
[delade-mailboxar]: Manual-Delade-mailboxar
[moment]: Manual-Obligatoriska-moment
[moment-paminnelser]: Manual-Obligatoriska-moment#påminnelser-till-ledare
[anonymisera]: Anonymisera-nedladdade-JSON-filer
[mailboxmessageconfiguration]: https://learn.microsoft.com/en-us/powershell/module/exchangepowershell/set-mailboxmessageconfiguration?view=exchange-ps
