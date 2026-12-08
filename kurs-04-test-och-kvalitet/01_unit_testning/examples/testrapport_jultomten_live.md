# Testrapport: Jultomten_live

| | |
|---|---|
| **Rapport-ID** | TR-JL-2026-12-07-01 |
| **Datum** | 2026-12-07 |
| **System under test** | `Jultomten_live` (konsolapp, bibliotekskod i samma projekt) |
| **Testobjekt** | `ChildRegistry`, `CookieJar`, `GiftBag`, `NiceList`, `Greeter` |
| **Testnivå** | Enhetstest (automatiserade) + utforskande verifiering |
| **Utförd av** | Claude (Sonnet 5.5), på uppdrag av projektägaren |
| **Status** | **Godkänd med anmärkningar** (se avsnitt 7) |

## 1. Sammanfattning

Alla 25 automatiserade tester godkändes. Kodtäckningen är dock låg på de ställen där risken är störst, och den utforskande verifieringen hittade **4 bekräftade avvikelser** som inga nuvarande tester fångar.

| Mått | Resultat |
|---|---|
| Testfall körda | 25 |
| Godkända / underkända / hoppade över | **25 / 0 / 0** |
| Radtäckning | **70,9 %** (39 av 55 rader) |
| Grentäckning | **53,3 %** (16 av 30 grenar) |
| Bekräftade avvikelser | 4 (1 medel, 3 låga) |
| Klasser utan något test | 1 (`Greeter`) |

**Bedömning:** Programmet är litet och riskfritt vad gäller data (inga filer, ingen persistens, inget nätverk, inga personuppgifter). Kvalitetsrisken ligger i obevakade gränsvärden i `ChildRegistry` och `CookieJar`, samt två kulturberoende beteenden. Programmet bör inte beskrivas som "testat" förrän åtgärderna i avsnitt 8, prio 1–2, är gjorda.

## 2. Testomfattning

**Ingår:** all logik i klasserna ovan.

**Ingår inte:** `Program.cs` (konsolens startkod, 0 % täckning och inget att testa utan att göra om den), gränssnitt, prestanda, säkerhetstester och tester mot flera operativsystem.

## 3. Testmiljö

| | |
|---|---|
| .NET SDK | 11.0.100 (`net11.0`) |
| Testramverk | xUnit 2.9.3, Microsoft.NET.Test.Sdk 18.0.1 |
| Täckningsverktyg | coverlet.collector (kördes i en kopia, projektfilerna är orörda) |
| Operativsystem | Windows 11 Pro |
| Kultur vid körning | `en-SE` |
| Byggkonfiguration | Debug |

## 4. Resultat per testfall

| ID | Testfall (xUnit) | Klass | Resultat |
|---|---|---|---|
| TC-001 | `ChildRegistryTests.Text_is_not_an_age` | ChildRegistry | Godkänd |
| TC-002 | `CookieJarTests.Zero_reindeer_is_refused` | CookieJar | Godkänd |
| TC-003 | `GiftBagTests.Position_outside_the_bag_is_refused` | GiftBag | Godkänd |
| TC-004 | `GreeterTests.Null_is_not_a_valid_name` ¹ | NiceList | Godkänd |
| TC-005 | `GreeterTests.Null_is_not_a_valid_name_with_spaces` ¹ | NiceList | Godkänd |
| TC-006 | `GreeterTests.Null_is_a_valid_name_with_too_many_spaces` ¹ | NiceList | Godkänd |
| TC-007 | `FirstLetterOfWish.Null_returns_empty_string` | GiftBag | Godkänd |
| TC-008–013 | `Empty_or_whitespace_returns_empty_string` (6 datafall: `""`, `" "`, 5 blanksteg, tabb, radbrytning, blandning) | GiftBag | Godkända (6/6) |
| TC-014–016 | `Returns_first_letter_as_uppercase` (`cykel`, `Lego`, `x`) | GiftBag | Godkända (3/3) |
| TC-017–019 | `Ignores_leading_whitespace` (3 datafall) | GiftBag | Godkända (3/3) |
| TC-020–022 | `Handles_swedish_letters` (å, ä, ö) | GiftBag | Godkända (3/3) |
| TC-023–024 | `Digits_and_symbols_are_returned_unchanged` (`1000 kr`, `!!!`) | GiftBag | Godkända (2/2) |
| TC-025 | `Only_the_first_letter_is_returned` | GiftBag | Godkänd |

¹ Testklassen heter `GreeterTests` men testar `NiceList`. Två av testnamnen beskriver inte vad de testar (se avvikelse DEF-005).

Samtliga fall följer Arrange/Act/Assert. Total körtid cirka 0,4 s.

## 5. Kodtäckning per klass

| Klass | Radtäckning | Grentäckning | Obevakade rader (kort beskrivning) |
|---|---|---|---|
| `ChildRegistry` | 67 % | **30 %** | Gränskontrollen 0–17 och returvärdet |
| `CookieJar` | 60 % | 50 % | Själva divisionen och returvärdet |
| `GiftBag` | 89 % | 70 % | Returvärdet för giltig position |
| `NiceList` | 82 % | 63 % | Vissa tomma-/blanksteg-grenar i `GetProperName` |
| `Greeter` | **0 %** | n/a | Hela klassen |
| `Program` | 0 % | n/a | Startkod (utanför omfattning) |
| **Totalt** | **70,9 %** | **53,3 %** | |

Observera att testerna idag bara bevisar de **felande** vägarna (null, tomt, text, noll). Den **lyckade** vägen är obevakad för `ChildRegistry`, `CookieJar` och `GiftBag`. Det betyder att man kan bryta all normal funktion utan att något test slår larm.

## 6. Utforskande verifiering

Misstänkta beteenden kördes mot den faktiska koden. Utfallet nedan är uppmätt, inte antaget.

| Indata | Förväntat | Faktiskt | Bedömning |
|---|---|---|---|
| `ParseChildAge("-1")` / `"18"` | `null` | `null` | OK |
| `ParseChildAge("0")` / `"17"` | `0` / `17` | `0` / `17` | OK |
| `ParseChildAge("007")` | `7` | `7` | OK |
| `ParseChildAge(" 7 ")` | oklart | `7` | OK, men beslut behövs |
| `ParseChildAge("+5")` | oklart | `5` | OK, men beslut behövs |
| `ParseChildAge("7.5")` / `"7,5"` | `null` | `null` | OK |
| `ParseChildAge("99999999999")` | `null` | `null` | OK (ingen krasch) |
| `CookiesPerReindeer(5, -1)` | kast | `ArgumentOutOfRangeException` | OK |
| `CookiesPerReindeer(10, 3)` | oklart | `3` (en kaka försvinner) | Beslut behövs |
| `CookiesPerReindeer(-10, 3)` | fel | `-3` | **DEF-002** |
| `GiftBag[-1]` | kast | `ArgumentOutOfRangeException` | OK |
| Ändra arrayen efter `new GiftBag(arr)` | oförändrad säck | säcken ändras | **DEF-003** |
| `FirstLetterOfWish("🎁 present")` | `🎁` | ensam surrogat `U+D83C`, trasig text | **DEF-001** |
| `FirstLetterOfWish("igloo")` med kultur `tr-TR` | `I` | `İ` | **DEF-004** |
| `GetProperName("A  B")` / tabb | `A B` | `A B` | OK |
| `Greet(null)` / `Greet("")` | oklart | `Hej !` | Beslut behövs |

## 7. Avvikelser

| ID | Allvarlighet | Beskrivning | Reproduktion | Rekommendation |
|---|---|---|---|---|
| **DEF-001** | Medel | Önskan som börjar med emoji eller annat tecken utanför BMP ger en trasig halv surrogat. | `GiftBag.FirstLetterOfWish("🎁 present")` | Använd `StringInfo.GetTextElementEnumerator` eller `char.IsSurrogate`. |
| **DEF-002** | Låg | Negativt antal kakor accepteras och ger negativt resultat (`-10 / 3 = -3`). | `CookieJar.CookiesPerReindeer(-10, 3)` | Avgör om det ska kastas. Lägg annars till test som dokumenterar beslutet. |
| **DEF-003** | Låg | `GiftBag` sparar referensen till indataarrayen. Ändringar utifrån syns i säcken. | `arr[0] = "HACK"` efter konstruktorn, sedan `bag[0]` ger `"HACK"` | Kopiera arrayen i konstruktorn (`(string[])gifts.Clone()`). |
| **DEF-004** | Låg | `ToUpper()` är kulturberoende. Under turkisk kultur ger `i` versalen `İ`. | Sätt `CurrentCulture = "tr-TR"` och anropa `FirstLetterOfWish("igloo")` | Använd `ToUpperInvariant()` eller ange kultur uttryckligen. |
| **DEF-005** | Info | Testnamn och filnamn vilseleder: `GreeterTests.cs` testar `NiceList`, och två testnamn säger "Null" men testar `"  X"` och `"  Pelle  Kanin  "`. | Se avsnitt 4 | Byt namn på filen och testerna. |

Kodstädning (ingen avvikelse, men värd att nämna): `ChildRegistry` anropar `int.Parse` efter `TryParse` i stället för att returnera `age`. Flera metoder kontrollerar både `IsNullOrEmpty` och `IsNullOrWhiteSpace`, där det senare räcker. `int.TryParse` bör få `CultureInfo.InvariantCulture`.

## 8. Rekommenderade åtgärder, i prioritetsordning

| Prio | Åtgärd | Effekt |
|---|---|---|
| 1 | Lägg till testerna för **lyckad väg och gränsvärden** i `ChildRegistry` (`-1`, `0`, `17`, `18`, `007`, `" 7 "`, `7.5`, överstort tal, null/tom). | Grentäckning 30 % → cirka 100 % i den mest riskfyllda klassen |
| 2 | Lägg till tester för lyckad väg i `CookieJar` och `GiftBag` (giltig position, första och sista, tom säck, `null` i konstruktorn, negativt antal renar). | Stänger de obevakade returvägarna |
| 3 | Besluta och åtgärda DEF-001 till DEF-004, med ett test per beslut. | Tar bort de bekräftade avvikelserna |
| 4 | Lägg till `Greeter`-tester och fatta beslut om null/tomt namn. | Tar bort klassen ur "helt otestat" |
| 5 | Byt namn på `GreeterTests` till `NiceListTests` och rätta testnamnen. | Läsbarhet för nästa person |

**Beslut som ägaren behöver ta:** om heltalsdivisionen i `CookieJar` är avsiktlig, om negativa kakor ska kastas, om `+5` och `" 7 "` är giltiga åldrar, om `GiftBag` ska kopiera arrayen, och vad `Greet` ska göra med null eller tomt.

## 9. Spårbarhet: vad som verifierats och vad som saknas

| Funktion | Beteende | Testat? |
|---|---|---|
| `ParseChildAge` | Text → `null` | ✅ TC-001 |
| | Giltig ålder 0–17 → talet | ❌ |
| | Utanför 0–17 → `null` | ❌ |
| | Null/tom/blank → `null` | ❌ |
| `CookiesPerReindeer` | 0 renar → kast | ✅ TC-002 |
| | Negativt antal renar → kast | ❌ |
| | Division | ❌ |
| `GiftBag[]` | Position ≥ längd → kast | ✅ TC-003 |
| | Negativ position → kast | ❌ |
| | Giltig position → present | ❌ |
| `GiftBag(...)` | Null → kast | ❌ |
| `FirstLetterOfWish` | Null/tom/blank → `""` | ✅ TC-007–013 |
| | Första bokstaven blir versal | ✅ TC-014–016, 020–022 |
| | Inledande blanksteg ignoreras | ✅ TC-017–019 |
| | Emoji | ❌ (avvikelse DEF-001) |
| `IsValidChildName` | Null → ogiltig | ✅ TC-004 |
| | Ett tecken → ogiltig | ✅ TC-005 |
| | Extra mellanrum → giltig | ✅ TC-006 |
| | Tom sträng, blank sträng, exakt 2 tecken | ❌ |
| `GetProperName` | Direkta tester | ❌ |
| `Greet` | Alla beteenden | ❌ |

## 10. Metod och begränsningar

- Siffrorna kommer från `dotnet test` med coverlet och en TRX-logg. Kodtäckningen mäter vad som *körs*, inte om testet kontrollerar rätt sak.
- Utforskande verifiering gjordes med ett tillfälligt test i en kopia av projektet. Det tillfälliga testet och kopian ligger utanför repot och har inte lagts till i projektet.
- Täckningssiffran inkluderar `Program.cs` (3 rader, 0 %). Utan den är radtäckningen något högre.
- Ingen mutationstestning gjordes. Den skulle visa om befintliga tester faktiskt fångar fel.
- Rapporten visar läget vid ovanstående datum. Kör om `dotnet test --collect:"XPlat Code Coverage"` efter ändringar.

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
