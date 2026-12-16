# Testtäckning och flaky tests: hur mycket testas, och varför blinkar testet?

> Den här texten hör ihop med måndagens sista föreläsning och övningen `jaga_den_flaky_testet.md`. Du kan läsa den utan bildspelet.

Två frågor som alla som skriver tester ställer förr eller senare:

1. **"Hur mycket av min kod har jag egentligen testat?"** (testtäckning)
2. **"Varför blir det här testet rött ibland, fast jag inte ändrat något?"** (flaky tests)

---

## Del 1: testtäckning

![En snötäcke som bara täcker halva presenthögen](../lectures/images/tackning_snotacke.png)

**Testtäckning** (på engelska *code coverage*) är ett mått på hur stor del av koden som **har körts** när testerna gick. Täckning 80 % betyder att 80 % av raderna kördes minst en gång.

I .NET mäter man det med **coverlet**, som redan följer med när du skapar ett xUnit-projekt (`coverlet.collector` i `.csproj`-filen). Du kör:

```bash
dotnet test --collect:"XPlat Code Coverage"
```

Då skapas en fil som heter `coverage.cobertura.xml` under `TestResults/`. Där står `line-rate`, till exempel `0.98` för 98 %. Vill du ha en rapport du kan läsa finns verktyg som ReportGenerator, men siffran räcker långt.

### Vad täckning säger, och vad den inte säger

Verkstadens åtta enhetstester gav cirka 79 % täckning och alla var gröna, **fast släden var trasig**. Varje rad i `SleighLoader` och `SleighPlanner` hade körts, men aldrig tillsammans med riktiga siffror från vågen. Täckning säger att koden *kördes*, inte att den kördes med *rätt värden* och att resultatet *kontrollerades*.

Tänk dig ett test utan `Assert`. Det kör raderna, får grönt och höjer täckningen. Men det bevisar ingenting.

| Täckningen är... | ...betyder |
|---|---|
| **Låg** (till exempel 20 %) | Stora delar av koden har aldrig körts i ett test. Det är en bra varningslampa. |
| **Hög** (till exempel 95 %) | Mycket har körts. Det betyder **inte** att det är rätt. |
| **100 %** | Alla rader har körts. Gränsvärdena kan fortfarande vara fel. |

Så använd täckning som en **ficklampa**, inte som ett betyg: den visar var det är mörkt, men säger inte att det som syns är fint.

---

## Del 2: flaky tests

Ett **flaky test** ("skakigt" test) är ett test som ibland går grönt och ibland rött **utan att koden ändrats**. Det är det värsta ett testprojekt kan ha, för det förstör förtroendet. När ett rött test är "säkert bara den där som blinkar" slutar alla titta på det, och en dag är det en riktig bugg.

![Ett test som blinkar rött och grönt som en klocka](../lectures/images/flaky_klocka.png)

### De vanligaste orsakerna

- **Tid.** Testet beror på `DateTime.Now`. Det är grönt idag och rött i morgon.
- **Slump.** Testet beror på `Random`. Det är grönt var tredje gång.
- **Ordning.** Testerna delar något (en fil, en databas, en variabel) och går bara bra i en viss ordning.
- **Nätverk och tjänster utifrån.** AI:n svarar långsamt idag.

(Taylor Swift har en låt som heter *Shake It Off*. Ett flaky test gör tvärtom: det skakar aldrig av sig något, det bara blinkar.)

### Så fixar du det: gör tiden och slumpen till något du **skickar in**

Du känner igen mönstret från förra onsdagen: **Dependency Injection**. Klassen ska inte själv fråga klockan, den ska *få* en klocka.

I .NET finns en färdig klass för det, `TimeProvider`. Så här ser en klocka-tålig nedräkning ut:

```csharp
public class Countdown(TimeProvider clock)
{
    public int DaysToChristmasEve()
    {
        DateTime today = clock.GetLocalNow().DateTime.Date;
        DateTime eve = new(today.Year, 12, 24);
        return (eve - today).Days;
    }
}
```

I programmet skickar du in den riktiga klockan (`TimeProvider.System`). I testet skickar du in en **fast klocka** som alltid visar den tid du bestämt:

```csharp
public class FixedClock(DateTime now) : TimeProvider
{
    public override DateTimeOffset GetUtcNow() => new(now, TimeSpan.Zero);
    public override TimeZoneInfo LocalTimeZone => TimeZoneInfo.Utc;
}
```

```csharp
[Fact]
public void DaysToChristmasEve_OnThe21st_Returns3()
{
    var countdown = new Countdown(new FixedClock(new DateTime(2026, 12, 21, 10, 0, 0)));
    Assert.Equal(3, countdown.DaysToChristmasEve());
}
```

Testet är nu grönt på den 21 december, den 22 december och på midsommarafton. Klockan står stilla, precis som vi bestämt.

Samma trick funkar för slump: skicka in "hur man väljer" (till exempel en `Func<int, int>`) i stället för att anropa `Random` inne i klassen.

---

## Proffsens tips

När ett test blinkar: **ta inte bort det och kör om tills det blir grönt.** Fråga i stället *vad skiljer körningen som lyckades från den som misslyckades?* Nästan alltid är svaret tid, slump, ordning eller nätverk, och nästan alltid är lösningen att skicka in det.

Liknelsen: ett flaky test är som en våg som visar olika vikt varje gång du ställer dig på den. Du slutar tro på vågen, och då hjälper den inte längre ens när den har rätt.

---

## Hela koden

```csharp
namespace Verkstaden;

public class Countdown(TimeProvider clock)
{
    public int DaysToChristmasEve()
    {
        DateTime today = clock.GetLocalNow().DateTime.Date;
        DateTime eve = new(today.Year, 12, 24);
        return (eve - today).Days;
    }
}
```

```csharp
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;
using Verkstaden;

namespace Verkstaden.Tests;

public class FakeChatClient : IChatClient
{
    public string Answer { get; set; } = "Ho ho ho!";
    public string? LastPrompt { get; private set; }

    public Task<string> AskAsync(string prompt)
    {
        LastPrompt = prompt;
        return Task.FromResult(Answer);
    }
}

public class FixedClock(DateTime now) : TimeProvider
{
    public override DateTimeOffset GetUtcNow() => new(now, TimeSpan.Zero);
    public override TimeZoneInfo LocalTimeZone => TimeZoneInfo.Utc;
}

// En ny, tom SQLite-databas i minnet för varje test
public sealed class TestDatabase : IDisposable
{
    private readonly SqliteConnection _connection = new("DataSource=:memory:");

    public WishDbContext Context { get; }

    public TestDatabase()
    {
        _connection.Open();   // databasen lever så länge anslutningen är öppen

        var options = new DbContextOptionsBuilder<WishDbContext>()
            .UseSqlite(_connection)
            .Options;

        Context = new WishDbContext(options);
        Context.Database.EnsureCreated();
    }

    public void Dispose()
    {
        Context.Dispose();
        _connection.Dispose();
    }
}
```

Testet för nedräkningen:

```csharp
using NSubstitute;
using Verkstaden;

namespace Verkstaden.Tests;

public class PresentScaleTests
{
    [Fact]
    public void WeighInGrams_Teddy_Returns450()
    {
        var scale = new PresentScale();
        Assert.Equal(450, scale.WeighInGrams("nallebjörn"));
    }

    [Fact]
    public void WeighInGrams_UnknownPresent_Throws()
    {
        var scale = new PresentScale();
        Assert.Throws<ArgumentException>(() => scale.WeighInGrams("hoverboard"));
    }
}

public class SleighLoaderTests
{
    [Fact]
    public void CanLift_UnderTheLimit_ReturnsTrue()
    {
        var loader = new SleighLoader();
        Assert.True(loader.CanLift([100_000, 200_000]));
    }

    [Fact]
    public void CanLift_OverTheLimit_ReturnsFalse()
    {
        var loader = new SleighLoader();
        Assert.False(loader.CanLift([400_000, 200_000]));
    }
}

public class SleighPlannerUnitTests
{
    [Fact]
    public void CanLoad_SendsTheWeightsToTheLoader()
    {
        var scale = Substitute.For<IPresentScale>();
        scale.WeighInGrams("nallebjörn").Returns(450);
        scale.WeighInGrams("tåg").Returns(1200);
        var loader = Substitute.For<ISleighLoader>();
        loader.CanLift(Arg.Any<IEnumerable<int>>()).Returns(true);
        var planner = new SleighPlanner(scale, loader);

        bool result = planner.CanLoad(["nallebjörn", "tåg"]);

        Assert.True(result);
        loader.Received(1).CanLift(Arg.Is<IEnumerable<int>>(w => w.SequenceEqual(new[] { 450, 1200 })));
    }
}

public class LetterServiceUnitTests
{
    [Fact]
    public async Task HandleLetterAsync_SavesTheWish()
    {
        var chat = new SantaChatService(new FakeChatClient { Answer = "God jul!" });
        var repo = Substitute.For<IWishRepository>();
        var service = new LetterService(chat, repo);

        await service.HandleLetterAsync("Greta", "Jag vill ha ett tåg");

        await repo.Received(1).AddAsync(Arg.Is<Wish>(w => w.Child == "Greta" && w.Reply == "God jul!"));
    }

    [Fact]
    public async Task HandleLetterAsync_EmptyName_Throws()
    {
        var chat = new SantaChatService(new FakeChatClient());
        var service = new LetterService(chat, Substitute.For<IWishRepository>());

        await Assert.ThrowsAsync<ArgumentException>(() => service.HandleLetterAsync("  ", "Hej"));
    }
}

public class CountdownTests
{
    [Fact]
    public void DaysToChristmasEve_OnThe21st_Returns3()
    {
        var countdown = new Countdown(new FixedClock(new DateTime(2026, 12, 21, 10, 0, 0)));
        Assert.Equal(3, countdown.DaysToChristmasEve());
    }

    [Fact]
    public void DaysToChristmasEve_OnThe25th_ReturnsMinus1()
    {
        var countdown = new Countdown(new FixedClock(new DateTime(2026, 12, 25, 10, 0, 0)));
        Assert.Equal(-1, countdown.DaysToChristmasEve());
    }
}
```

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
