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
Användarkonton skapas på formen fornamn.efternamn@domännamn.se. Visningsnamnet
är som standard förnamn efternamn. Om
`$conf.IncludeNicknameInDisplayName` sätts till `$true` visas i stället
förnamn (smeknamn) efternamn när medlemmen har ett smeknamn i Scoutnet.
Inställningen gäller både nya och befintliga konton och beskrivs närmare i
[konfigurationsmanualen][konfiguration].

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
    - **OBS:** Microsoft har ändrat hanteringen av signaturer i Outlook på webben
      (OWA). Om Outlook roaming signatures är aktiverat i organisationen
      fungerar inte `AutoAddSignature` i
      [`Set-MailboxMessageConfiguration`][mailboxmessageconfiguration], och nya
      konton får då ingen automatisk signatur i OWA.
    - Kontrollera med `Get-OrganizationConfig | Format-List PostponeRoamingSignaturesUntilLater`.
      Värdet `False` betyder att roaming-signaturerna inte är uppskjutna.
- Ändra rubrik och text på välkomstbrev i `$conf.NewUserEmailSubject` och
  `$conf.NewUserEmailText`.
    Välkomstbrevet skickas till medlemmens primära e-postadress i scouten.
- Ändra rubrik och test på informationsbrev i `$conf.NewUserInfoEmailSubject`
och `$conf.NewUserInfoEmailText`.
    - Informationsbrevet skickas till användarens nya e-postadress.
    Kan t.ex innehålla information om var du kan hitta sharepointsiten.

[mailboxmessageconfiguration]: https://learn.microsoft.com/en-us/powershell/module/exchangepowershell/set-mailboxmessageconfiguration?view=exchange-ps
[konfiguration]: Manual-Konfiguration
