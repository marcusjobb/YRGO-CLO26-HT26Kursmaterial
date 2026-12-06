# Tomtens kalender: startkoden

Tomten har skrivit en liten kalender som räknar dagar till julafton. Du får den färdig, så att du kan öva på att **testa** den.

Den här filen hör ihop med `koppla_in_xunit.md`: där kopplar du in testprojektet, här är koden som ska testas.

## 1. Skapa projekten

Stå i en tom mapp och kör (fungerar överallt, och du kan göra samma sak i din IDE):

```bash
dotnet new sln -n TomtensKalender
dotnet new classlib -n TomtensKalender -f net10.0
```

Ta bort den tomma filen `Class1.cs` i projektet `TomtensKalender`.

## 2. Klassen

Skapa filen `ChristmasCalendar.cs` i projektet `TomtensKalender`:

```csharp
namespace TomtensKalender;

public static class ChristmasCalendar
{
    public static int DaysUntilChristmasEve(DateOnly today)
    {
        var christmasEve = new DateOnly(today.Year, 12, 24);
        return christmasEve.DayNumber - today.DayNumber;
    }
}
```

- `DateOnly` är ett datum utan klockslag.
- `DayNumber` är dagens löpnummer, så vi kan subtrahera två datum och få antal dagar emellan.

## 3. Testprojektet och första testet

Följ `koppla_in_xunit.md` (steg 1–3) för att skapa `TomtensKalender.Tests`. Skriv sedan i `DaysUntilChristmasEve.cs`:

```csharp
using TomtensKalender;

namespace TomtensKalender.Tests;

public class DaysUntilChristmasEve
{
    [Fact]
    public void Is_zero_on_Christmas_Eve()
    {
        // Arrange
        var today = new DateOnly(2026, 12, 24);

        // Act
        var days = ChristmasCalendar.DaysUntilChristmasEve(today);

        // Assert
        Assert.Equal(0, days);
    }
}
```

**Förutsäg innan du kör:** blir det rött eller grönt?

## 🟢 Prova själv

1. 🟢 Skriv ett andra test: den 7 december 2026 är det 17 dagar kvar. Blir det grönt?
2. 🟡 Skriv ett test för **den 25 december**. Vad förväntar du dig? Kör det. Vad blev det, och är det rimligt?
3. 🔴 Kunden vill räkna mot *nästa* julafton. Skriv ett test som säger att **den 25 december 2026** ger **364** dagar. Se det bli rött, och laga sedan metoden.

<details>
<summary>Lösningsförslag</summary>

1. Ja, 24 − 7 = 17:

   ```csharp
   [Fact]
   public void Is_17_on_7_December_2026()
   {
       var today = new DateOnly(2026, 12, 7);
       var days = ChristmasCalendar.DaysUntilChristmasEve(today);
       Assert.Equal(17, days);
   }
   ```

2. Koden ger ett **negativt tal** (`-1`), eftersom julafton i år redan har varit. Är det vad kunden vill? Troligen inte: kalendern borde räkna mot *nästa* julafton. Det är precis vad testet visar. 🎄

3. Från den 25 december 2026 till den 24 december 2027 är det 364 dagar (2027 är inget skottår). Testet blir rött (`-1`). Laga metoden så att den väljer *nästa* julafton:

   ```csharp
   public static int DaysUntilChristmasEve(DateOnly today)
   {
       var christmasEve = new DateOnly(today.Year, 12, 24);

       if (today > christmasEve)
           christmasEve = new DateOnly(today.Year + 1, 12, 24);

       return christmasEve.DayNumber - today.DayNumber;
   }
   ```

   Kör alla tester igen. Fortfarande 🟢 för de första? Då har du lagat utan att förstöra något. ✅

</details>

> Det här är nedräkningen vi kommer tillbaka till på onsdag, när vi gör TDD.

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
