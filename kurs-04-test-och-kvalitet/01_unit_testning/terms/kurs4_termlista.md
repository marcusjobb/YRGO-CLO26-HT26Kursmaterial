# Programmeringstermer — Test och kvalitetssäkring

> Listan är grunden för den snälla tentan ons 23 dec (exam.net) och delas ut på kursstart.
> Du behöver inte kunna något utantill nu. Läs igenom en gång, så känns orden igen när de dyker upp på lektionerna. 🎅

---

## Vecka 50: Testa en liten bit

### Unit test · Enhetstest

Ett litet test som kollar **en liten bit kod**, oftast en metod. Du ställer en fråga ("om jag ger dig det här, vad får jag?"), och svaret är grönt eller rött.

*Tänk på det som att smaka på kladdkakssmeten innan du gräddar: du kollar en liten bit, inte hela kakan.*

📖 *Läs mer:* [C#-boken: Testdriven utveckling](https://marcusjobb.github.io/programmering-csharp/testing/tdd/)

### Testfall

En enda situation du testar. Till exempel: "den 24 december ska det stå 0 dagar kvar till julafton".

### Förväntat resultat

Det du *tror* ska komma ut, och som du skriver i testet i förväg. Om svaret blir något annat är testet rött.

### AAA · Arrange, Act, Assert

Så är ett test uppbyggt, i tre steg:

| Steg | Betyder | Tomteversionen |
|---|---|---|
| **Arrange** | förbered | "Om vi antar att idag är 24 december …" |
| **Act** | gör | "… när jag frågar kalendern …" |
| **Assert** | kontrollera | "… så vill jag att det ska stå 0." |

📖 *Läs mer:* [C#-boken: Struktur för ett test (AAA)](https://marcusjobb.github.io/programmering-csharp/testing/tdd/)

### xUnit

Ett verktyg som **kör dina tester** och visar grönt eller rött. Det är det vi använder i C#.

📖 *Läs mer:* [C#-boken: Komma igång med xUnit](https://marcusjobb.github.io/programmering-csharp/testing/tdd/)

### `[Fact]`

En etikett som säger: *det här är ett test*. Utan den hoppar xUnit över metoden.

### Edge case · Gränsfall

Ett ovanligt värde där koden lätt går sönder: `null`, en tom text, noll, ett negativt tal. *Spindeln i bilen.* 🕷️

### Exception · Undantag

Ett fel som kastas när något går snett (till exempel `ArgumentOutOfRangeException`). Ett *tydligt* fel är bättre än en krasch.

### Färgerna: rött, grönt och blått

Rött är inte fel: det är ett *tips* om vad som ska lagas.

| Färg | I Visual Studio (testfönstret) | I TDD |
|---|---|---|
| 🔴 Rött | **Fail:** metoden gav inte förväntat resultat | Fail: testet är skrivet, men koden är inte klar |
| 🟢 Grönt | **OK:** metoden gav förväntat resultat | OK: testet går igenom |
| 🔵 Blått | Metoden har ändrats, eller testet är inte kört än | **Refaktorering:** vi städar koden |

### Refaktorera

Att städa och förbättra koden **utan att ändra vad den gör**. Testerna säger om du råkade förstöra något. Du refaktorerar både **metoden** och **testet**.

📖 *Läs mer:* [C#-boken: Testdriven utveckling](https://marcusjobb.github.io/programmering-csharp/testing/tdd/)

### Vakt · Guard clause

En kontroll **först i metoden** som stoppar felaktig indata innan resten av koden rör den. Är något fel kastar vi ett tydligt fel, eller svarar med `null`.

```csharp
if (string.IsNullOrWhiteSpace(name))
    return false;
```

*Som dörrvakten på festen: han tittar på alla vid dörren, så att ingen krånglig person kommer in och förstör kvällen.*

### Gränsvärde · Boundary value

Värdet **precis vid en gräns** i en regel. Är åldern giltig mellan 0 och 17 testar vi `-1`, `0`, `17` och `18`: ett värde precis utanför och ett precis innanför varje gräns. Det är där `<` och `<=` lätt blir fel.

### `Assert.Throws`

Ett sätt att testa att en metod **kastar ett förväntat fel**. Testet är grönt om rätt sorts undantag kommer, och rött om inget fel kommer eller om det är en annan sort.

```csharp
Assert.Throws<ArgumentOutOfRangeException>(() => bag[2]);
```

### `null` och `string?` · Nullable

`null` betyder **"inget värde alls"**. Det är inte samma sak som en tom text (`""`). Anropar du `.Length` på `null` kraschar det med `NullReferenceException`.
`string?` med frågetecken säger ärligt att värdet **kan vara** `null`, så metoden ska vara beredd på det.

### `TryParse`

Ett sätt att göra om text till ett tal **utan att krascha**. Den svarar `true` eller `false` i stället för att kasta ett fel.

```csharp
if (!int.TryParse(input, out int age))
    return null;
```

*Text från en människa kan vara vad som helst, så `"sju"` ska inte få programmet att falla.*

### Indexer

Gör att ett **objekt** kan läsas med hakparenteser, som en array: `bag[1]`. Du bestämmer själv vad som händer när platsen inte finns, till exempel att kasta ett tydligt fel.

```csharp
public string this[int position] { get { return _gifts[position]; } }
```

### `[Theory]` och `[InlineData]`

`[Theory]` kör **samma test flera gånger** med olika värden. Varje `[InlineData(...)]` är en omgång. Då slipper du kopiera nästan likadana `[Fact]`-metoder.

```csharp
[Theory]
[InlineData(0)]
[InlineData(17)]
public void Valid_ages_are_accepted(int age) { /* ... */ }
```


### Testa en lista · `Assert.Empty`, `Single`, `Contains`

En lista (`List<T>`) har egna kontroller i xUnit:

| Assert | Kollar |
|---|---|
| `Assert.Empty(lista)` | att listan är **tom** |
| `Assert.Single(lista)` | att den har **exakt ett** element |
| `Assert.Contains(x, lista)` | att `x` finns **någonstans** i listan |
| `Assert.Equal(förväntad, lista)` | att alla element **och ordningen** stämmer |

Kanterna för en lista är: tom, ett element, dubblett, ordning och `null` eller tom text som nytt element.

### Överanpassning

När koden bara är skriven så att **just de tester du har** blir gröna, till exempel `if (children == 3) return 6;`. Ett grönt test bevisar inte att koden är rätt, bara att den klarar det testet. Svaret är ett nytt test med andra värden.

### TDD · Test-Driven Development (testdriven utveckling)

Du skriver **testerna innan koden**. Det går till så, en regel i taget:

1. 🔴 **Röd fas:** skriv ett test. Det ska bli rött, eftersom metoden inte kan det än.
   Rött ska vara rött **av rätt skäl**: testet ska säga *"förväntade 950, fick 1350"*, inte krascha med `NullReferenceException`. Ett test som du aldrig har sett rött har du aldrig sett fungera.
2. 🟢 **Grön fas:** skriv så lite kod att metoden passar **den regeln**. Den är nu grön för den regeln men fortfarande röd för de andra reglerna. Fortsätt tills den passar alla regler, och alla tester på metoden är gröna.
3. 🔵 **Blå fas:** refaktorera metoden, och refaktorera testet.

Allt ska vara grönt när du är klar.

📖 *Läs mer:* [C#-boken: Testdriven utveckling](https://marcusjobb.github.io/programmering-csharp/testing/tdd/)

---

## Vecka 51: Samarbeta och isolera

### Scrum

Ett sätt att arbeta i **korta omgångar** (sprintar) i stället för ett enda stort kaos. Man planerar lite, gör lite, tittar på resultatet och förbättrar.

*Som att baka julkakor i omgångar: en plåt i taget, och man smakar innan nästa.*

📖 *Läs mer:* [Projektmetodik-boken: Scrum](https://marcusjobb.github.io/projektmetodik-bok/agilt/scrum/)

### Sprint

En omgång av fast längd där laget gör en bit av arbetet. Hos oss ungefär en vecka.

📖 *Läs mer:* [Projektmetodik-boken: Backlog och Sprint](https://marcusjobb.github.io/projektmetodik-bok/begrepp/backlog-och-sprint/)

### Backlog

En prioriterad **lista över allt som ska göras**. Det viktigaste står överst.

📖 *Läs mer:* [Projektmetodik-boken: Backlog och Sprint](https://marcusjobb.github.io/projektmetodik-bok/begrepp/backlog-och-sprint/)

### User story · Användarberättelse

En önskan från användaren, skriven så här:

> **Som** *tomten* **vill jag** *se hur många dagar det är kvar* **så att** *jag hinner klart*.

📖 *Läs mer:* [Projektmetodik-boken: User story och MVP](https://marcusjobb.github.io/projektmetodik-bok/begrepp/user-story-och-mvp/)

### Product Owner

Den som vet vad **kunden vill ha** och bestämmer vad som är viktigast. Hos oss: Marcus.

📖 *Läs mer:* [Projektmetodik-boken: Roller](https://marcusjobb.github.io/projektmetodik-bok/agilt/roller/)

### Scrum Master

Den som hjälper laget att följa arbetssättet. Hos oss **turas ni om**.

📖 *Läs mer:* [Projektmetodik-boken: Roller](https://marcusjobb.github.io/projektmetodik-bok/agilt/roller/)

### Sprint review

I slutet av en sprint: **visa vad ni hunnit göra.**

📖 *Läs mer:* [Projektmetodik-boken: Scrum (ceremonierna)](https://marcusjobb.github.io/projektmetodik-bok/agilt/scrum/)

### Retrospektiv

Efter en sprint: **titta tillbaka på hur ni jobbade.** Vad gick bra? Vad gick dåligt? Vad ändrar vi?

📖 *Läs mer:* [Projektmetodik-boken: Retro- och standup-tavlor](https://marcusjobb.github.io/projektmetodik-bok/diagram/retro-och-standup/)

### Gherkin · Given, When, Then

Ett sätt att skriva krav i **vanlig svenska** med tre delar:

| Gherkin | Betyder | Samma som i ett test |
|---|---|---|
| **Given** | givet att … | Arrange |
| **When** | när … | Act |
| **Then** | så ska … | Assert |

### Interface · Gränssnitt

En **lista på vad något kan göra**, utan att säga *hur*. Flera klasser kan följa samma lista.

### Dependency Injection (DI) · Beroendeinjektion

Att en klass **får det den behöver utifrån** (genom konstruktorn) i stället för att skapa det själv. Då kan man byta ut det, till exempel mot en falsk version i ett test.

### Mock · Fake · Falsk klient

En **låtsasversion** av något riktigt, som används i tester. Chatboten pratar med en falsk klient, så testet blir snabbt, gratis och alltid likadant.

Ett annat exempel är en skrivare: man kan inte printa på riktigt varje gång man testar, så man fejkar skrivarens svar. Det man testar då är inte metoden som skriver ut, utan metoden som **skickar informationen** till den som skriver ut.

### HTTP-statuskod

Ett tal som en server skickar tillbaka för att säga **hur det gick**:

| Kod | Betyder |
|---|---|
| **2xx** (till exempel 200) | det gick bra |
| **4xx** (400, 401, 429) | **du** gjorde något fel: fel nyckel, för många anrop |
| **5xx** (502, 503) | **servern** hade problem |

Se alla med en katt per kod: **https://http.cat/** 🐱

---

## Vecka 52: Fler sorters tester, och automatik

### Integrationstest

Ett test som kollar att **flera delar fungerar tillsammans**, till exempel koden *och* en databas.

### Testpyramiden

En bild av hur många tester man ska ha av varje sort. **Ju högre upp, desto färre, dyrare och långsammare.**

| Lager | Vad testas | Hur många |
|---|---|---|
| 🔝 **Manuella tester** | en människa klickar runt och utforskar | allra få |
| **End-to-end-tester (E2E)** | hela appen, som en användare | få |
| **Integrationstester** | flera delar ihop, till exempel koden och en databas | några |
| **Unit tests** | en liten bit kod | **många** |

📖 *Läs mer:* [Projektmetodik-boken: Test-pyramiden](https://marcusjobb.github.io/projektmetodik-bok/begrepp/test-pyramiden/)

### End-to-end-test (E2E)

Ett test som kör **hela appen från början till slut**, som en användare skulle göra. Långsamt och dyrt, så man har få av dem.

### Acceptanstest · UAT (User Acceptance Test)

Ett test där **kunden (eller någon som liknar kunden) godkänner** att det blev som önskat. Där passar Gherkin: *Given, When, Then* är i princip kundens önskan skriven som ett test.

### Regressionstest

Att **köra om gamla tester** efter att du ändrat något, för att se att du inte förstört det som fungerade förut.

### Stresstest

Ett test som kollar hur systemet klarar **mycket stor belastning**, till exempel tusentals användare på en gång, och vad som händer när det går över gränsen. *Stresstest sitter inte i pyramiden: det är en annan sorts test (hur snabbt och hur tåligt), inte vad som testas.*

### Compliance test · Efterlevnadstest

Ett test som kollar att systemet **följer reglerna**: lagar, avtal eller krav. Ett exempel är **GDPR**: ett test kan visa att chatten *inte* sparas på disk, att man inte samlar in mer än man behöver (dataminimering) och att en personuppgift som kommer in plockas bort. 🦷

*Ett test kan visa att **tekniken** följer regeln. Om hela verksamheten följer lagen avgör en människa.*

### CI/CD · Continuous Integration / Continuous Delivery

Att datorn **automatiskt bygger och testar** din kod varje gång du laddar upp den (CI), och sedan förbereder eller skickar ut den (CD). Alltså inte till en CD-Skiva utan till en server eller till Docker eller till en zipfil med kompilerade filer.

---

## Kodkvalitet (läxa före tentan)

### Clean Code · Ren kod

Kod som är **lätt att läsa och ändra**: tydliga namn, korta metoder, en uppgift per metod.

### Komplexitet

Hur **invecklad** en metod är. Ju fler `if`-satser och loopar, desto fler olika vägar genom koden, och desto fler tester behövs.

### Statisk analys

Ett verktyg som **läser din kod utan att köra den** och varnar för sådant som ser misstänkt ut.

### Testtäckning · Code coverage

Hur stor del av koden som **har kört** när testerna gick. Hög täckning betyder inte att koden är rätt, bara att den blivit testad.

*Exempel:* en metod kollar `age >= 18`. För att alla vägar ska ha kört räcker **två tester**: ett som går åt ett håll (17) och ett som går åt det andra (18 eller 19).
Men för att hitta fel som `>` i stället för `>=` testar man **gränsvärdena 17, 18 och 19**. Det är inte täckningen som kräver det, utan att det är där koden lätt blir fel.

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
