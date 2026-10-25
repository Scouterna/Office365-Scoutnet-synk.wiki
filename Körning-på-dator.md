# Köra Office365-Scoutnet-synk på dator

Synkronisering av Scoutnets e-postlistor till Office 365 kan även köras lokalt
på en dator med Windows eller Linux.
[PowerShell 7.6][powershell-install] eller nyare krävs, så din dator behöver
kunna köra [PowerShell 7.6][powershell-install].

För att göra det så behöver du förbereda så din dator har de moduler som behövs.
Alla kommandon körs i powershell

## Som användare

1. Starta en powershell instans. (Som din användare)
1. Kör

   ```powershell
   Install-Module -Name Microsoft.Graph -Repository PSGallery -RequiredVersion 2.41.2 -Force
   ```

1. Kör

   ```powershell
   Install-Module -Name ExchangeOnlineManagement -Repository PSGallery -RequiredVersion 3.10.1 -Force`
   ```

1. Kör

   ```powershell
   Install-Module -Name Office365-Scoutnet-synk -Scope CurrentUser
   ```

för att installera modulen och alla beroenden som behövs.

Kopiera exemplet [MaillistSynk_local.ps1][maillist-synk-local] till din dator
och ändra inställningarna.

I delen "Skapa credentials för Scoutnet API." lägg in dina API nycklar.

## Köra synkningen

1. Starta en powershell 7.6 instans. (Som din användare)
1. Kör

   ```powershell
   $VerbosePreference = "Continue"
   ```

   för att få utskrifter på konsollen.
1. Kör

   ```powershell
   MaillistSynk_local.ps1
   ```

   för att köra synkningen.

## Uppdateringar

För att installera senaste versionen av Office365-Scoutnet-synk kör

```powershell
Update-Module -Name Office365-Scoutnet-synk -Scope CurrentUser
```

[maillist-synk-local]: ../blob/master/MaillistSynk_local.ps1
[powershell-install]: https://learn.microsoft.com/en-us/powershell/scripting/install/install-powershell?view=powershell-7.6