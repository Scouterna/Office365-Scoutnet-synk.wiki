# Ny version

- Du hittar senaste versionen av modulen här:

  [PowerShell Gallery][powershell-gallery]

  [GitHub releases][latest-release]

  Där kan du se vilken funktionalitet som är ny i respektive version och om du
  behöver göra något mer än att uppdatera modulen.
- Du kan hålla dig uppdaterad med nya versioner genom att trycka på knappen
  **Watch** uppe till höger när du är inloggad på GitHub.

## Uppdatera på dator

- Uppdatera modulen genom att ladda ner och installera en ny version:

```powershell
Update-Module -Name Office365-Scoutnet-synk -Scope CurrentUser
```

Modulen är optimerad för PowerShell `7.6`, och `ExchangeOnlineManagement`
`3.10.1` kräver minst den versionen.

Beroendena (`Microsoft.Graph.*` och `ExchangeOnlineManagement`) installeras
automatiskt i de exakta versioner som modulen kräver. Äldre versioner av dem
tas inte bort, så starta en ny PowerShell-session efter uppdateringen. Använd
samma `-Scope` som vid den ursprungliga installationen (`AllUsers` kräver
administratörsrättigheter). Kontrollera resultatet med:

```powershell
Get-InstalledModule -AllVersions -Name `
    Office365-Scoutnet-synk, Microsoft.Graph.*, ExchangeOnlineManagement
```

Om du uppgraderar från version 2 och får konflikter mellan gamla och nya
modulversioner, avinstallera först den gamla versionen:

```powershell
Uninstall-Module Office365-Scoutnet-synk -AllVersions -Scope CurrentUser
Install-Module -Name Office365-Scoutnet-synk -Scope CurrentUser
```

## Uppdatera på Azure

Enklast är att använda [`updateraAzureOffice365ScoutnetSync.ps1`][updatera-azure-script]
som uppdatera alla moduler som behövs. Skriptet har hjälp (`-h`, `--help`
eller `Get-Help`). Några parametrar:

- `-ModuleVersion`: version av modulen som installeras (standard `3.1.0`).
  Beroenden läses ur modulens manifest på PowerShell Gallery.
- `-RuntimeEnvironmentName` (alias `-Runtime`, `-Env`): namn på den
  `RuntimeEnvironment` som skapas eller uppdateras.
- `-ModulePackagePath`: lokal zip med modulen, för en version som inte är
  publicerad. Beroenden installeras, men modulen laddas upp manuellt i portalen
  om inte `-ModulePackageUri` också anges.
- `-SkipPermissionUpdate`: ändrar inte behörigheterna.

## Uppgradering till version 3.1 (Microsoft 365-grupper och Teams)

Version 3.1.0 innehåller funktionen `Update-SNMicrosoft365Group`, se
[Manual][manual-groups]. Modulen kräver nu även `Microsoft.Graph.Teams`, och
Teams-team kräver Graph-behörigheten `Team.Create`.

Modulen exporterar bara funktionerna `Write-SNSLog`, `Get-SNSRunSummary`,
`SNSUpdateExchangeDistributionGroups`, `Send-SNSMandatoryMomentReport`,
`Update-SNMicrosoft365Group`, `Invoke-SNSUppdateOffice365User`,
`New-SNSConfiguration`, `Set-SNSConfiguration`, `Connect-SnSOffice365` och
`Disconnect-SnSOffice365`. Övriga funktioner och variabeln `$SNSConf` är
interna och kan inte anropas utifrån. Se
[funktionsreferensen][function-reference].

- På Azure: kör [`updateraAzureOffice365ScoutnetSync.ps1`][updatera-azure-script].
  Skriptet installerar de nya modulerna i Runtime Environment och lägger till
  de Graph-behörigheter som saknas för den hanterade identiteten. Befintliga
  behörigheter rörs inte.
  Det kräver att du kör det lokalt med modulerna `Microsoft.Graph.Authentication`
  och `Microsoft.Graph.Applications` (skriptet kräver dem alltid, även med
  `-SkipPermissionUpdate`) samt ett konto som får tilldela
  appbehörigheter. Använd parametern `-SkipPermissionUpdate` om du inte vill att
  behörigheterna ska ändras.
- På dator: uppdatera modulen. Vid inloggning med `Connect-SnSOffice365`
  behöver Graph-behörigheten `Team.Create` godkännas om du använder
  Teams-team. Kontot behöver
  fortfarande ha rollen Exchange Administrator för maillistorna.
- Exchange: `ExchangeOnlineManagement` är fortfarande version `3.10.1`, så
  Exchange-beroendet ändras inte i 3.1. Version 3.10.0 och senare kräver
  PowerShell `7.6` eller nyare, även när modulen körs på en dator.
  Kontrollera med `$PSVersionTable.PSVersion`.
- Exchange-behörigheter: den hanterade identiteten behöver appbehörigheten
  `Exchange.ManageAsApp` och rollen Exchange Administrator. De läggs till av
  [`setupAzure.ps1`][setup-azure-script]. Uppdateringsskriptet kontrollerar och
  ändrar bara Graph-behörigheter, så om du uppgraderar från en installation som
  inte skapats med `setupAzure.ps1` måste du lägga till dem manuellt.
- Funktionen gör ingenting förrän `Microsoft365GroupSettings` har konfigurerats.

## Uppgradering till version 3 ifrån version 2

Version 3 av `Office365-Scoutnet-synk` kräver att den körs i en Azure Automation
Runtime Environment för PowerShell `7.6` och att beroende moduler uppdateras i
samråd med projektets modulmanifest. Om du redan använder en äldre installation
bör du först kontrollera att Microsoft Graph-modulerna och
`Office365-Scoutnet-synk` är kompatibla med varandra innan du uppgraderar.

Enklast är att använda [`updateraAzureOffice365ScoutnetSync.ps1`][updatera-azure-script]
för att lägga till en ny `RuntimeEnvironment` i befintlig `AutomationAccount`. Skriptet
skapar `RuntimeEnvironment` `PowerShell-7-6-Office365-Scoutnet-synk` som sedan kan
väljas för att köra runbooken i. Det här påverkar inte nuvarande miljö. Om en
ny runbook skapas går det att växla mellan den gamla och den nya versionen.

## Uppgradera till version 2.0

I version 2.0 så används Microsoft.Graph för användarkontohanteringen samt för
att skicka e-post till nya användare.
Samt så används ExchangeOnlineManagement v 3 för maillisthanteringen.

Lokalt kan du ta bort den gamla versionen och lägga in den nya så här.

```powershell
Uninstall-Module Office365-Scoutnet-synk -AllVersions -Scope CurrentUser
Install-Module -Name Office365-Scoutnet-synk -Scope CurrentUser
```

Det gör att vissa ändringar behövs i skriptet som kör modulen.

- `LogEmailFromAddress` och `conf.EmailFromAddress` måste vara samma konto som
används för att logga in eller så måste kontot ha rätt att skicka från den
adressen.
Modulen `Send-MgUserMail`används och den har en del begränsningar.
Körs synkroniseringen med en "ManagedIdentity" i Azure online automation så kan
man välja att den använda identiteten kan maila som andra konton på domänen.
Graph-token från Az-modulen hanteras i det format som Microsoft Graph-modulen
kräver.

- Licenshanteringen är ändrad, så `LicenseAssignment` behöver ändras.
- Inloggningshanteringen är ändrad. Nu måste `Connect-SnSOffice365` användas
för att logga in.
- Modulen för att skicka e-post är bytt till `Send-MgUserMail`.
Se slutet på exemplet för hur `Send-MgUserMail` används.

## Uppgradering till version 3.1 ifrån en version äldre än 2.0

Version 1.x använde modulen `MSOnline` (Azure AD) och Exchange Online
PowerShell. Version 3.1 använder i stället `Microsoft.Graph.*` och
`ExchangeOnlineManagement`, och det går inte att uppgradera stegvis genom att
bara köra `Update-Module`. Gör så här:

1. Kontrollera att du kör PowerShell `7.6` eller nyare
   (`$PSVersionTable.PSVersion`). `MSOnline` och Windows PowerShell 5.1 används
   inte längre.
2. Avinstallera den gamla versionen och installera den nya. Beroendena
   (`Microsoft.Graph.*` och `ExchangeOnlineManagement`) följer med:

   ```powershell
   Uninstall-Module Office365-Scoutnet-synk -AllVersions -Scope CurrentUser
   Install-Module -Name Office365-Scoutnet-synk -Scope CurrentUser
   ```

3. Du kan ta bort `MSOnline` om inget annat använder den:

   ```powershell
   Uninstall-Module MSOnline -AllVersions
   ```

4. Gör ändringarna för version 2.0 i skriptet som kör modulen, se
   [Uppgradera till version 2.0](#uppgradera-till-version-20): byt till
   `Connect-SnSOffice365` för inloggning, ändra `LicenseAssignment` och
   använd `Send-MgUserMail` för e-post.
5. Använd exemplen på [Manual][manual] som utgångspunkt, eftersom
   konfigurationen har utvecklats mycket sedan version 1. Bland annat används
   nu `scoutnet_list_id` för att välja Scoutnet-lista.
6. Azure Automation: kör [`setupAzure.ps1`][setup-azure-script] för ett nytt
   Automation-konto, eller
   [`updateraAzureOffice365ScoutnetSync.ps1`][updatera-azure-script] för ett
   befintligt. Se
   [Uppgradering till version 3 ifrån version 2](#uppgradering-till-version-3-ifrån-version-2).
   Den hanterade identiteten behöver Graph-behörigheterna samt
   `Exchange.ManageAsApp` och rollen Exchange Administrator.
7. Testa först med `-WhatIf` (se [Test][test]) innan du kör synkroniseringen
   skarpt.

[manual]: Manual
[test]: Test

[powershell-gallery]: https://www.powershellgallery.com/packages/Office365-Scoutnet-synk
[manual-groups]: Manual-Microsoft-365-grupper
[function-reference]: https://scouterna.github.io/Office365-Scoutnet-synk/
[latest-release]: https://github.com/Scouterna/Office365-Scoutnet-synk/releases/latest
[updatera-azure-script]: ../blob/master/updateraAzureOffice365ScoutnetSync.ps1
[setup-azure-script]: ../blob/master/setupAzure.ps1
