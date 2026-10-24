# Testkörning

`SNSUpdateExchangeDistributionGroups` går att köra med flaggan `-WhatIf`.
Med flaggan aktiverad kommer funktionen
`SNSUpdateExchangeDistributionGroups` bara skriva ut
vad den hade gjort, men inte göra några ändringar.

Tillsammans med flaggan `-ReturnMaildata` går det att få ut adresserna som en
maillista kommer att innehålla.

## Exempel

Kör utan ändringar. Maillistdatan returneras i variabeln `$mailListData`.

```powershell
$NewValidationHash, $mailListData = `
    SNSUpdateExchangeDistributionGroups -Configuration $conf `
        -ValidationHash "Tom" -ReturnMaildata -WhatIf
```
