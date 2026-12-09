# TDD-tänket: ett test i taget, ett villkor i taget

Hur gammal måste du vara för att få köra moped? Rösta? Ta körkort?

Du vet nog svaret på de flesta av dem. Men kan du **bevisa** att ditt program vet det? Inte "jag tror det funkar" utan *bevisa*, varje gång du ändrar något, på två sekunder?

Det är vad den här artikeln handlar om. Vi bygger ett litet program som svarar på vad man får göra i Sverige vid olika åldrar. Men det riktiga ämnet är **hur** vi bygger det: med testerna först, en liten bit i taget, tills allt står stadigt.

Hängde du med på frågan? Bra. Då kör vi. 🚀

## TL;DR

- **TDD** = skriv testet först, koden sen.
- Rytmen är **röd → grön → städa**: ett test som misslyckas, minsta möjliga kod som gör det grönt, och sedan snygga till.
- Vi tar **ett villkor i taget**, och vi börjar vid den lägsta åldern.
- Testa alltid gränsen: **precis under, precis på** och **långt över**.
- Du får städa först när alla tester är gröna. Det är testerna som gör att du vågar.

## När du läst detta ska du kunna

- Förklara röd–grön–städa med egna ord.
- Skriva ett test *innan* koden finns, och förstå varför det ska bli rött först.
- Skriva "minsta möjliga kod" och motstå frestelsen att göra mer.
- Välja testvärden vid en gräns med `[Theory]` och `[InlineData]`.
- Städa kod tryggt, med testerna som skyddsnät.

---

## Vad är det egentligen vi gör?

De flesta av oss lär sig programmera så här: tänk, skriv koden, kör, se att något är fel, laga, kör igen. Testa sist, om vi hinner.

TDD vänder på det. Vi skriver först ett litet test som beskriver **vad vi vill ha**, och sen skriver vi koden som får det att stämma.

Tänk dig att du bygger med LEGO. Du kan hälla ut hela lådan och bygga drömslottet på en gång. Då upptäcker du på kloss 400 att tornet lutar, och du har ingen aning om vilken kloss som är fel.

Eller så bygger du **en kloss i taget** och trycker fast den ordentligt innan nästa. Känns tornet stadigt? Nästa kloss. Det är TDD. Varje test är en kloss som du *vet* sitter fast.

Och just det där med att vara säker är det som gör att du vågar ändra senare. Det är lite som bilbältet: du hoppas aldrig behöva det, men du kör mycket lugnare med det på. 🚗

[Marcus, infoga en kort historia här om när du själv skrev en massa kod utan tester och inte vågade ändra något efteråt.]

---

## Rytmen: röd, grön, städa

Varje varv har tre steg:

```mermaid
flowchart LR
    R["🔴 Röd<br/>skriv ett test<br/>som misslyckas"] --> G["🟢 Grön<br/>minsta möjliga kod<br/>som godkänner testet"]
    G --> S["🧹 Städa<br/>snygga till<br/>när allt är grönt"]
    S --> R
```

| Steg | Vad du gör | Varför |
|------|-----------|--------|
| 🔴 **Röd** | Skriv **ett** test. Kör det. Det ska **misslyckas**. | Ett test som aldrig varit rött kan inte visa att något fungerar. Det kanske är grönt av en slump, eller testar fel sak. |
| 🟢 **Grön** | Skriv **så lite kod som möjligt** för att testet ska bli grönt. | Du skriver bara det du faktiskt har ett test för. Inget "för säkerhets skull". |
| 🧹 **Städa** | Gör koden snyggare. Kör alla tester. | Du får röra koden fritt, för testerna säger till om något går sönder. |

Sen börjar du om med nästa test.

Det svåraste i början är att **hålla igen**. Du *vet* ju hur hela metoden ska se ut. Men vi skriver den ändå inte på en gång. Det känns löjligt de första tio minuterna, och sen börjar det kännas som en superkraft.

> 💬 *"Det här är hur jag brukar jobba. Har du en annan rytm som funkar lika bra för dig? Kör på den. Men prova den här ordentligt minst en gång först."*

---

## Vilka åldrar gäller?

Innan vi skriver något måste vi veta vad som är rätt. Annars testar vi bara våra egna gissningar. Siffrorna kommer från Transportstyrelsen och Riksdagen, och de kontrollerades 2026-12-07:

| Ålder | Vad | Kommentar |
|-------|-----|-----------|
| **15** | Moped | EU-moped (klass I, högst 45 km/h) kräver körkort **AM**. Moped klass II (högst 25 km/h) kräver **förarbevis**. Båda från 15 år. |
| **15** | EPA-traktor | Det korrekta namnet är *A-traktor*. Du får köra den med körkort AM från 15 år. Traktorkort kräver 16 år. |
| **16** | Övningsköra bil | Du måste ha körkortstillstånd och en handledare. |
| **18** | Ta körkort (B) | B-körkortet får du ta från 18 år. |
| **18** | Köra bil | Kräver körkort, och det får du vid 18. |
| **18** | Rösta | I riksdagsvalet: 18 år senast på valdagen. |

Två saker att ha med sig:

- Åldern är bara **ett** av kraven. Du behöver också utbildning, prov och tillstånd. Vi testar bara åldersdelen, för det är den vi kan göra snygg och tydlig.
- Regler ändras. I EU diskuteras en höjd gräns för A-traktor. I ett riktigt program skulle du alltid kolla de aktuella reglerna först.

Källor: [AM-körkort för moped klass I](https://www.transportstyrelsen.se/sv/vagtrafik/korkort/ta-korkort/valj-behorighet/am-korkort-for-moped-klass-i/), [Förarbevis för moped klass II](https://www.transportstyrelsen.se/sv/vagtrafik/korkort/forarbevis/forarbevis-for-moped-klass-ii/), [A-traktor](https://www.transportstyrelsen.se/sv/vagtrafik/fordon/fordonsregler/regler-for-olika-fordonsslag/a-traktor/), [B personbil och lätt lastbil](https://www.transportstyrelsen.se/sv/vagtrafik/korkort/ta-korkort/valj-behorighet/personbil-och-latt-lastbil/b-personbil-och-latt-lastbil/), [Rösta i riksdagsvalet](https://www.riksdagen.se/sv/aktuellt/valet-2026/vanliga-fragor-och-svar-om-valet/).

---

## Vad vi bygger

En metod som tar en ålder och svarar med en lista över vad man får göra:

```cs
AgeLimits.AllowedFor(15)   // ["moped", "EPA-traktor"]
```

Skapa en solution med ett konsolprojekt och ett testprojekt. Du hittar hur i [Koppla in xUnit](koppla_in_xunit.md), eller så använder du [projektmallen](projektmall_konsol_xunit.md).

Vi bygger **uppifrån och ner i ålder**, alltså från den lägsta gränsen. Varje ny ålder är ett nytt varv.

---

## Varv 1: 14 år får inte göra något

Den lägsta åldern vi bryr oss om är 14. Det är under alla gränser, så svaret ska vara en tom lista. Det här är det allra enklaste fallet, och därför börjar vi här.

### 🔴 Röd

```cs
public class AgeLimitsTests
{
    [Fact]
    public void Fourteen_may_do_nothing()
    {
        // Act
        var allowed = AgeLimits.AllowedFor(14);

        // Assert
        Assert.Empty(allowed);
    }
}
```

Det går inte ens att köra, eftersom `AgeLimits` inte finns. Det **räknas som rött**. Låt Rider eller Visual Studio skapa klassen åt dig (`Alt+Enter`), och kör testet. Titta på det röda en stund. Det är det vi vill se.

### 🟢 Grön

Minsta möjliga kod:

```cs
public static class AgeLimits
{
    public static List<string> AllowedFor(int age)
    {
        return [];
    }
}
```

Ser det fånigt ut? Ja. Ingen ålder används ens. Men testet är grönt, och vi har **ingenting** som kräver mer än så ännu.

> 🧠 Det här är det ögonblick de flesta tvekar. "Men jag vet ju att jag behöver `age`!" Vänta. Det kommer ett test som kräver den. Då skriver vi den, inte förr.

**Gammal stil → ny stil:** den tomma listan kan skrivas på två sätt.

**Gammal stil:**

```cs
return new List<string>();
```

**Modern stil (C# 12):**

```cs
return [];
```

Samma sak. Den nya är en *collection expression*, och kompilatorn listar ut att du vill ha en `List<string>` från returtypen. Du kommer stöta på båda i verkliga projekt.

---

## Varv 2: 15 år får köra moped

Nu kommer första riktiga villkoret. Vi testar **båda sidor av gränsen**: 14 ska *inte* få, 15 ska få. Och en bit över, för säkerhets skull.

### 🔴 Röd

```cs
[Theory]
[InlineData(14, false)]
[InlineData(15, true)]
[InlineData(40, true)]
public void Moped_is_allowed_from_15(int age, bool expected)
{
    var allowed = AgeLimits.AllowedFor(age);

    Assert.Equal(expected, allowed.Contains("moped"));
}
```

`[Fact]` är ett test med en enda indata. `[Theory]` kör **samma test flera gånger**, en gång per `[InlineData]`. Det är perfekt för gränsvärden.

Kör testerna. Du ska se att `15` och `40` är röda, men `14` är redan grön. Det är rätt: tomma listan innehåller ju inte "moped".

### 🟢 Grön

```cs
public static List<string> AllowedFor(int age)
{
    var allowed = new List<string>();

    if (age >= 15)
        allowed.Add("moped");

    return allowed;
}
```

Det är vårt första riktiga villkor. Kör **alla** tester. Allt grönt? Även testet från varv 1? Bra, då vet du att du inte förstörde något på vägen.

### Varför `>=`?

Hade det varit `age > 15` skulle testet med `15` bli rött. Och det är precis därför vi har just det värdet med. Gränsen är där felen bor, så vi testar **precis på** den.

| Värde | Vad det fångar |
|-------|----------------|
| **Precis under** (14) | Att vi inte släpper in någon för tidigt |
| **Precis på** (15) | Att `>=` och `>` inte blandats ihop |
| **Långt över** (40) | Att vi inte råkat sätta en övre gräns |

---

## Varv 3: 15 år får också köra EPA

Samma ålder, ny sak. Ett test till, ett villkor till.

### 🔴 Röd

```cs
[Theory]
[InlineData(14, false)]
[InlineData(15, true)]
[InlineData(40, true)]
public void Epa_tractor_is_allowed_from_15(int age, bool expected)
{
    var allowed = AgeLimits.AllowedFor(age);

    Assert.Equal(expected, allowed.Contains("EPA-traktor"));
}
```

### 🟢 Grön

```cs
if (age >= 15)
    allowed.Add("moped");

if (age >= 15)
    allowed.Add("EPA-traktor");
```

Där stod vi och skrev `if (age >= 15)` två gånger i rad. Du kanske känner suget att slå ihop dem. **Vänta.** Vi städar när det finns något att städa *och* alla tester är gröna. Snart.

---

## Varv 4: 16 år får övningsköra

### 🔴 Röd

```cs
[Theory]
[InlineData(15, false)]
[InlineData(16, true)]
[InlineData(40, true)]
public void Practice_driving_is_allowed_from_16(int age, bool expected)
{
    var allowed = AgeLimits.AllowedFor(age);

    Assert.Equal(expected, allowed.Contains("övningsköra bil"));
}
```

Lägg märke till att "precis under" nu är 15. Det är en ny gräns, så vi flyttar våra testvärden dit.

### 🟢 Grön

```cs
if (age >= 16)
    allowed.Add("övningsköra bil");
```

Ser du mönstret? Koden växer i samma ordning som åldern: först 15, sen 16. Det blir nästan som en tidslinje.

---

## Varv 5: 18 år får ta körkort

### 🔴 Röd

```cs
[Theory]
[InlineData(17, false)]
[InlineData(18, true)]
[InlineData(40, true)]
public void Driving_licence_can_be_taken_from_18(int age, bool expected)
{
    var allowed = AgeLimits.AllowedFor(age);

    Assert.Equal(expected, allowed.Contains("ta körkort"));
}
```

### 🟢 Grön

```cs
if (age >= 18)
    allowed.Add("ta körkort");
```

---

## Varv 6: 18 år får köra bil

Man får köra bil först när man har körkort, och körkortet får man vid 18. I vår enkla modell blir åldersgränsen alltså 18.

### 🔴 Röd

```cs
[Theory]
[InlineData(17, false)]
[InlineData(18, true)]
[InlineData(40, true)]
public void Driving_a_car_is_allowed_from_18(int age, bool expected)
{
    var allowed = AgeLimits.AllowedFor(age);

    Assert.Equal(expected, allowed.Contains("köra bil"));
}
```

### 🟢 Grön

```cs
if (age >= 18)
    allowed.Add("köra bil");
```

> 💬 *"Min lösning är inte facit. Du kanske tycker att 'köra bil' och 'ta körkort' borde vara samma sak. Det är en helt rimlig tanke. Fundera på vad som talar för och emot."*

---

## Varv 7: 18 år får rösta

### 🔴 Röd

```cs
[Theory]
[InlineData(17, false)]
[InlineData(18, true)]
[InlineData(40, true)]
public void Voting_is_allowed_from_18(int age, bool expected)
{
    var allowed = AgeLimits.AllowedFor(age);

    Assert.Equal(expected, allowed.Contains("rösta"));
}
```

### 🟢 Grön

```cs
if (age >= 18)
    allowed.Add("rösta");
```

Kör alla testerna. Hela vägen grönt? Titta nu på metoden. Det står sex `if`-satser i rad, och tre av dem är nästan identiska. Något luktar. 👃 Men vi städar *efter* vi har gjort det sista villkoret.

---

## Varv 8: en ålder kan inte vara negativ

Hittills har vi testat sådant som ska **fungera**. Nu ett felfall: vad ska hända med `-5` år?

### 🔴 Röd

```cs
[Fact]
public void Negative_age_is_refused()
{
    Assert.Throws<ArgumentOutOfRangeException>(() => AgeLimits.AllowedFor(-5));
}
```

När vi väntar oss ett undantag slår vi ihop Act och Assert. Pilen `() =>` är koden som ska krascha, och `Assert.Throws` kontrollerar att det blev just den sortens krasch.

### 🟢 Grön

Överst i metoden lägger vi en vakt som stoppar orimliga åldrar. Sedan .NET 8 finns det två sätt att skriva den.

**Gammal stil:**

```cs
if (age < 0)
    throw new ArgumentOutOfRangeException(nameof(age), "Ålder kan inte vara negativ.");
```

**Modern stil (.NET 8):**

```cs
ArgumentOutOfRangeException.ThrowIfNegative(age);
```

Båda kastar samma sorts undantag. Skillnaden är att den nya raden är kortare, men ger ett standardmeddelande på engelska i stället för ditt eget på svenska. Båda är okej. Vilken väljer du, och varför?

---

## 🧹 Städa: sex nästan likadana `if`

Nu är alla tester gröna, och **nu** får vi städa. Så här ser metoden ut just nu:

```cs
public static List<string> AllowedFor(int age)
{
    if (age < 0)
        throw new ArgumentOutOfRangeException(nameof(age), "Ålder kan inte vara negativ.");

    var allowed = new List<string>();

    if (age >= 15)
        allowed.Add("moped");

    if (age >= 15)
        allowed.Add("EPA-traktor");

    if (age >= 16)
        allowed.Add("övningsköra bil");

    if (age >= 18)
        allowed.Add("ta körkort");

    if (age >= 18)
        allowed.Add("köra bil");

    if (age >= 18)
        allowed.Add("rösta");

    return allowed;
}
```

Det fungerar. Men titta på upprepningen: exakt samma mönster sex gånger, bara siffran och texten skiljer. Det betyder att det inte är **logik**, det är **data**. Och data hör hemma i en tabell.

```cs
public static class AgeLimits
{
    private static readonly (int MinAge, string Activity)[] Rules =
    [
        (15, "moped"),
        (15, "EPA-traktor"),
        (16, "övningsköra bil"),
        (18, "ta körkort"),
        (18, "köra bil"),
        (18, "rösta"),
    ];

    public static List<string> AllowedFor(int age)
    {
        if (age < 0)
            throw new ArgumentOutOfRangeException(nameof(age), "Ålder kan inte vara negativ.");

        return Rules
            .Where(rule => age >= rule.MinAge)
            .Select(rule => rule.Activity)
            .ToList();
    }
}
```

Metoden är nu tre rader, och reglerna står som en läsbar lista. Nästa gång en gräns ändras (och det händer) ändrar du **en siffra** på **ett ställe**.

### Och nu det viktigaste

**Kör alla testerna.**

Är allt grönt? Då vet du, utan att ha tittat på en enda rad logik, att städningen inte förstörde något. Det är hela vitsen med att ha testerna först: du kan göra stora omskrivningar med lugn puls.

Hade du städat utan tester hade du fått sitta och klicka dig igenom programmet och hoppas. 😅

### Clean Code: en tabell i stället för många `if`

> Så här skriver du det rätt enligt Uncle Bob.

```cs
// ❌ Vanligt men repetitivt: samma if sex gånger
if (age >= 15) allowed.Add("moped");
if (age >= 15) allowed.Add("EPA-traktor");
if (age >= 16) allowed.Add("övningsköra bil");

// ✅ Läsbart: reglerna är data, koden är en enda loop
(15, "moped"),
(15, "EPA-traktor"),
(16, "övningsköra bil"),
```

- **DRY**: upprepa inte samma mönster. Lyft ut det som skiljer sig (siffran, texten) och skriv resten en gång.
- **Namngivna tuple-element** (`MinAge`, `Activity`) gör att koden läser som text: `rule.MinAge`, inte `rule.Item1`.
- **Städa först när det är grönt.** Aldrig tvärtom.

---

## Det här hände

| Varv | Test | Villkor vi la till |
|------|------|--------------------|
| 1 | 14 år: ingenting | (inget, bara en tom lista) |
| 2 | 15 år: moped | `age >= 15` |
| 3 | 15 år: EPA | ett till `age >= 15` |
| 4 | 16 år: övningsköra | `age >= 16` |
| 5 | 18 år: ta körkort | `age >= 18` |
| 6 | 18 år: köra bil | ett till `age >= 18` |
| 7 | 18 år: rösta | ett till `age >= 18` |
| 8 | −5 år: felfall | `age < 0` |
| 🧹 | (inga nya) | tabellen ersätter sex `if` |

Åtta test och en städning. Och varje gång har vi *vetat* att koden fungerade.

---

## Vanliga misstag

**1. Du skriver koden först och "lägger till" testerna efteråt.**
Då är det inte TDD, och testerna beskriver bara vad koden råkar göra. Du har aldrig sett dem röda, så du vet inte om de fångar något.

**2. Du hoppar över det röda.**
Kör alltid testet *innan* du skriver koden. Ett test som är grönt direkt har antingen testat fel sak, eller så fanns koden redan.

**3. Du skriver för mycket kod i det gröna steget.**
Skriv bara så mycket att testet blir grönt. Har du lust att lägga till "bara det här också"? Då saknas ett test. Skriv det först.

**4. Du städar medan något är rött.**
Då vet du inte om det är städningen eller din nya kod som gick sönder. Först grönt, sen städa.

**5. Du testar bara en ålder.**
Att `15` funkar säger inget om `14` eller `16`. Gränser behöver värden på båda sidor.

**6. Du blandar ihop flera saker i ett test.**
Ett test bör kontrollera **en** sak. Då vet du exakt vad som gick fel när det blir rött.

---

## Sammanfattning

- Skriv testet först, och se det **misslyckas**.
- Skriv **minsta möjliga kod** som får det grönt.
- **Städa** först när allt är grönt, och kör testerna igen efteråt.
- Ett villkor i taget, och börja med det enklaste fallet.
- Testa **precis under, precis på och långt över** varje gräns.
- Felfall är också krav, och de ska ha egna tester.
- Testerna är ditt skyddsnät. Det är därför du vågar ändra.

---

## Reflektera

1. Varför skrev vi testet **före** koden? Vad hade hänt om vi skrivit hela metoden direkt?
2. Varför testade vi tre åldrar (under, på och över gränsen) och inte bara en?
3. Varför gjorde vi inte tabellen redan i varv 2?
4. Vilket test skulle ha blivit rött om vi skrivit `age > 15` i stället för `age >= 15`?
5. Vad är **inte** med i vår modell? (Tips: körkortstillstånd, prov, handledare.) Är det ett problem för ett enkelt exempel?

---

## Övningar

### 🟢 Grundnivå: en regel till

Bygg exemplet själv från ett tomt projekt, ett varv i taget. **Skriv inte hela koden på en gång.**

Lägg sedan till en ny regel: *Förarbevis för moped klass II kan man få från 15 år.* Skriv testet först, kör det, och skriv sedan koden.

<details>
<summary>💡 Klicka här för ett lösningsförslag</summary>

Din lösning kan se annorlunda ut och ändå vara helt korrekt!

Testet (rött först):

```cs
[Theory]
[InlineData(14, false)]
[InlineData(15, true)]
[InlineData(40, true)]
public void Moped_class_II_certificate_is_allowed_from_15(int age, bool expected)
{
    var allowed = AgeLimits.AllowedFor(age);

    Assert.Equal(expected, allowed.Contains("förarbevis moped klass II"));
}
```

Koden (grönt): en ny rad i tabellen.

```cs
(15, "förarbevis moped klass II"),
```

Det är fördelen med tabellen: en ny regel är en ny rad, inte en ny `if`-sats.

</details>

### 🟡 Mellannivå: orimliga åldrar

Idag godkänner programmet `AllowedFor(500)`. Ingen är 500 år. Bestäm en rimlig högsta ålder och skriv testet först. Fundera på vad som är ett bra värde, och var det ska ligga i koden.

<details>
<summary>💡 Klicka här för ett lösningsförslag</summary>

Din lösning kan se annorlunda ut och ändå vara helt korrekt!

Testet:

```cs
[Theory]
[InlineData(-1)]
[InlineData(151)]
public void Impossible_age_is_refused(int age)
{
    Assert.Throws<ArgumentOutOfRangeException>(() => AgeLimits.AllowedFor(age));
}
```

Koden: ett namngivet värde i stället för en "magisk siffra".

```cs
private const int MaxAge = 150;

public static List<string> AllowedFor(int age)
{
    if (age < 0 || age > MaxAge)
        throw new ArgumentOutOfRangeException(nameof(age), "Ålder måste vara mellan 0 och 150.");

    return Rules
        .Where(rule => age >= rule.MinAge)
        .Select(rule => rule.Activity)
        .ToList();
}
```

Att siffran 150 är en egen `const` med ett namn gör att alla förstår *vad* den är, och att du kan ändra den på ett ställe.

</details>

### 🔴 Utmaning: hur länge till?

Skriv en ny metod `YearsUntilNextRight(int age)` som svarar på: *hur många år dröjer det tills du får göra något nytt?* Den ska ge `null` om det inte kommer något mer. Till exempel: 14 år ger `1` (moped vid 15), 16 år ger `2` (körkort vid 18), 18 år ger `null`.

Börja som vanligt med det enklaste testet. Vilket är det?

<details>
<summary>💡 Klicka här för ett lösningsförslag</summary>

Din lösning kan se annorlunda ut och ändå vara helt korrekt!

Testerna:

```cs
[Theory]
[InlineData(14, 1)]
[InlineData(15, 1)]
[InlineData(16, 2)]
[InlineData(17, 1)]
public void Years_until_next_right(int age, int expectedYears)
{
    Assert.Equal(expectedYears, AgeLimits.YearsUntilNextRight(age));
}

[Fact]
public void Nothing_more_to_wait_for_at_18()
{
    Assert.Null(AgeLimits.YearsUntilNextRight(18));
}
```

Koden använder tabellen vi redan har:

```cs
public static int? YearsUntilNextRight(int age)
{
    var upcoming = Rules
        .Where(rule => rule.MinAge > age)
        .Select(rule => rule.MinAge)
        .ToList();

    return upcoming.Count == 0 ? null : upcoming.Min() - age;
}
```

Bra jobbat om du kom hit. Det visar att tabellen var en bra idé: du kunde återanvända den utan att ändra den. 💪

</details>

### 💬 Bonus: byt kod med ett annat par

Byt kod med ett annat par. Era uppgifter:

- **Magiska siffror:** finns det siffror som borde ha ett namn?
- **Namngivning:** förstår du vad testerna gör utan att läsa koden?
- **Felhantering:** kraschar programmet vid oväntad indata?
- **Kommentarer:** förklarar de *varför*, inte bara *vad*?
- **Rytmen:** kan ni se i testerna att de skrevs ett i taget?

---

## Nu är det din tur 🕵️

Vill du träna rytmen på något annat än åldrar? Tomtens pepparkaksburk är tom, och sju misstänkta har sex ledtrådar att bevisa sig oskyldiga mot. Du löser fallet med testerna först, och du får testa **kombinationer** av booleans.

👉 [Julmysteriet: vem tog pepparkakorna?](../exercises/julmysteriet_pepparkaketjuven.md)

---

## Du klarar det här

TDD känns krångligt de första gångerna. Det är normalt. Du tränar upp en ny vana: att tänka på *vad du vill ha* innan du tänker på *hur du gör det*.

Det kan kännas långsamt ett tag, och sen vänder det. Plötsligt vågar du ändra kod du annars aldrig hade rört, för du vet att testerna tar emot dig.

Du tog första steget idag. Snyggt jobbat! 💛

*Koda vilt.*

---

Av Marcus Ackre Medina · Nion Education · marcus.medina@nionit.com
