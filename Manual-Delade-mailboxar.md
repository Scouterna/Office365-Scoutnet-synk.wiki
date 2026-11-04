## Delade mailboxar - synkronisering med Scoutnet

Funktionen `Update-SNSharedMailbox` skapar och synkroniserar delade mailboxar
i Exchange Online utifrån regler i `$conf.SharedMailboxSettings` i
[`MaillistSynk.ps1`][maillist-synk]. Vem som får använda mailboxen styrs av
Scoutnets maillistor eller av roller på avdelningar eller i scoutkåren, på
samma sätt som för [Microsoft 365-grupper][m365-grupper].

En delad mailbox passar när många behöver läsa och svara på samma
e-postadress, till exempel `kassor@example.se`. Den behöver ingen licens.

Generella regler:

- Endast mailboxar som finns i konfigurationen hanteras. Övriga mailboxar rörs
  aldrig, och en mailbox tas aldrig bort av synken.
- Saknas mailboxen skapas den som en delad mailbox. Mailboxen identifieras via
  `mail_nickname` (aliaset). Finns aliaset men tillhör en mailbox som inte är
  delad, eller finns flera träffar, ges ett fel och inget ändras.
- Rättigheterna synkas vid varje körning. Personer som inte längre matchar
  reglerna får sina rättigheter borttagna.
- En medlem som matchar en regel men saknar Microsoft 365-konto med mailbox
  skrivs till loggen och hoppas över. Kopplingen mellan Scoutnet och kontot
  görs via medlemsnumret som användarsynkroniseringen sparar i
  `CustomAttribute1`.
- Endast rättigheter för användare med Microsoft 365-konto tas bort. Grupper,
  `NT AUTHORITY\SELF` och okända poster lämnas orörda. Användare i
  `keep_members` behåller sina rättigheter även om de inte matchar reglerna.

### SharedMailboxSettings

Inställningen är en hashtable där nyckeln är mailboxens visningsnamn (exakt,
med skillnad på stora och små bokstäver) och värdet är en regel.

```powershell
$conf.SharedMailboxSettings = @{
    'Kassören' = @{
        source = 'group_roles'
        mail_nickname = 'kassor'
        roles = @('Kassör')
    }
}
```

Fält som gäller alla regler:

| Fält | Krävs | Beskrivning |
| --- | --- | --- |
| `source` | Ja | `mail_list`, `troop_roles` eller `group_roles` |
| `mail_nickname` | Ja | Mailboxens alias. Tillåtna tecken är bokstäver, siffror, `.`, `_` och `-`. Måste vara unikt bland reglerna |
| `email_address` | Nej | Mailboxens adress. Standard är `mail_nickname@DomainName`, så antingen `email_address` eller `DomainName` måste finnas |
| `full_access` | Nej | `$true` (standard) hanterar Full Access (läsa och skicka) |
| `send_as` | Nej | `$true` (standard) hanterar Skicka som (Send As) |
| `auto_mapping` | Nej | `$true` (standard) gör att mailboxen visas automatiskt i Outlook |
| `hidden_from_address_list` | Nej | `$true` eller `$false` för att dölja eller visa i adresslistor. Utelämnat ändras inte |
| `copy_sent_items` | Nej | `$true` eller `$false` för att spara skickade meddelanden i den delade mailboxen. Utelämnat ändras inte |
| `keep_members` | Nej | Lista med användarnamn (UPN) eller objekt-ID som aldrig får rättigheter borttagna |

Fälten för respektive källa (`scoutnet_list_id`, `member_type`, `roles`,
`troops` med flera) är samma som i [Microsoft 365-grupper][m365-grupper].

- `full_access = $false` eller `send_as = $false` betyder att den rättigheten
  inte hanteras alls, varken läggs till eller tas bort. Båda kan inte vara
  `$false`.
- Alla regler kontrolleras innan något hämtas eller ändras, så en felaktig
  konfiguration ger ett fel utan att några mailboxar har påverkats.
- Skicka för (Send on behalf) hanteras inte.

### Exempel

```powershell
$conf.DomainName = 'example.se'
$conf.SharedMailboxSettings = @{
    'Kassören' = @{
        source = 'group_roles'
        mail_nickname = 'kassor'
        roles = @('Kassör')
        copy_sent_items = $true
    }
    'Info Spårarna' = @{
        source = 'troop_roles'
        mail_nickname = 'info-sparar'
        troops = @(@{ name = 'Spårarna'; roles = '*' })
        send_as = $false
        keep_members = @('admin@example.se')
    }
    'Kontakt' = @{
        source = 'mail_list'
        mail_nickname = 'kontakt'
        scoutnet_list_id = '0001'
        member_type = 'ledare'
        hidden_from_address_list = $true
    }
}
```

Anropet görs i runbooken eller skriptet (det finns redan i
`MaillistSynk.ps1` och `MaillistSynk_local.ps1`), och går att prova med
`-WhatIf` först:

```powershell
Update-SNSharedMailbox -Configuration $conf -WhatIf
```

### Tid innan ändringar syns

Nya rättigheter slår inte igenom direkt. Full Access kan ta upp till ca 60
minuter att synas i Outlook, och Skicka som upp till ca 15 minuter. En
nyskapad mailbox kan dessutom behöva en stund innan den går att ändra, så
synken försöker några gånger.

### Behörigheter

Rollen Exchange Administrator, som `setupAzure.ps1` redan ger den hanterade
identiteten, räcker. Inga nya Graph-behörigheter behövs. Följande
Exchange-kommandon används och är tillagda i listan `commandNames` vid
anslutningen: `New-Mailbox`, `Set-Mailbox`, `Get-MailboxPermission`,
`Add-MailboxPermission`, `Remove-MailboxPermission`,
`Get-RecipientPermission`, `Add-RecipientPermission` och
`Remove-RecipientPermission`.

[m365-grupper]: Manual-Microsoft-365-grupper
[maillist-synk]: ../blob/master/MaillistSynk.ps1
