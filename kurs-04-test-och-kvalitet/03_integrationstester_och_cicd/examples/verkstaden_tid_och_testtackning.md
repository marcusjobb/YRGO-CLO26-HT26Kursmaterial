# Verkstaden: tid, klockor och testtäckning

Ett litet exempel i tre steg: hur man gör en klass som beror på klockan **testbar**, och hur man mäter hur mycket av koden testerna körde.

![Ett test som blinkar rött och grönt som en klocka](../lectures/images/flaky_klocka.png)

---

## Steg 1: en nedräkning som får sin klocka utifrån

Klassen frågar inte efter "nu" på egen hand. Den **tar emot** en `TimeProvider` i konstruktorn, precis som `SantaChatService` tar emot sin `IChatClient`:

`Verkstaden/Countdown.cs`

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

Lägg märke till att `DateTime.Now` inte förekommer någonstans. Det är det som gör klassen testbar. I programmet skickar du in `TimeProvider.System` (den riktiga klockan).

---

## Steg 2: en klocka som står still

I testet skickar vi in en **fast klocka** som alltid visar den tid vi bestämt. Den är en liten klass som ärver från `TimeProvider`:

`Verkstaden.Tests/Fakes.cs` (klockan, bland de andra hjälparna)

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

Och testet, som alltid är grönt, vilken dag du än kör det:

`Verkstaden.Tests/UnitTests.cs` (klassen `CountdownTests`, sist i filen)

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

Lägg märke till `new DateTime(2026, 12, 21, 10, 0, 0)`: det är **vi** som bestämmer att det är den 21 december klockan tio, inte datorn.

---

## Steg 3: mät täckningen

I testprojektets `.csproj` finns redan `coverlet.collector`. Kör:

```bash
dotnet test --collect:"XPlat Code Coverage"
```

Då skapas en fil `coverage.cobertura.xml` under `TestResults/`. Öppna den och leta efter `line-rate`: i vårt projekt blev den cirka `0.98`, alltså 98 % av raderna körda. Det betyder att nästan allt kördes, inte att allt är rätt: den som skriver ett test utan `Assert` får också hög täckning.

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

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
