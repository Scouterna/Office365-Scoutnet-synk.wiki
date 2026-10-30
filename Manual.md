# Manual

## Office 365 användarkonton - synkronisering med Scoutnet

Synkroniserar personer som som är med på e-postlistor från Scoutnet genom att
man anger id-numret för e-postlistan i workbooken. Det går bra att ange
flera e-postlistor med kommatecken. Se exemplen i filen.

Om inget id-nummer för en e-postlista anges så tolkar programmet det som alla
personer i kåren som har en avdelningsroll eller roll på kårnivå och skapar
användarkonton på kårens Office 365 åt dem.

Om ett användarkonto vid nästkommande synkronisering ej matchar någon person
som synkroniseras så inaktiveras konto.
Om personen senare matchas aktiveras kontot igen. Det är bara konton som finns
i säkerhetsgruppen `Scoutnet` i Office 365 som berörs vid en synkronisering.
Användarkonton skapas på formen fornamn.efternamn@domännamn.se

Om det finns personer som har samma namn (för- och efternamn) angivet i Scoutnet
kommer de som skapas som nr2 osv skapas på formen
fornamn.efternamn.x@domännamn.se
där X motsvarar en siffra från 1-5.

Exchange fältet `CustomAttribute1` innehåller Scoutnet ID.
Lägger du till användare manuellt och de ska kunna automatisk komma med i
distributionsgrupper så behöver du fylla i `CustomAttribute1`
med personens Scoutnet ID.

Funktionen för användarsynkronisering heter `Invoke-SNSUppdateOffice365User`.

### Inställningar

I exempelfilen så är det några inställningar att ändra:

- Ändra kårens domän namn på variabeln `$conf.DomainName`.
- Ändra mottagaradress i variabeln `LogEmailToAddress`.
- Ändra licensinställningen i variabeln `LicenseAssignment`.
- Ändra eller ta bort grupp för alla ledare i variabeln
  `$conf.AllUsersGroupName`.
- Ändra standardsignatur i `$conf.SignatureText` och `$conf.SignatureHtml`.
- Ändra rubrik och text på välkomstbrev i `$conf.NewUserEmailSubject` och
  `$conf.NewUserEmailText`.
    Välkomstbrevet skickas till medlemmens primära e-postadress i scouten.
- Ändra rubrik och test på informationsbrev i `$conf.NewUserInfoEmailSubject`
och `$conf.NewUserInfoEmailText`.
    - Informationsbrevet skickas till användarens nya e-postadress.
    Kan t.ex innehålla information om var du kan hitta sharepointsiten.

## Office 365 distributionsgrupper - synkronisering med Scoutnet

Synkronisering av Office 365 distributionsgrupper med e-postlistor i Scoutnet.
Där en distributionsgrupp är kopplad till en e-postlista i Scoutnet.

1. Logga in på office 365 adminkonsollen och skapa de distributions
    listor du vill använda.
    1. Typen ska vara `Distribution list` för att synkroniseringen ska fungera.
        :warning: **Office365 grupper stöds ej**.
    1. Namnet kan vara beskrivande, men skriv ett alias som är kort och bara har
        **ASCII**  tecken i sig.

1. I Scoutnet skapa `Fördefinierade listor` för distributions listorna.
    T.ex. en lista för Spårare som är avsedd för att skicka brev till
    scouternas föräldrar. För att synkroniseringen ska fungera smidigt skapar du
    följande regler på varje lista. Regeln *ledare* hanteras av
    [ledare_synk_option][ledare-option-manual]. Övriga regler styrs av
    [scouter_synk_option][scouter-option-manual].
    - **Ledare:** Regel som matchar ledarna på avdelningen. Döp den till
      *ledare*. Hur adresser synkroniseras styrs av
      [ledare_synk_option][ledare-option-manual].
    - **Assistenter:** Regel som matchar assistenterna på avdelningen.
        Döp den till *assistenter*.
        Hur adresser synkroniseras styrs av
        [scouter_synk_option][scouter-option-manual].
    - **Scouter:** Regel som matchar scouterna på avdelningen. Döp den till
      *scouter*. Hur adresser synkroniseras styrs av
      [scouter_synk_option][scouter-option-manual].

    Regelnamnen behöver inte användas om du bara vill styra med
    [scouter_synk_option][scouter-option-manual].

1. Vill du låta scoutnet kunna styra vilka medlemmar som kommer med på
   en lista så sätt listtypen till
   [statisk_lista][static-list-manual]. Då fungerar scoutnets inkluderande
   och exkluderande regelhantering. Se [statisk_lista][static-list-manual]
   för mer information.

### mailListSettings

I variabel `$conf.MailListSettings` ställ in de Office 365 distributionsgrupper
som ska synkroniseras med Scoutnet.
Namnet måste gå att matcha mot en distributionsgrupp i Office365.

Exempel:

```powershell
$conf.MailListSettings = @{
    "utmanare" = @{ # Namnet på distributions gruppen i office 365.
        "scoutnet_list_id"= "0001"; # Listans Id i Scoutnet.
        "scouter_synk_option" = ""; # Alla adresser i scoutnet.
        "ledare_synk_option" = "@"; # Bara office 365 adresser
        "email_addresses" = "test1@domain.se","test2@domain.se";
        # Lista med e-postadresser.
        "ignore_user" = "12345", "54321"; # Lista med ScoutnetId som ignoreras.
    };
    "aventyrare" = @{ Namnet på distributions gruppen i office 365.
        "scoutnet_list_id"= "0002";
        "scouter_synk_option" = ""; # Alla adresser i scoutnet.
        "ledare_synk_option" = "@"; # Bara office 365 adresser
        "email_addresses" = "";
    };
    "lager" = @{ Namnet på distributions gruppen i office 365.
        "statisk_lista" = "Ja"; # Listat är en statisk Scoutnetlista.
        "scoutnet_list_id"= "0003";
        "ledare_synk_option" = "t"; # Office 365 adresser eller scoutnet adress.
        "scouter_synk_option" = ""; # Används inte för statiska listor
        "email_addresses" = "";
    };
```

#### scouter_synk_option

I fältet `scouter_synk_option` kan du för respektive
distributionsgrupp ange följande:

- "@" Lägg till personens Office365-konto om den har något, annars hoppa över
  personen.
- "t" Lägg till personens Office365-konto om den har något, annars personens
    e-postadress som listad i Scoutnet.
- "-" Lägg endast till personens e-postadress som listad i Scoutnet.
- "&" Lägg till både personens e-postadress som listad i Scoutnet samt
    Office365-konto om den har något.
- Standard för `scouter_synk_option` är "-" Lägg endast till personens
e-postadress som listad i Scoutnet.

Det går också att ställa in i detta fält vilka e-postadressfält från scoutnet
som ska läggas till:

- "p" Lägg till en medlems primära e-postadress
- "f" Lägg till de e-postadresser som är angivet i fälten Anhörig 1,2.
    Alltså vanligtvis föräldrarna.
- "a" Lägg till en medlems alternativ e-postadress.
- Om man inte anger något används fälten primär e-postadress, anhörig 1,
    anhörig 2 och alternativ e-postadress.

#### ledare_synk_option

I fältet `ledare_synk_option` kan du för respektive
distributionsgrupp ange följande:

- "@" Lägg till personens Office365-konto om den har något, annars hoppa över
  personen.
- "t" Lägg till personens Office365-konto om den har något, annars personens
    e-postadress som listad i Scoutnet.
- "-" Lägg endast till personens primära e-postadress som listad i Scoutnet.
- "&" Lägg till både personens primära e-postadress som listad i Scoutnet samt
    Office365-konto om den har något.
- Standard för `ledare_synk_option` är "@" Lägg till personens
    Office365-konto om den har något, annars hoppa över personen.

#### email_addresses

Fältet `email_addresses` används för att lägga till extra e-postadresser
till en distributionsgrupp.
Lägg adresserna kommaseparerade.

Exempel:

```powershell
"email_addresses" = "test1@domain.se","test2@domain.se";
```

#### ignore_user

Fältet `ignore_user` används för att inte lägga till specifika användare
till en distributionsgrupp. Används om en e-postlista i Scoutnet matchar lite
mer än vad du vill ha med.

Lägg ScoutnetId kommaseparerade.

Exempel:

```powershell
"ignore_user" = "12345", "54321";
```

#### statisk_lista

Fältet `statisk_lista` används för att markera att listan är
en statiskt konfigurerad lista i Scoutnet.
Statiska listor i Scoutnet hanteras bara med reglerna ifrån
[ledare_synk_option][ledare-option]

Resultatet är att Scoutnets huvudlista används för att hämta adresserna för
listan.
Dvs inte listorna för de individuella reglerna.
Funktionen kan då även användas för om Scoutnets funktionen med exkluderande
och inkluderande regler används.

Exempel:

```powershell
"statisk_lista" = "Ja";
```

#### source (rollbaserade distributionsgrupper)

Utan `source` hämtas medlemmarna från en maillista i Scoutnet, som beskrivet
ovan. Med `source` kan i stället ledarnas roller i Scoutnet styra gruppen, på
samma sätt som för Microsoft 365-grupper (se
[Microsoft365GroupSettings](#microsoft365groupsettings)):

- `source = "group_roles"` med `roles` - roller på scoutkåren.
- `source = "troop_roles"` med `troops` - roller på en eller flera avdelningar.
  Varje avdelning anges med `name` och/eller `id` samt `roles`.
- `roles = '*'` matchar alla som har någon roll.
- `unit_members = $true` på en avdelning tar även med avdelningens medlemmar
  (medlemmens `unit` i Scoutnet), t.ex. alla scouter plus ledarna. `roles` är
  då valfritt. Medlemmar läggs till med `scouter_synk_option`, ledare med
  `ledare_synk_option`. För Microsoft 365-grupper blir alla bara medlemmar.

Rollbaserade regler använder [ledare_synk_option][ledare-option] för ledare och
`scouter_synk_option` för avdelningens medlemmar (`unit_members`).
`scoutnet_list_id` behövs inte.

#### group_type (skapa distributionsgrupp eller säkerhetsgrupp)

Utan `group_type` måste gruppen redan finnas i Exchange. Med
`"group_type" = "distribution"` skapas en vanlig maillista
(`New-DistributionGroup -Type Distribution`) och med `"group_type" = "security"`
en e-postaktiverad säkerhetsgrupp (`-Type Security`) om den saknas. Det
fungerar för både maillistor och rollbaserade regler. För att en grupp ska
kunna skapas måste `display_name` (visningsnamn), `mail_nickname` (alias) och
`primary_smtp_address` alla vara angivna. Saknas något av dem loggas en varning
och gruppen hoppas över, medan övriga listor synkas som vanligt. Nyckeln för
regeln är normalt gruppens e-postadress, därför behövs `display_name` för ett
läsbart namn. Med
`"allow_external_senders" = $true` kan även externa avsändare mejla gruppen
(`RequireSenderAuthenticationEnabled = $false`). Det sätts bara när gruppen
skapas, inte på befintliga grupper. En befintlig grupp av
annan typ lämnas orörd och ett fel loggas.

```powershell
"sparar-ledare@example.org" = @{
    "source" = "troop_roles";
    "group_type" = "security";
    "display_name" = "Säkerhet Spårarledare";
    "mail_nickname" = "sakerhet-sparar-ledare";
    "primary_smtp_address" = "sparar-ledare@example.org";
    "troops" = @(@{ name = "Spårarna"; roles = "*" });
    "ledare_synk_option" = "@";
};
```

#### add_prefix (ämnesprefix för mejl till listan)

Med `"add_prefix" = $true` skapas en transportregel i Exchange (mail flow rule)
som sätter ett prefix först i ämnet på mejl som skickas till listan, till
exempel `[Krypen] Ämne`. Det fungerar för både maillistor och rollbaserade
regler, och för både nya och befintliga grupper. Utan `add_prefix = $true`
(eller med `$false`) skapas ingen regel.

- `prefix_text` anger prefixet exakt som det ska stå, t.ex. `"[Krypen]"`.
- Utan `prefix_text` används `display_name` inom hakparenteser, t.ex.
  `[Krypen]`. Saknas båda loggas en varning och ingen regel skapas.

Regeln heter `Subject prefix for <e-postadress>`. Adressen hämtas från
`primary_smtp_address`, annars från regelns nyckel om den är en e-postadress,
annars från gruppen i Exchange. Finns regeln redan uppdateras den om prefixet
har ändrats. Regeln tas inte bort om `add_prefix` tas bort eller om gruppen
tas bort.

Regeln matchar listans adress i rubrikerna Till eller Kopia
(`-AnyOfToCCHeader`), som utvärderas innan Exchange delar upp mejlet till
medlemmarna. Mejl där listan bara står i hemlig kopia (Bcc) får därför inget
prefix. Ett ämne som redan innehåller prefixet, till exempel i ett svar, får
inte ett nytt. Har ni redan skapat en egen regel för listan manuellt bör den
tas bort, annars finns två regler för samma lista.

För att kunna skapa regler måste kontot ha behörighet att hantera
transportregler. Rollen Exchange Administrator, som `setupAzure.ps1` ger
Automation-kontot, räcker. Kommandona `Get-TransportRule`, `New-TransportRule`
och `Set-TransportRule` ingår i `$conf.commandNames`.

```powershell
"krypen@example.org" = @{
    "source" = "troop_roles";
    "group_type" = "distribution";
    "display_name" = "Krypen";
    "mail_nickname" = "krypen";
    "primary_smtp_address" = "krypen@example.org";
    "add_prefix" = $true;
    "troops" = @(@{ name = "Krypen"; roles = "*" });
    "ledare_synk_option" = "@";
};
"utmanarledare@example.org" = @{
    "source" = "group_roles";
    "add_prefix" = $true;
    "prefix_text" = "[UL]";
    "roles" = @("Utmanarledare");
    "ledare_synk_option" = "@";
};
```

```powershell
"Styrelsen" = @{
    "source" = "group_roles";
    "roles" = @("Ordförande", "Kassör");
    "ledare_synk_option" = "@";
};
"Ledare Äventyrarna" = @{
    "source" = "troop_roles";
    "troops" = @(@{ name = "Äventyrarna"; id = "10"; roles = "*"; unit_members = $true });
    "scouter_synk_option" = "p";
    "ledare_synk_option" = "t";
};
```

## Microsoft 365-grupper - synkronisering med Scoutnet

Funktionen `Update-SNMicrosoft365Group` skapar och synkroniserar
Microsoft 365-grupper (och valfritt Teams-team) utifrån regler i
`$conf.Microsoft365GroupSettings` i [`MaillistSynk.ps1`][maillist-synk].
Grupperna kan styras av Scoutnets maillistor eller av roller på avdelningar
eller i scoutkåren.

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
- Ägare av gruppen tas aldrig bort, och konton i `keep_members` får alltid vara
  kvar.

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
| `source` | Ja | `mail_list`, `troop_roles` eller `group_roles` |
| `mail_nickname` | Ja | Gruppens alias. Måste vara unikt i Microsoft 365 |
| `description` | Nej | Beskrivning som används när gruppen skapas |
| `group_type` | Nej | `microsoft365` (standard) eller `security` för en säkerhetsgrupp |
| `keep_members` | Nej | Lista med användarnamn (UPN) eller objekt-ID som aldrig tas bort |
| `create_team` | Nej | `$true` för att även göra gruppen till ett Teams-team |
| `team_owners` | Om `create_team` | Lista med användarnamn (UPN) eller objekt-ID som blir ägare |

Alla regler kontrolleras innan något hämtas eller ändras, så en felaktig
konfiguration ger ett fel utan att några grupper har påverkats.

#### source = mail_list

Medlemmar hämtas från en maillista i Scoutnet, på samma sätt som för
[distributionsgrupperna](#maillistsettings).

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

```powershell
'Avdelningsledare Äventyrarna' = @{
    source = 'troop_roles'
    mail_nickname = 'avdelningsledare-aventyrarna'
    description = 'Ledare med avdelningsroller i Äventyrarna'
    troops = @(
        @{
            name = 'Äventyrarna'
            id = '2'
            roles = @('Avdelningsledare', 'Ledare')
        }
    )
}
```

### Exempel: grupp och team för styrelsen

Styrelsen kan skapas utifrån roller på scoutkåren. Utmanarscoutrepresentant
är också en styrelseroll och ska därför vara med.

```powershell
$conf.Microsoft365GroupSettings = @{
    'Styrelsen' = @{
        source = 'group_roles'
        mail_nickname = 'styrelsen'
        description = 'Medlemmar med styrelseroller i scoutkåren'
        roles = @(
            'Ordförande',
            'Vice ordförande',
            'Kassör',
            'Sekreterare',
            'Ledamot',
            'Suppleant',
            'Utmanarscoutrepresentant'
        )
        create_team = $true
        team_owners = @('admin@example.org')
    }
}
```

Gruppen `Styrelsen` skapas första gången synken körs. Anropet görs i
runbooken eller skriptet, och det går att prova med `-WhatIf` först:

```powershell
Update-SNMicrosoft365Group -Configuration $conf -WhatIf
```

### Säkerhetsgrupper

Med `group_type = 'security'` skapas en säkerhetsgrupp i stället för en
Microsoft 365-grupp. Den är inte e-postaktiverad och kan t.ex. användas för att
ge bara ledarna på en avdelning åtkomst till en del av en SharePoint-webbplats.
Alla källor (`mail_list`, `group_roles`, `troop_roles`, `unit_members`) fungerar
som för vanliga grupper. Gruppen skapas om den saknas, nya medlemmar läggs till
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
att medlemmarna synkats. Ett team måste ha en ägare, så `team_owners` krävs.
Ägarna läggs till i gruppen innan teamet skapas. Ett nyskapat team kan ta en
stund att bli tillgängligt, så skapandet görs om några gånger vid behov.

- Pekar regeln ut en grupp som redan är ett team lämnas teamet som det är, och
  medlemmarna synkas som för andra grupper.
- Ägare av gruppen tas aldrig bort, vilket skyddar teamets administratörer.
  Övriga medlemmar som inte matchar regeln, till exempel manuellt tillagda
  gäster, tas bort. Lägg dem i `keep_members` om de ska vara kvar.
- Teams kräver modulen `Microsoft.Graph.Teams` och behörigheten `Team.Create`.
  Behörigheten måste godkännas av en administratör. `setupAzure.ps1` och
  [`updateraAzureOffice365ScoutnetSync.ps1`][updatera-azure-script] lägger till
  den åt den hanterade identiteten i Azure, se [Ny version][new-version-manual].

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
giltighetstiden.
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
`$conf.MandatoryMomentValidityYears`. Lämna mottagarlistan tom för att inte
skicka rapporten. Medlemmar utan födelsedatum kan inte ålderskontrolleras och
tas inte med.

Rapporten skickas en gång per period enligt
`$conf.MandatoryMomentReportFrequency`: `Monthly` (standard, endast den 1:a),
`Weekly` (måndagar) eller `Daily`. För att hålla koll på om rapporten ska göras
igen så behöver info om när senaste körningen sparas. [`MaillistSynk.ps1`][maillist-synk] har
exempel på hur den informationen kan sparas.

[ledare-option-manual]: Manual#ledare_synk_option
[scouter-option-manual]: Manual#scouter_synk_option
[static-list-manual]: Manual#statisk_lista
[updatera-azure-script]: ../blob/master/updateraAzureOffice365ScoutnetSync.ps1
[new-version-manual]: Ny-version
[ledare-option]: #ledare_synk_option
[maillist-synk]: ../blob/master/MaillistSynk.ps1
