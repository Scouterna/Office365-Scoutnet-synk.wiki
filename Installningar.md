# Inställningar

## Generella inställningar

I non-profit-portalen aktiverar du scoutkårens
`Microsoft Azure Sponsorship Subscription`
<https://nonprofit.microsoft.com/offers/azure> och logga in på Azure online med
en användare som är "domänadmin".

För att skapa en resursgrupp och ett `Azure Automation Account` finns skriptet
setupAzure.ps1. Det skapar kontot, en Runtime Environment för PowerShell 7.6
och de moduler som behövs för synkroniseringen, men inte själva runbooken.

[setupAzure.ps1](https://github.com/Scouterna/Office365-Scoutnet-synk/blob/master/setupAzure.ps1)

När du skapar runbooken, välj Runtime Environment
`PowerShell-7.6-Office365-Scoutnet-synk`.

Skriptet frågar även efter Scoutnet-API-nycklarna och skapar `Credential Asset`
med de namn som visas i exemplet.

Skriptet ska köras på en PC med Windows PowerShell 7.6. När det loggar in mot
Azure ska du välja en användare som är "domänadmin".
Kontonamn, resursgrupp och Azure-region kan anges som parametrar. Om de
utelämnas används `Scoutnet-sync` för konto och resursgrupp samt
`swedencentral` som region:

```powershell
.\setupAzure.ps1 `
    -accountName 'Scoutnet-sync' `
    -rgName 'Scoutnet-sync' `
    -location 'swedencentral'
```

Innan skriptet körs behöver Az- och Graph-modulerna installeras:

```powershell
Install-Module -Name Az.Accounts, Az.Resources, Az.Automation `
    -Repository PSGallery -Scope CurrentUser
Install-Module -Name Microsoft.Graph -Repository PSGallery -Scope CurrentUser
```

Skriptet använder Azure Automation REST API via `Invoke-AzRestMethod` för att
skapa Runtime Environment och installera dess paket. Graph-modulerna,
`ExchangeOnlineManagement` och `Office365-Scoutnet-synk` läggs i miljön.
Standardpaketen anges uttryckligen till Az `15.1.0` och Azure CLI `2.77.0`.

När skriptet är klart kan instruktionerna i
[Synkronisera grupper](#synkronisera-grupper) användas för att sätta upp
synkronisering.

Att skapa och sätta upp kontot manuellt går till ungefär så här:

1. Skapa ett `Azure Automation Account` och koppla det till
    "Microsoft AzureSponsorship Subscription".
    1. Bra namn är `Scoutnet-synk` på kontot och resursgruppen.
    1. Välj `Sweden Central` som Location.

1. Lägg till `Office365-Scoutnet-synk` som en modul.
   1. Öppna paketet i PowerShell Gallery:
      <https://www.powershellgallery.com/packages/Office365-Scoutnet-synk>
   1. Välj Azure Automation och tryck på "Deploy to Azure Automation"
      Modulen kommer nu installeras på Azure Automation.

1. I Scoutnet aktivera APIet under Webbkoppling (API-nycklar och endpoints).
    Modulen behöver ha tillgång till:
    - *Get a detailed csv/xls/json list of all members*. (api/group/memberlist)
    - *Get a csv/xls/json list of members, based on mailing lists you have
      set up*.
        (api/group/customlists)

1. I samma Azure Automation Account som runbooken skapar du `Credential Asset`
   för varje API-nyckel.
    Användarnamnet är Kår-ID för webbtjänster som står på sidan Webbkoppling.
    Lösenordet är API-nyckeln.
    1. Credential Asset: `ScoutnetApiCustomLists`, API-nyckel för
       api/group/customlists
    1. Credential Asset: `ScoutnetApiGroupMemberList`, API-nyckel för
       api/group/memberlist

## Synkronisera grupper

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
    [ledare_synk_option](Manual#ledare_synk_option). Övriga regler styrs av
    [scouter_synk_option](Manual#scouter_synk_option).
    - **Ledare:** Regel som matchar ledarna på avdelningen. Döp den till
      *ledare*. Hur adresser synkroniseras styrs av
      [ledare_synk_option](Manual#ledare_synk_option).
    - **Assistenter:** Regel som matchar assistenterna på avdelningen.
        Döp den till *assistenter*.
        Hur adresser synkroniseras styrs av
        [scouter_synk_option](Manual#scouter_synk_option).
    - **Scouter:** Regel som matchar scouterna på avdelningen. Döp den till
      *scouter*. Hur adresser synkroniseras styrs av
      [scouter_synk_option](Manual#scouter_synk_option).

    Regelnamnen behöver inte användas om du bara vill styra med
    [scouter_synk_option](Manual#scouter_synk_option).

1. Vill du låta scoutnet kunna styra vilka medlemmar som kommer med på
   en lista så sätt listtypen till
   [statisk_lista](Manual#statisk_lista). Då fungerar scoutnets inkluderande
   och exkluderande regelhantering. Se [statisk_lista](Manual#statisk_lista)
   för mer information.

1. I Azure automation skapa runbooken `MaillistSynk` för synkroniseringen.
    Typen ska vara `PowerShell Runbook`

1. I Azure automation under `Shared Resources`, skapa variabeln
    `ScoutnetMailListsHash` av typen `string`.

1. Kopiera koden från exemplet:

   [MaillistSynk.ps1](https://github.com/Scouterna/Office365-Scoutnet-synk/blob/master/MaillistSynk.ps1)

1. Ändra inställningarna så att de matchar scoutkårens Scoutnetprofil
och Office 365. T.ex vilka listor som ska uppdateras.

1. Prova att köra `MaillistSynk`.

1. När `MaillistSynk` fungerar publicera runbooken.

1. Azure automation under `Shared Resources`, skapa en `schedule` för att
    regelbundet köra MaillistSynk.
    1. Rekommendationen är att köra nattetid (kl 3 eller 4), då det kan ta en
        stund att köra MaillistSynk.
