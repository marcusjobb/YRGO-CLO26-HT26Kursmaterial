# Skriv facit först: röd, grön, blå (TDD)

> **Läs gärna först:** [Koppla in xUnit](koppla_in_xunit.md) om du inte har ett testprojekt än.
> Den här texten hör ihop med föreläsningen `../lectures/22_rod_gron_bla_live_marp.md`. Du hittar samma lönemaskin där, men här får du tid att läsa i din egen takt.

Tomten betalar sina nissar varje fredag, och i år har han fått en ny lönemaskin. Ingen vet om den räknar rätt. Det ska vi ta reda på, med ett arbetssätt som heter **TDD**.

**TDD** står för *Test-Driven Development*, alltså testdriven utveckling. Det betyder att du skriver **testet innan koden**. Det låter bakvänt. Läs vidare så ser du varför det fungerar.

---

## Reglerna i lönemaskinen

- Varje nisse får **20 kr per timme**.
- Allt över **40 timmar** i veckan är övertid, och övertiden betalas med **1,5 gånger** timlönen.

Tre nissar jobbade så här den här veckan:

| Nisse | Timmar |
|---|---|
| Pelle | 40 |
| Bosse | 45 |
| Tjalle | 0 |

## Steg 1: skriv utdatabandet

Innan du skriver en enda rad kod: ta papper och penna och skriv ner vad varje nisse ska ha i lön. Det är ditt **facit**.

| Nisse | Räkning | Lön |
|---|---|---|
| Pelle | 40 × 20 | **800 kr** |
| Bosse | 40 × 20 + 5 × 30 | **950 kr** |
| Tjalle | 0 × 20 | **0 kr** |

Två vanliga fel: **1 350 kr** (övertidssats på *alla* 45 timmar) och **900 kr** (övertiden glöms). Båda ser rimliga ut, och det är det som är problemet. Om du bara tittar på programmets svar och nickar, då slinker de igenom.

Kent Beck, som gjorde TDD känt, har berättat att han som barn läste en programmeringsbok från bandtiden. Där stod att man skulle skriva ner det utdataband man väntade sig *innan* man programmerade. Det är precis det du just gjorde.

## Röd, grön, blå

TDD går i små varv:

| Färg | Du gör | Du frågar dig |
|---|---|---|
| 🔴 **Röd** | Skriver ett test. Det ska **falla**. | Faller det av **rätt skäl**? |
| 🟢 **Grön** | Skriver **så lite kod som möjligt** så att testet går igenom. | Är alla tester gröna? |
| 🔵 **Blå** | Städar koden utan att ändra vad den gör. | Är allt **fortfarande** grönt? |

Sedan börjar du om med nästa test. Ett varv tar några minuter.

## Steg 2: 🔴 första testet

Skapa projekten på samma sätt som i `koppla_in_xunit.md`. Skriv sedan testet för Pelle:

```csharp
[Fact]
public void Pays_800_for_40_hours_at_20()
{
    // Arrange
    decimal hours = 40, rate = 20;

    // Act
    var pay = ElfPayroll.WeeklyPay(hours, rate);

    // Assert
    Assert.Equal(800m, pay);
}
```

Metoden finns inte än. Skapa den, men så att den **ger fel svar**:

```csharp
public static decimal WeeklyPay(decimal hours, decimal hourlyRate)
{
    return 0;
}
```

Kör testet. Du ska se något i stil med `Expected: 800, Actual: 0`. Det är **rött av rätt skäl**: testet säger vad som är fel, i stället för att krascha.

> Använd inte `throw new NotImplementedException();` här. Då kraschar testet, och du får inget svar om vad som skiljer.

## Steg 3: 🟢 så lite kod som möjligt

```csharp
public static decimal WeeklyPay(decimal hours, decimal hourlyRate)
{
    return hours * hourlyRate;
}
```

Grönt. Är koden färdig? Nej, men vi har bara ett test, och koden gör precis det testet kräver. Det är meningen.

## Steg 4: 🔴 Bosse och övertiden

```csharp
[Fact]
public void Pays_950_for_45_hours_at_20()
{
    Assert.Equal(950m, ElfPayroll.WeeklyPay(45, 20));
}
```

Förutsäg innan du kör: vad står det efter `Actual:`? (Det blir `900`, eftersom övertiden saknas.) Laga koden:

```csharp
public static decimal WeeklyPay(decimal hours, decimal hourlyRate)
{
    var overtime = hours > 40 ? hours - 40 : 0;
    var regular = hours - overtime;

    return regular * hourlyRate + overtime * hourlyRate * 1.5m;
}
```

Kör **alla** tester. Båda gröna? Då har du lagat utan att förstöra något som redan fungerade. Det är därför du sparar testerna.

## Steg 5: kanterna

Buggar bor vid **kanterna**: där en regel slår på, där indata är tom, och där indata är nonsens. Lägg till tre tester:

| Test | Förväntat | Vilken sorts kant |
|---|---|---|
| `0` timmar (Tjalle) | `0` | tomt |
| `41` timmar | `830` | regeln slår på: första övertidstimmen |
| `-5` timmar | `ArgumentOutOfRangeException` | nonsens |

Fundera: vilka av dem är röda med koden du har? Det sista är rött, för ingen kontrollerar minustimmar än. Laga det med en **vakt**:

```csharp
if (hours < 0)
    throw new ArgumentOutOfRangeException(
        nameof(hours), "Ingen kan jobba minus timmar.");
```

Testet för felet skriver du med `Assert.Throws`:

```csharp
[Fact]
public void Refuses_negative_hours()
{
    Assert.Throws<ArgumentOutOfRangeException>(
        () => ElfPayroll.WeeklyPay(-5, 20));
}
```

## Steg 6: 🔵 städa

Siffrorna `40` och `1.5m` betyder något, men det syns inte. Ge dem namn:

```csharp
private const decimal RegularHours = 40m;
private const decimal OvertimeFactor = 1.5m;
```

Kör alla tester igen. Fortfarande gröna? Då fick du städa utan att vara rädd. **Det är det blå steget värt**: du vågar förbättra koden, eftersom testerna säger till om du råkar förstöra något.

---

## Samma test med många värden: `[Theory]`

Titta på våra tester för `0`, `40`, `41` och `45` timmar. De ser nästan likadana ut, bara siffrorna skiljer. Då kan du slå ihop dem till **ett** test med flera rader facit:

```csharp
[Theory]
[InlineData(0, 0)]
[InlineData(40, 800)]
[InlineData(41, 830)]
[InlineData(45, 950)]
public void Pays_the_right_amount(decimal hours, decimal expected)
{
    var pay = ElfPayroll.WeeklyPay(hours, 20);

    Assert.Equal(expected, pay);
}
```

- `[Theory]` betyder *ett test, många fall*. Varje `[InlineData]` är ett fall, och siffrorna matas in som parametrar.
- Blir ett fall rött står det vilket värde som föll.
- Använd `[Fact]` när du testar **en** sak (till exempel felet för `-5`), och `[Theory]` när samma regel ska prövas med många värden.

## Att testa listor

Tomten sparar önskningar i en `List<string>`. Reglerna: tomma önskningar sparas inte, samma önskning två gånger räknas en gång (stor eller liten bokstav spelar ingen roll), och önskningarna ligger kvar i den ordning de kom.

```csharp
[Fact]
public void Added_wish_ends_up_in_the_list()
{
    // Arrange
    var list = new WishList();

    // Act
    var added = list.Add("Cykel");

    // Assert
    Assert.True(added);
    Assert.Single(list.Wishes);
    Assert.Contains("Cykel", list.Wishes);
}
```

För listor har xUnit egna kontroller:

| Assert | Kollar |
|---|---|
| `Assert.Empty(lista)` | att listan är tom |
| `Assert.Single(lista)` | att den har exakt ett element |
| `Assert.Contains(x, lista)` | att `x` finns någonstans i listan |
| `Assert.Equal(förväntad, lista)` | att alla element och ordningen stämmer |

Kanterna för en lista är: **tom**, **ett element**, **dubblett**, **ordning** och **null eller tom text** som nytt element. Det sista testar du smidigt med en `[Theory]`:

```csharp
[Theory]
[InlineData(null)]
[InlineData("")]
[InlineData("   ")]
public void Empty_wishes_are_refused(string? wish)
{
    var list = new WishList();

    var added = list.Add(wish);

    Assert.False(added);
    Assert.Empty(list.Wishes);
}
```

Och klassen som patchar det (grönt):

```csharp
namespace Nissar;

public class WishList
{
    private readonly List<string> _wishes = [];

    public int Count => _wishes.Count;
    public IReadOnlyList<string> Wishes => _wishes;

    public bool Add(string? wish)
    {
        if (string.IsNullOrWhiteSpace(wish))
            return false;

        var clean = wish.Trim();

        if (_wishes.Contains(clean, StringComparer.OrdinalIgnoreCase))
            return false;

        _wishes.Add(clean);
        return true;
    }
}
```

---

## Kalender-katan: skottår

Måndagens kalender räknade dagar till julafton, men bara i år. Kunden vill att den räknar mot **nästa** julafton, även över ett skottår. Skriv facit först:

| Idag är det | Dagar kvar |
|---|---|
| 24 december 2026 | 0 |
| 25 december 2026 | 364 |
| 25 december 2027 | **365** (29 februari 2028 ligger emellan) |
| 1 mars 2028 | 298 |

Fyra rader facit passar perfekt för en `[Theory]`. Eftersom `DateOnly` inte går att skriva i `[InlineData]` tar testet år, månad och dag som tal:

```csharp
[Theory]
[InlineData(2026, 12, 24, 0)]
[InlineData(2026, 12, 25, 364)]
[InlineData(2027, 12, 25, 365)]
[InlineData(2028, 3, 1, 298)]
public void Counts_days_to_the_next_Christmas_Eve(
    int year, int month, int day, int expected)
{
    // Arrange
    var today = new DateOnly(year, month, day);

    // Act
    var days = ChristmasCalendar.DaysUntilChristmasEve(today);

    // Assert
    Assert.Equal(expected, days);
}
```

Med måndagens metod blir rad 2, 3 och 4 röda (`Actual: -1` och liknande). Den snabba fixen `365 - (...)` gissar att året alltid har 365 dagar, och den klarar rad 2 men faller på rad 3. Det är skottårsfällan. Använd i stället `DayNumber`, som räknar skottdagen åt dig, och plocka ut en tydligt namngiven hjälpmetod i den blå fasen:

```csharp
public static int DaysUntilChristmasEve(DateOnly today)
{
    var christmasEve = NextChristmasEve(today);

    return christmasEve.DayNumber - today.DayNumber;
}

private static DateOnly NextChristmasEve(DateOnly today)
{
    var thisYear = new DateOnly(today.Year, 12, 24);

    return today > thisYear
        ? new DateOnly(today.Year + 1, 12, 24)
        : thisYear;
}
```

Fun fact: det fanns en gång en **30 februari**. Sverige hade en år 1712.

---

## Ett grönt test bevisar inte att koden är rätt

Tomtens nisse försökte fuska:

```csharp
public static decimal WeeklyPay(decimal hours, decimal hourlyRate)
{
    if (hours == 45) return 950;
    return hours * hourlyRate;
}
```

Testet för Bosse (45 timmar) är 🟢. Men maskinen är fel. Testet för 41 timmar visar det direkt: det ger `820` i stället för `830`.

**Lärdomen:** ett grönt test visar bara att koden klarar *det testet*. Ett rött test kan däremot bevisa att koden är fel. Därför behöver du flera fall, och framför allt kanterna.

## Kontrollfråga till varje test

Ställ den här frågan till varje test du skriver, och till varje test som en AI skriver åt dig:

> **Vad händer med det här testet om jag sätter tillbaka buggen?**

Blir det inte rött är testet dekoration. Du kan prova själv: ändra `RegularHours` till `41m` eller `OvertimeFactor` till `1.0m` och se vilket test som faller. Blir *inget* rött saknas ett test.

## Ett varv, som en kladdkaka

TDD är som att smaka på kladdkakssmeten innan du tror att kakan är klar. Du bestämmer hur den *ska* smaka först. Sedan bakar du tills den gör det. Annars har du bara en kaka som du *tycker* är bra, för att du gjorde den själv.

---

## Hela koden

Klassen:

```csharp
namespace Nissar;

public static class ElfPayroll
{
    private const decimal RegularHours = 40m;
    private const decimal OvertimeFactor = 1.5m;

    public static decimal WeeklyPay(decimal hours, decimal hourlyRate)
    {
        if (hours < 0)
            throw new ArgumentOutOfRangeException(nameof(hours), "Ingen kan jobba minus timmar.");

        var regular = Math.Min(hours, RegularHours);
        var overtime = Math.Max(hours - RegularHours, 0m);

        return regular * hourlyRate + overtime * hourlyRate * OvertimeFactor;
    }
}
```

Testerna:

```csharp
using Nissar;

namespace Nissar.Tests;

public class ElfPayrollTests
{
    [Fact]
    public void Pays_800_for_40_hours_at_20()
    {
        // Arrange
        decimal hours = 40, rate = 20;

        // Act
        var pay = ElfPayroll.WeeklyPay(hours, rate);

        // Assert
        Assert.Equal(800m, pay);
    }

    [Fact]
    public void Pays_950_for_45_hours_at_20()
    {
        Assert.Equal(950m, ElfPayroll.WeeklyPay(45, 20));
    }

    [Fact]
    public void Pays_nothing_for_zero_hours()
    {
        Assert.Equal(0m, ElfPayroll.WeeklyPay(0, 20));
    }

    [Fact]
    public void Pays_cheaper_overtime_from_hour_41()
    {
        Assert.Equal(830m, ElfPayroll.WeeklyPay(41, 20));
    }

    [Fact]
    public void Refuses_negative_hours()
    {
        Assert.Throws<ArgumentOutOfRangeException>(() => ElfPayroll.WeeklyPay(-5, 20));
    }
}
```

## Nu är det din tur

- **Onsdag:** 🔎 *Vänd på det*: utred tre misstänkta metoder och bevisa vem som har en bugg (`../exercises/vand_pa_det.md`).
- **Torsdag:** 🥨 *Pepparkaksbageriet*: hela 🔴🟢🔵 på egen hand (`../exercises/tdd_pepparkaksbageriet.md`).

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
