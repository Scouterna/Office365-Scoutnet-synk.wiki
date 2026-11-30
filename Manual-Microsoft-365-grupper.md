## Microsoft 365-grupper - synkronisering med Scoutnet

Funktionen `Update-SNMicrosoft365Group` skapar och synkroniserar
Microsoft 365-grupper (och valfritt Teams-team) utifrån regler i
`$conf.Microsoft365GroupSettings` i [`MaillistSynk.ps1`][maillist-synk].
Grupperna kan styras av Scoutnets maillistor eller av roller på avdelningar
eller i scoutkåren. Grupper kan också hanteras utan Scoutnet-koppling genom
att ange medlemmarna direkt i `keep_members`.

Generella regler:

- Endast grupper som finns i konfigurationen hanteras. Övriga grupper, och
  grupper som inte är Microsoft 365-grupper, rörs aldrig.
- Saknas gruppen så skapas den automatiskt som en Microsoft 365-grupp.
- Medlemskapet synkas vid varje körning. Ledare som inte längre matchar
  reglerna, till exempel för att kontot stängts eller rollen upphört, tas bort
  ur gruppen.
- En medlem som matchar en regel men saknar Microsoft 365-konto, till exempel
  en ledare som är för ung för ett eget konto, skrivs till loggen och hoppas
  över. Kopplingen mellan Scoutnet och kontot görs via medlemsnumret som
  användarsynkroniseringen sparar i `CustomAttribute1`.
- Ägare av gruppen tas aldrig bort. Medlemmar i `keep_members` läggs till om
  de saknas och tas aldrig bort, även om de inte matchar Scoutnet-regeln.
- Om `source` utelämnas styrs gruppens medlemskap helt av `keep_members`, och
  ingen Scoutnet-data hämtas.
- Andra medlemmar tas bort vid synkningen, utom gruppens ägare.

### Microsoft365GroupSettings

Inställningen är en hashtable där nyckeln är gruppens visningsnamn (exakt, med
skillnad på stora och små bokstäver) och värdet är en regel.

```powershell
$conf.Microsoft365GroupSettings = @{
    'Gruppens visningsnamn' = @{
        source = 'group_roles'
        mail_nickname = 'gruppens-alias'
    }
}
```

Fält som gäller alla regler:

| Fält | Krävs | Beskrivning |
| --- | --- | --- |
| `source` | I vanliga fall | `mail_list`, `troop_roles` eller `group_roles`. Kan utelämnas när `keep_members` används för att styra gruppen utan Scoutnet |
| `mail_nickname` | Ja | Gruppens alias. Måste vara unikt i Microsoft 365 |
| `description` | Nej | Beskrivning som används när gruppen skapas |
| `group_type` | Nej | `microsoft365` (standard) eller `security` för en säkerhetsgrupp |
| `keep_members` | Nej, men krävs om `source` utelämnas | Lista med användarnamn (UPN) eller objekt-ID. Medlemmarna läggs till om de saknas och tas aldrig bort |
| `create_team` | Nej | `$true` för att även göra gruppen till ett Teams-team |
| `team_owners` | Om `create_team` | Lista med användarnamn (UPN) eller objekt-ID som blir ägare |
| `team_owners_role` | Nej | Rollnamn för att lägga till ytterligare ägare från medlemmar som matchar dessa roller. Om inga medlemmar matchar används `team_owners` enbart |

Alla regler kontrolleras innan något hämtas eller ändras, så en felaktig
konfiguration ger ett fel utan att några grupper har påverkats.

För en grupp utan direkt Scoutnet-koppling utelämnas `source`; ange i stället
alla medlemmar som ska finnas i gruppen i `keep_members`. Användarnas UPN eller
Microsoft 365-objekt-ID kan anges:

```powershell
'Extern arbetsgrupp' = @{
    mail_nickname = 'extern-arbetsgrupp'
    keep_members = @('person@example.org', 'Microsoft-365-objekt-ID')
}
```

I detta läge hämtas ingen Scoutnet-information. Gruppen skapas om den saknas,
och vid varje körning läggs saknade `keep_members` till. Medlemmar som inte
finns i listan tas bort, förutom gruppens ägare.

#### source = mail_list

Medlemmar hämtas från en maillista i Scoutnet, på samma sätt som för
[distributionsgrupperna][maillist-settings].

| Fält | Krävs | Beskrivning |
| --- | --- | --- |
| `scoutnet_list_id` | Ja | Listans ID i Scoutnet |
| `member_type` | Nej | `ledare` (standard), `scouter` eller `both` |
| `statisk_lista` | Nej | Sätts för statiska listor, se [statisk_lista][static-list-manual] |

```powershell
'Ledare i utmanarna' = @{
    source = 'mail_list'
    mail_nickname = 'ledare-utmanarna'
    description = 'Ledare från Scoutnets maillista'
    scoutnet_list_id = '0001'
    member_type = 'ledare'
}
```

#### source = group_roles

Medlemmar är de som har någon av de angivna rollerna på scoutkåren.
Rollnamnen anges exakt som de heter i Scoutnet, och det räcker med en träff.

```powershell
'Kårledning' = @{
    source = 'group_roles'
    mail_nickname = 'karledning'
    description = 'Ledare med roller på scoutkåren'
    roles = @('Kårledare')
}
```

#### source = troop_roles

Medlemmar är de som har någon av de angivna rollerna på en eller flera
avdelningar. Fältet `troops` är en lista med avdelningsregler, och varje regel
har `roles` samt `name` och/eller `id`. Avdelningens namn matchas först. Om
namnet inte matchar, till exempel för att avdelningen bytt namn, används
avdelningens ID som reserv. Ange därför gärna båda. Avdelningens ID och namn
finns i Scoutnets medlemslista, och en grupp kan innehålla flera avdelningar.

Med `roles = '*'` räcker det att medlemmen har någon roll alls på avdelningen,
oavsett vad rollen heter. Det fungerar också för kårrollsregler
(`group_roles`), där det betyder någon roll på scoutkåren. Medlemmar utan någon
roll på avdelningen tas inte med.

```powershell
'Alla ledare Äventyrarna' = @{
    source = 'troop_roles'
    mail_nickname = 'alla-ledare-aventyrarna'
    description = 'Alla med någon roll på Äventyrarna'
    troops = @(
        @{ name = 'Äventyrarna'; id = '2'; roles = '*' }
    )
}
```

Enbart Avdelningsledare och Avdelningsadministratör.

```powershell
'Avdelningsledare Äventyrarna' = @{
    source = 'troop_roles'
    mail_nickname = 'avdelningsledare-aventyrarna'
    description = 'Ledare med avdelningsroller i Äventyrarna'
    troops = @(
        @{
            name = 'Äventyrarna'
            id = '2'
            roles = @(
                'Avdelningsledare',
                'Avdelningsadministratör'
            )
        }
    )
}
```

### Exempel: grupp och team för styrelsen och en avdelning

Två kompletta exempel för teams.

Styrelsen kan skapas utifrån roller på scoutkåren.
Följande exempel inkluderar vanliga styrelseroller.

Teamsgrupp för alla med en roll på Äventyrarna (grupp id 2) kommer
med i teams gruppen teams-ledare-aventyrarna.

```powershell
$conf.Microsoft365GroupSettings = @{
    'Styrelsen' = @{
        source = 'group_roles'
        mail_nickname = 'styrelsen'
        description = 'Medlemmar med styrelseroller i scoutkåren'
        roles = @(
            'Kårordförande',
            'Vice kårordförande',
            'Kårkassör',
            'Kårsekreterare'
            'Kårstyrelseledamot'
            'Kårstyrelsesuppleant',
            'Utmanarscoutrepresentant'
            'Medlemsregistrerare'
        )
        create_team = $true
        team_owners = @('admin@example.org')
    }
    'Teams ledare Äventyrarna' = @{
        source = 'troop_roles'
        mail_nickname = 'teams-ledare-aventyrarna'
        description = 'Alla med någon roll på Äventyrarna'
        troops = @(
            @{ name = 'Äventyrarna'; id = '2'; roles = '*' }
        )
        create_team = $true
        team_owners = @('admin@example.org')
    }
}
```

Grupperna skapas första gången synken körs. Anropet görs i
runbooken eller skriptet, och det går att prova med `-WhatIf` först:

```powershell
Update-SNMicrosoft365Group -Configuration $conf -WhatIf
```

### Säkerhetsgrupper

Med `group_type = 'security'` skapas en säkerhetsgrupp i stället för en
Microsoft 365-grupp. Den är inte e-postaktiverad och kan t.ex. användas för att
ge bara ledarna på en avdelning åtkomst till en del av en SharePoint-webbplats.
Alla källor (`mail_list`, `group_roles` och `troop_roles`) fungerar som för
vanliga grupper, och i en avdelningsregel kan `unit_members = $true` anges.
Gruppen skapas om den saknas, nya medlemmar läggs till
och de som inte längre matchar i Scoutnet tas bort vid nästa synkning. Bara
personer med Office 365-konto kan vara med. Säkerhetsgrupper kan inte bli
Teams-team, och en befintlig grupp med samma namn som inte är en vanlig
säkerhetsgrupp lämnas orörd med ett felmeddelande.

```powershell
'Säkerhet Spårarledare' = @{
    source = 'troop_roles'
    group_type = 'security'
    mail_nickname = 'sakerhet-sparar-ledare'
    troops = @(@{ name = 'Spårarna'; roles = '*' })
}
```

### Teams

Med `create_team = $true` görs gruppen även till ett Microsoft Teams-team efter
att medlemmarna synkats. Ett team måste ha en ägare,
så `team_owners` krävs när `create_team` används.
Med `team_owners_role` kan dessutom ytterligare ägare läggas till automatiskt
utifrån medlemmarnas roller i Scoutnet (för `troop_roles` eller `group_roles`).
Om inga medlemmar matchar `team_owners_role` används enbart de uttryckligen
angivna i `team_owners`.
Ägarna läggs till i gruppen innan teamet skapas. Ett nyskapat team kan ta en
stund att bli tillgängligt, så skapandet görs om några gånger vid behov.

När en medlem läggs till i Azure Automation använder synken Automation-kontots
systemtilldelade hanterade identitet. Teams kan därför visa ett meddelande som
`Scoutnet-sync added you to "It-Gruppen" team`. Namnet i meddelandet är
identitetens namn och är normalt samma som Automation-kontots namn. Det är
alltså inte teamets namn eller ett separat namn som anges i
`Microsoft365GroupSettings`. Om synken i stället körs interaktivt på en dator
visar Teams namnet på det inloggade kontot.

- Pekar regeln ut en grupp som redan är ett team lämnas teamet som det är, och
  medlemmarna synkas som för andra grupper.
- Ägare av gruppen tas aldrig bort, vilket skyddar teamets administratörer.
  Övriga medlemmar som inte matchar regeln, till exempel manuellt tillagda
  gäster, tas bort. Lägg dem i `keep_members` om de ska vara kvar.
- Teams kräver modulen `Microsoft.Graph.Teams` och behörigheten `Team.Create`.
  Behörigheten måste godkännas av en administratör. `setupAzure.ps1` och
  [`updateraAzureOffice365ScoutnetSync.ps1`][updatera-azure-script] lägger till
  den åt den hanterade identiteten i Azure, se [Ny version][new-version-manual].

[static-list-manual]: Manual-Distributionsgrupper#statisk_lista
[maillist-settings]: Manual-Distributionsgrupper#maillistsettings
[updatera-azure-script]: ../blob/master/updateraAzureOffice365ScoutnetSync.ps1
[new-version-manual]: Ny-version
[maillist-synk]: ../blob/master/MaillistSynk.ps1

### Visa tillgängliga rollnamn

`ConvertTo-SNSRoleHtml` använder medlemslistan från Scoutnets
`api/group/memberlist`, som hämtas och cachas via konfigurationen, och skapar
HTML-tabeller med rollnamn och användare. För `troop_roles` visas även
avdelningen. Fragmentet kan infogas i en e-postmall:

```powershell
$roleHtml = ConvertTo-SNSRoleHtml -Configuration $conf
$emailBody = "<html><body><h2>Tillgängliga roller</h2>$roleHtml</body></html>"
```

Rollnamnen i HTML-koden kodas så att specialtecken inte tolkas som HTML.
Tabellerna visar en roll per rad. Användarnamnen listas i samma cell med radbrytningar.
Raderna har växlande ljus bakgrundsfärg, mörkblå rubriker och ramar runt cellerna.
Rubrikerna är `Roller på scoutkårsnivå` och `Roller på avdelningsnivå`.
Den första tabellen sorteras på rollnamn; den andra sorteras först på avdelning och sedan på rollnamn.
