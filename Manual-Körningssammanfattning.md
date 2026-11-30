## Sammanfattning av körningen

Funktionen `Get-SNSRunSummary` läser loggfilen och ger en kort sammanfattning av
körningen. Den är tänkt att läggas först i mailet med loggen, så att man direkt
ser om körningen gick bra utan att läsa hela loggen.

### Användning

Anropa funktionen efter sista synkroniseringssteget och före utskicket av
loggmailet. Exempelskripten [`MaillistSynk.ps1`][maillist-synk] och
`MaillistSynk_local.ps1` gör så här:

```powershell
$bodyData = (Get-SNSRunSummary -Configuration $conf) + [Environment]::NewLine +
    (Get-Content -Path $conf.LogFilePath -Raw -Encoding UTF8 -ErrorAction "Continue")
```

Har du ett eget körskript lägger du till samma anrop där loggen läses in.

### Innehåll

- **Status** - `OK`, `VARNINGAR` eller `FEL`, samt start, slut och körtid.
- **Distributionsgrupper** - behandlade, oförändrade (hoppades över) och
  skapade grupper, skapade och borttagna kontakter samt medlemmar i listor.
  Om Scoutnet inte hade ändrats sedan förra körningen står det i stället att
  inga grupper uppdaterades.
- **Användarkonton** - hur många konton som skulle skapas, aktiveras och
  inaktiveras, samt hur många som skapades, uppdaterades, inaktiverades och
  aktiverades.
- **Microsoft 365-grupper** - oförändrade grupper och skapade Teams-team.
- **Delade mailboxar** - skapade och oförändrade mailboxar samt antal
  rättigheter som lagts till och tagits bort.
- **Rapport över obligatoriska moment** - om rapporten skickades.
- **Påminnelser om obligatoriska moment** - antal skickade påminnelser. Raden
  visas bara när påminnelserna har körts.
- **Fel och varningar** - alla listas. Lika meddelanden slås ihop och visas
  med antal, till exempel `(x5)`.

Efter sammanfattningen följer hela loggen.

### Parametrar

| Parameter           | Beskrivning                                                                     |
| ------------------- | ------------------------------------------------------------------------------- |
| `-Configuration`    | Konfigurationen. Loggfilen tas från `LogFilePath`. Utan värde används modulens aktuella konfiguration. |
| `-LogFilePath`      | Sökväg till en loggfil att sammanfatta. Går före sökvägen i konfigurationen.   |
| `-MaxListedMessages`| Högsta antal olika fel och olika varningar som listas. Resten räknas. Standard 20. |

Saknas loggfilen eller är den tom returneras en kort text om det i stället för
ett fel, så att loggmailet ändå kan skickas.

### Att tänka på

Sammanfattningen bygger på texterna i loggen. Loggar du till en fil som inte
skrivs av modulen, eller har ändrat loggtexterna, kan siffrorna bli noll.
Status, fel och varningar fungerar alltid.

[maillist-synk]: ../blob/master/MaillistSynk.ps1

### Skapa HTML-innehåll för körningsloggen

`New-SNSLogEmailBodyParameter` skapar hela hashtabellen som skickas till
`Send-MgUserMail -BodyParameter`. Sammanfattningen kan placeras först och
loggrader med `WARNING:` respektive `ERROR:` markeras med gul respektive röd
bakgrund som standard. Färgerna kan anges som CSS-färgnamn eller hexvärden.

```powershell
$params = New-SNSLogEmailBodyParameter -Configuration $conf `
    -Subject $LogEmailSubject -ToRecipients $LogEmailToAddress -IncludeRunSummary

# Anpassa innehållet eller andra värden innan utskick.
$params.Message.Body.Content = $params.Message.Body.Content.Replace('text att ändra', 'ny text')
Send-MgUserMail -UserId $LogEmailFromAddress -BodyParameter $params
```

Utan `-IncludeRunSummary` innehåller mejlet ingen sammanfattning. Använd
`-IncludeScoutnetRoles` för att lägga rolltabeller från `ConvertTo-SNSRoleHtml`
efter loggen. Färger kan till exempel ändras med
`-WarningColor '#FFF2CC' -ErrorColor '#F4CCCC'`.
