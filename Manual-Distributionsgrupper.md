## Office 365 distributionsgrupper - synkronisering med Scoutnet

Synkronisering av Office 365 distributionsgrupper med e-postlistor i Scoutnet.
Där en distributionsgrupp är kopplad till en e-postlista i Scoutnet.

1. Skapa de distributionsgrupper du vill använda. Det kan göras på två sätt:
    - Låt synkroniseringen skapa dem med
      [group_type][group-type-manual]. Då skapas gruppen om den saknas.
    - Skapa dem själv i office 365 adminkonsollen. Typen ska då vara
      `Distribution list` (eller en e-postaktiverad säkerhetsgrupp).
      Namnet kan vara beskrivande, men skriv ett alias som är kort och bara har
      **ASCII**  tecken i sig.

    Vill du ha en Microsoft 365-grupp (eller Teams) i stället, se
    [Microsoft 365-grupper][m365-settings].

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
Nyckeln ska vara distributionsgruppens e-postadress i Office 365.
Adressen måste gå att matcha mot en distributionsgrupp.

Exempel:

```powershell
$conf.MailListSettings = @{
    "utmanare@example.se" = @{ # E-postadressen till distributionsgruppen.
        "scoutnet_list_id"= "0001"; # Listans Id i Scoutnet.
        "scouter_synk_option" = ""; # Alla adresser i scoutnet.
        "ledare_synk_option" = "@"; # Bara office 365 adresser
        "email_addresses" = "test1@domain.se","test2@domain.se";
        # Lista med e-postadresser.
        "ignore_user" = "12345", "54321"; # Lista med ScoutnetId som ignoreras.
    };
    "aventyrare@example.se" = @{ # E-postadressen till distributionsgruppen.
        "scoutnet_list_id"= "0002";
        "scouter_synk_option" = ""; # Alla adresser i scoutnet.
        "ledare_synk_option" = "@"; # Bara office 365 adresser
        "email_addresses" = "";
    };
    "lager@example.se" = @{ # E-postadressen till distributionsgruppen.
        "statisk_lista" = "Ja"; # Listat är en statisk Scoutnetlista.
        "scoutnet_list_id"= "0003";
        "ledare_synk_option" = "t"; # Office 365 adresser eller scoutnet adress.
        "scouter_synk_option" = ""; # Används inte för statiska listor
        "email_addresses" = "";
    };
}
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
[Microsoft365GroupSettings][m365-settings]):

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
kunna skapas måste `display_name` (visningsnamn) och `mail_nickname` (alias)
vara angivna. Är regelns nyckel en e-postadress används den som gruppens
adress. Annars måste även `primary_smtp_address` anges, och det kan också
användas för att avvika från nyckeln. Saknas något av dem loggas en varning
och gruppen hoppas över, medan övriga listor synkas som vanligt. Nyckeln för
regeln är normalt gruppens e-postadress, därför behövs `display_name` för ett
läsbart namn. Med
`"allow_external_senders" = $true` kan även externa avsändare mejla gruppen
(`RequireSenderAuthenticationEnabled = $false`). En befintlig grupp av
annan typ lämnas orörd och ett fel loggas.

```powershell
"sparar-ledare@example.org" = @{
    "source" = "troop_roles";
    "group_type" = "security";
    "display_name" = "Säkerhet Spårarledare";
    "mail_nickname" = "sakerhet-sparar-ledare";
    "troops" = @(@{ name = "Spårarna"; roles = "*" });
    "ledare_synk_option" = "@";
};
```

#### Gruppinställningar (delegater, godkännande och leveranshantering)

Följande inställningar sätts på alla grupper som hanteras av modulen, även
befintliga. Bara värden som skiljer sig ändras.

| Inställning | Standard | Beskrivning |
|---|---|---|
| `allow_external_senders` | `$true` | Tillåt meddelanden från personer både inom och utanför organisationen. Sätt `$false` för att bara tillåta interna avsändare. |
| `send_as` | ingen | Lista med konton, maillistor eller säkerhetsgrupper som får skicka som gruppen (Send As). Behörigheter läggs bara till, aldrig bort. |
| `require_moderation` | oförändrat | `$true`/`$false`: kräv godkännande av moderator för meddelanden till gruppen. |
| `moderators` | oförändrat | Lista med konton, maillistor eller säkerhetsgrupper som modererar gruppen. |
| `bypass_moderation` | oförändrat | Lista med avsändare (konton, maillistor eller säkerhetsgrupper) som inte behöver godkännande. |
| `moderation_notification` | `Never` | Meddela avsändare om meddelandet inte godkänns: `Never`, `Internal` eller `Always`. |
| `member_join_restriction` | `Closed` | Gå med i gruppen: `Closed`, `Open` eller `ApprovalRequired`. |
| `member_depart_restriction` | `Closed` | Lämna gruppen: `Closed` eller `Open`. |

Standardvärdet för medlemskap är `Closed` eftersom listorna normalt bara ska
hanteras via Scoutnet-synkroniseringen. Listorna (`send_as`, `moderators`,
`bypass_moderation`) skrivs över i Exchange när de anges.

```powershell
"styrelsen@example.org" = @{
    "source" = "group_roles";
    "roles" = @(
        'Kårordförande',
        'Vice kårordförande',
        'Kårkassör',
        'Kårsekreterare'
        'Kårstyrelseledamot'
        'Kårstyrelsesuppleant',
        'Utmanarscoutrepresentant'
        'Medlemsregistrerare'
    );
    "send_as" = @("styrelsen@example.org");
    "require_moderation" = $true;
    "moderators" = @("moderator@example.org");
    "bypass_moderation" = @("styrelsen@example.org");
    "allow_external_senders" = $true;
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
$conf.MailListSettings = @{
    # Maillista för avdelningen Krypen, baserat på medlemskap i
    # avdelningen samt ledare med roll på avdelningen.
    "krypen@example.org" = @{
        "source" = "troop_roles";
        "group_type" = "distribution";
        "display_name" = "Krypen";
        "mail_nickname" = "krypen";
        "add_prefix" = $true;  # Kommer sätta prefixet [Krypen]
        "troops" = @(@{ name = "Krypen";  id = "2"; roles = "*"; unit_members = $true });
        "scouter_synk_option" = ""; # Alla adresser i scoutnet.
        "ledare_synk_option" = "@";
    };

    # Maillista för ledare på avdelningen Utmanarna.
    "utmanarledare@example.org" = @{
        "source" = "troop_roles";
        "group_type" = "distribution";
        "display_name" = "Utmanarledare";
        "mail_nickname" = "utmanarledare";
        "add_prefix" = $true;
        "prefix_text" = "[UtmanarLedare]"; # Sätter eget prefix
        "troops" = @(@{ name = "Utmanarna"; id = "10"; roles = "*"; unit_members = $false });
        "ledare_synk_option" = "@";
    };
}
```

### Hur grupperna uppdateras

Alla mottagare i Exchange hämtas en gång i början av synkroniseringen med
`Get-EXORecipient`, och adresser slås sedan upp i ett index i minnet. Kontakter
som skapas under körningen läggs till i indexet direkt, så att senare listor
återanvänder dem.

En distributionsgrupp uppdateras bara om medlemmarna ska ändras. Är de
nuvarande medlemmarna identiska med de önskade adresserna hoppas
`Update-DistributionGroupMember` över och loggen visar
`Members of distribution group <namn> are unchanged. Update skipped.`
Nya grupper och grupper där adresserna inte går att jämföra uppdateras som
vanligt.

Använd gruppens fullständiga e-postadress, till exempel
`ravarna@example.se`, som nyckel i `MailListSettings`. Nyckeln matchas
mot gruppens primära e-postadress, alias, namn eller identitet. En lista som
inte hittas i Exchange loggas som varning. Hittas den inte jämförs inte
medlemmarna och gruppen uppdateras vid varje körning.

### Tidsmätning

Med `$conf.EnableTimingLog = $true` (eller `-EnableTimingLog $true` i
`Set-SNSConfiguration`) loggas hur lång tid synkroniseringen av
distributionsgrupper tar. Som standard är tidsmätningen avstängd.

Loggen innehåller rader som börjar med `Timing:`:

- Tid för varje fas: hämta Scoutnet-listor, hämta distributionsgrupper och
  medlemmar, hämta postlådor, hämta och indexera mottagare, bygga och synka
  adresser samt ta bort oanvända kontakter, och totaltiden.
- Tid per distributionsgrupp.
- Per grupp: antal träffar i mottagarindex och cache, antal uppslag som gick
  direkt mot Exchange, samt antal och tid för `Get-Contact`, `New-MailContact`,
  `Set-Contact` och `Set-MailContact`.

[ledare-option-manual]: #ledare_synk_option
[scouter-option-manual]: #scouter_synk_option
[static-list-manual]: #statisk_lista
[group-type-manual]: #group_type-skapa-distributionsgrupp-eller-säkerhetsgrupp
[ledare-option]: #ledare_synk_option
[m365-settings]: Manual-Microsoft-365-grupper#microsoft365groupsettings
