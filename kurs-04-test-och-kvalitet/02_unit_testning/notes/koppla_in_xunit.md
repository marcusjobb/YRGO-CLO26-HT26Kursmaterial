# Koppla in xUnit: ett testprojekt bredvid din kod

Tomten har skrivit en kalender, `TomtensKalender`. Nu vill han veta att den räknar rätt, varje gång, utan att själv sitta och räkna dagar. Då behöver han ett **testprojekt**.

Ett testprojekt är ett eget projekt i samma solution. Det har tre saker:

1. **xUnit**, ramverket som kör testerna.
2. En **referens** till projektet som ska testas, så att testerna ser din kod.
3. Ett namn som slutar på `.Tests`, så att alla förstår vad det är.

```mermaid
flowchart LR
    Tests["TomtensKalender.Tests<br/>(xUnit)"] -->|referens| App["TomtensKalender<br/>(din kod)"]
```

Pilen går bara åt ett håll. Testerna känner till koden, men koden vet ingenting om testerna.

Välj det verktyg du använder och öppna bara den rutan.

<details>
<summary><strong>Visual Studio</strong></summary>

**1. Skapa testprojektet**

1. Högerklicka på **solution** i Solution Explorer → **Add** → **New Project…**
2. Sök på `xunit` och välj **xUnit Test Project** (C#).
3. Namn: `TomtensKalender.Tests`. Låt det ligga i samma mapp som solution.
4. Framework: **.NET 10**. Klicka **Create**.

**2. Koppla referensen**

1. Högerklicka på **Dependencies** under `TomtensKalender.Tests` → **Add Project Reference…**
2. Bocka i `TomtensKalender` → **OK**.

**3. Kör testerna**

1. Menyn **Test** → **Test Explorer**.
2. Klicka **Run All**.

</details>

<details>
<summary><strong>JetBrains Rider</strong></summary>

**1. Skapa testprojektet**

1. Högerklicka på **solution** i Solution Explorer → **Add** → **New Project…**
2. Välj **Unit Test Project** till vänster och välj **xUnit** som testramverk.
3. Namn: `TomtensKalender.Tests`. Framework: **net10.0**. Klicka **Create**.

**2. Koppla referensen**

1. Högerklicka på **Dependencies** under `TomtensKalender.Tests` → **Add Reference…**
2. Bocka i `TomtensKalender` → **Add**.

**3. Kör testerna**

- Klicka på den gröna ikonen i marginalen bredvid en testklass eller en testmetod, eller
- högerklicka på solution → **Run Unit Tests**.

Resultatet syns i fönstret **Unit Tests**.

</details>

<details>
<summary><strong>VS Code (C# Dev Kit)</strong></summary>

**1. Skapa testprojektet**

1. `Ctrl+Shift+P` → **.NET: New Project…**
2. Välj **xUnit Test Project**.
3. Namn: `TomtensKalender.Tests`. Välj mappen där solution ligger.

**2. Koppla referensen**

1. Högerklicka på `TomtensKalender.Tests` i **Solution Explorer** (längst ner i Explorer-panelen) → **Add Project Reference**.
2. Välj `TomtensKalender`.

**3. Kör testerna**

1. Öppna **Testing** i sidopanelen (ikonen som ser ut som en E-kolv).
2. Klicka **Run Tests** (dubbelpilen högst upp).

</details>

<details>
<summary><strong>Terminalen (fungerar överallt)</strong></summary>

Stå i mappen där solution-filen ligger (`.sln` eller `.slnx`).

```bash
# 1. Skapa testprojektet
dotnet new xunit -n TomtensKalender.Tests -f net10.0

# 2. Lägg till det i solution
dotnet sln add TomtensKalender.Tests

# 3. Koppla referensen: testerna ska se kalendern
dotnet add TomtensKalender.Tests reference TomtensKalender

# 4. Kör testerna
dotnet test
```

</details>

## Första testet

Mallen skapar en fil som heter `UnitTest1.cs`. Byt namn på den till `DaysUntilChristmasEve.cs` och skriv:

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

**Förutsäg innan du kör:** blir det rött eller grönt? Skriv ner din gissning. Kör sedan.

Lägg märke till att testnamnet är ett påstående. Läser du testrapporten högt låter den som tomtens regel: *"Days until Christmas Eve is zero on Christmas Eve."*

## När det inte fungerar

| Det här händer | Det betyder oftast |
|---|---|
| `The type or namespace name 'TomtensKalender' could not be found` | Referensen saknas. Gör steg 2 igen. |
| `No test is available` | Klassen eller metoden är inte `public`, eller `[Fact]` saknas. |
| Testet syns inte i testfönstret | Bygg om solution en gång (`Ctrl+Shift+B` eller `dotnet build`). |
| `NU1201: Project … is not compatible with net8.0` | Testprojektet har ett äldre framework än koden. Sätt båda till .NET 10. |

## 🟢 Prova själv

1. 🟢 Skapa ett testprojekt till ett av dina egna gamla projekt från kurs 3. Det räcker att `dotnet test` går grönt med ett enda test.
2. 🟡 Skriv ett test som du *vet* går rött. Kör det. Läs felmeddelandet: vad förväntades, vad blev det?
3. 🔴 Lägg till ett andra testprojekt i samma solution. Fungerar `dotnet test` för båda på en gång?

<details>
<summary>Lösningsförslag</summary>

1. Följ stegen för ditt verktyg ovan, men byt `TomtensKalender` mot namnet på ditt projekt. Ett minsta test:

   ```csharp
   public class Smoke
   {
       [Fact]
       public void One_plus_one_is_two() => Assert.Equal(2, 1 + 1);
   }
   ```

2. Ändra `Assert.Equal(2, 1 + 1)` till `Assert.Equal(3, 1 + 1)`. Felet säger `Expected: 3` och `Actual: 2`. Ordningen spelar roll: det förväntade värdet står först.

3. Ja. `dotnet test` på solution kör alla testprojekt i den och skriver en rad per projekt.

</details>

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
