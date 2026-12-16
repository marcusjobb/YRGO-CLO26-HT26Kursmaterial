# 🕵️ Jaga den flaky testet: Spöket i maskinen

Det är en mörk kväll på nissekontoret. Testerna har varit gröna hela veckan. Nu är ett rött.

Nisse Bosse: "Det funkar på min dator."
Nisse Tore: "Jag ändrade ingenting."
Gunilla, kvalitetschefen: "Kör om det."

Du kör om. Grönt. Du kör igen. Rött. Grönt. Grönt. Rött.

Det finns ett spöke i maskinen. Din uppgift är att hitta det, och att fånga det.

![Ett test som blinkar rött och grönt som en klocka](../lectures/images/flaky_klocka.png)

> 🟢 **Nivå:** grön. Du behöver ha läst `testtackning_och_flaky_tests.md` eller sett måndagens sista föreläsning. Börja med 🟢, resten är extra.

(Taylor Swift har en låt som heter *Shake It Off*. Ett flaky test gör tvärtom: det skakar aldrig av sig något, det bara blinkar.)

![Tomten som skakar av sig ett blinkande test](../lectures/images/tomte_shake_it_off.png)

---

## Förberedelser

Du fortsätter i samma testprojekt som tidigare. Lägg till två klasser i `Verkstaden` (en ny fil `Flaky.cs`). De är **medvetet dåliga**:

```csharp
namespace Verkstaden;

public class BadCountdown
{
    public int DaysToChristmasEve()
    {
        DateTime today = DateTime.Now.Date;
        DateTime eve = new(today.Year, 12, 24);
        return (eve - today).Days;
    }
}

public class BadRaffle
{
    public string Draw(IReadOnlyList<string> names) => names[Random.Shared.Next(names.Count)];
}
```

`FixedClock` och `Countdown` från exemplet `verkstaden_tid_och_testtackning.md` behöver du också. Har du gjort måndagens exempel finns de redan.

---

## 🟢 Varv 1: skriv testet som alla skriver

Skapa `FlakyTests.cs`. Skriv ett test för `BadCountdown`: den 21 december ska nedräkningen svara **3** dagar kvar.

```csharp
Assert.Equal(3, new BadCountdown().DaysToChristmasEve());
```

**Förutsäg först:** blir testet grönt eller rött **idag**? Och imorgon? Och den 21 december? Kör sedan.

<details>
<summary>Lösningsförslag</summary>

```csharp
public class FlakyTests
{
    [Fact]
    public void BadCountdown_On21December_Returns3()
    {
        Assert.Equal(3, new BadCountdown().DaysToChristmasEve());
    }
}
```

Testet är grönt **bara på just den 21 december** (och rött alla andra dagar). Idag, den 22 december, blir det `Expected: 3, Actual: 2`: det är den 22 och det är 2 dagar kvar. Testet beror på klockan, och klockan går.

Kör du övningen en annan dag får du ett annat `Actual`, men det är lika rött.

</details>

---

## 🟢 Varv 2: vem är spöket?

Titta på `BadCountdown`. Vilken **rad** är spöket? Förklara med två meningar varför det går att ha ett test som blir rött i morgon utan att någon ändrat en enda rad kod.

<details>
<summary>Lösningsförslag</summary>

Raden `DateTime today = DateTime.Now.Date;`. Klassen frågar själv vad klockan är, och svaret är olika varje dag. Testet kan inte styra det, så testets resultat beror på något utanför både testet och koden: **kalendern.**

</details>

---

## 🟢 Varv 3: fånga spöket

Skriv om nedräkningen så att den **tar emot klockan utifrån** i stället för att fråga efter den. Det är samma Dependency Injection som du gjorde med AI-klienten.

Du behöver inte skriva något nytt: använd `Countdown` och `FixedClock` som du redan har. Skriv ett test som sätter klockan till den 21 december klockan 10:00 och kollar att svaret är 3, samt ett som sätter den till julafton och kollar att svaret är 0.

<details>
<summary>Lösningsförslag</summary>

```csharp
[Fact]
public void Countdown_21December_Returns3()
{
    var countdown = new Countdown(new FixedClock(new DateTime(2026, 12, 21, 10, 0, 0)));
    Assert.Equal(3, countdown.DaysToChristmasEve());
}

[Fact]
public void Countdown_OnChristmasEve_Returns0()
{
    var countdown = new Countdown(new FixedClock(new DateTime(2026, 12, 24, 23, 59, 0)));
    Assert.Equal(0, countdown.DaysToChristmasEve());
}
```

Nu är testerna gröna **vilken dag du än kör dem**. Klockan står stilla, precis så som vi bestämt. Notera att det andra testet använder 23:59, för att visa att klockslaget inte spelar någon roll: det är dagen som räknas.

</details>

---

## 🟢 Varv 4: slumpens spöke

Det andra spöket är `BadRaffle`. Skriv ett test som ropar upp att den första i listan `["Greta", "Olle", "Kalle"]` vinner:

```csharp
Assert.Equal("Greta", new BadRaffle().Draw(names));
```

Kör det **sex gånger** i rad (`dotnet test --filter BadRaffle`). Skriv upp hur många gånger det blev grönt.

**Förutsäg:** ungefär hur ofta ska det bli grönt? Tre namn, ett slumpmässigt val.

<details>
<summary>Lösningsförslag</summary>

```csharp
[Fact]
public void BadRaffle_FirstNameWins()
{
    var names = new[] { "Greta", "Olle", "Kalle" };
    Assert.Equal("Greta", new BadRaffle().Draw(names));
}
```

Ungefär **var tredje** gång blir det grönt (en chans på tre), men inte exakt: slumpen är inte ett schema. Några gånger i rad kan det bli rött, och någon gång två gröna i rad. Det är precis det som gör flaky tests så retsamma: du kan inte säga att de är trasiga, bara att de är opålitliga.

</details>

---

## 🟡 Varv 5: efter julafton

Nedräkningen har ett fel som ingen testat: **efter julafton**. Den 25 december svarar `Countdown` `-1`. Det ska vara antalet dagar till **nästa** julafton.

Gör det med TDD:

1. Skriv testet: klockan står på den 25 december 2026, nedräkningen ska svara **364** (till den 24 december 2027).
2. Kör det. Det blir rött av rätt skäl: `Expected: 364, Actual: -1`.
3. Rätta `Countdown` (eller skriv en kopia, till exempel `CountdownNextYear`) så att den räknar till nästa år när dagen redan passerat.

<details>
<summary>Lösningsförslag</summary>

```csharp
public class Countdown(TimeProvider clock)
{
    public int DaysToChristmasEve()
    {
        DateTime today = clock.GetLocalNow().DateTime.Date;
        DateTime eve = new(today.Year, 12, 24);

        if (today > eve)
            eve = eve.AddYears(1);

        return (eve - today).Days;
    }
}
```

```csharp
[Fact]
public void DaysToChristmasEve_OnThe25th_CountsToNextYear()
{
    var countdown = new Countdown(new FixedClock(new DateTime(2026, 12, 25, 8, 0, 0)));
    Assert.Equal(364, countdown.DaysToChristmasEve());
}
```

Här såg du också något värdefullt: det är *för att* klockan går att styra som du överhuvudtaget kan testa den 25 december. Med `DateTime.Now` hade du fått vänta ett år på att testet skulle kunna köras.

</details>

---

## 🔴 Varv 6: slumpen på kommando

Skriv om `BadRaffle` till `Raffle` så att den **tar emot** hur man väljer index i stället för att själv slumpa:

```csharp
public class Raffle(Func<int, int> pickIndex)
{
    // Draw(names) ska använda pickIndex(names.Count) för att välja index
}
```

Skriv ett test där "slumpen" alltid väljer index 2 och förvänta dig `"Kalle"`. I programmet skickar du in `Random.Shared.Next`. I testet skickar du in något som du bestämt i förväg.

<details>
<summary>Lösningsförslag</summary>

```csharp
public class Raffle(Func<int, int> pickIndex)
{
    public string Draw(IReadOnlyList<string> names) => names[pickIndex(names.Count)];
}
```

```csharp
[Fact]
public void Raffle_WithAFixedPick_AlwaysGivesTheSameWinner()
{
    var raffle = new Raffle(count => 2);   // "slumpen" är bestämd i förväg
    Assert.Equal("Kalle", raffle.Draw(["Greta", "Olle", "Kalle"]));
}
```

I programmet: `new Raffle(Random.Shared.Next)`. Metoden `Next(int maxValue)` har exakt rätt form (tar ett tal, ger ett tal), så den kan skickas in som den är.

Du kan ha löst det med ett eget interface (`IRandom`) eller genom att skicka in ett färdigt `Random` med ett fast frö (`new Random(42)`). Båda går. Delegaten är bara den kortaste vägen.

</details>

---

## Och sedan då?

Varv 1 till 4 räcker som tisdagens flaky-övning. Skriv gärna i din logg vilken sorts spöke du tyckte var värst, tiden eller slumpen. Imorgon, onsdag, är det tenta och sedan en pipeline som ska köra testerna åt oss, så att ingen behöver komma ihåg att göra det.

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
