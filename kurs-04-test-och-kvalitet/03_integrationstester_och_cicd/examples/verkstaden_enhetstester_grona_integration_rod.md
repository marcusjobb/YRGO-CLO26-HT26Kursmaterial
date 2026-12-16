# Verkstaden: elva gröna enhetstester, ett rött integrationstest

Ett markdown-projekt i fyra steg. Du bygger det på egen hand: skapa en lösning med ett klassbibliotek (`Verkstaden`) och ett xUnit-testprojekt (`Verkstaden.Tests`) och lägg koden i filerna som står i rubrikerna.

```bash
dotnet new classlib -n Verkstaden -f net10.0
dotnet new xunit -n Verkstaden.Tests -f net10.0
dotnet add Verkstaden.Tests reference Verkstaden
dotnet add Verkstaden package Microsoft.EntityFrameworkCore.Sqlite
dotnet add Verkstaden.Tests package NSubstitute
dotnet add Verkstaden.Tests package Microsoft.EntityFrameworkCore.Sqlite
```

![Släden står kvar på marken trots att alla enhetstester är gröna](../lectures/images/slade_lyfter_inte.png)

---

## Steg 1: vågen och släden, var för sig

Först de två delarna. Vågen mäter presenternas vikt:

`Verkstaden/Sleigh.cs`

```csharp
namespace Verkstaden;

public interface IPresentScale
{
    int Weigh(string present);
}

public interface ISleighLoader
{
    bool CanLift(IEnumerable<int> weights);
}

public class PresentScale : IPresentScale
{
    private readonly Dictionary<string, int> _grams = new(StringComparer.OrdinalIgnoreCase)
    {
        ["nallebjörn"] = 450,
        ["tåg"] = 1200,
        ["cykel"] = 14000
    };

    // Vågen mäter i GRAM
    public int Weigh(string present)
    {
        if (!_grams.TryGetValue(present, out int grams))
            throw new ArgumentException($"Okänd present: {present}", nameof(present));

        return grams;
    }
}

public class SleighLoader : ISleighLoader
{
    public const int MaxWeight = 500;

    // Släden räknar i KILO
    public bool CanLift(IEnumerable<int> weights) => weights.Sum() <= MaxWeight;
}

public class SleighPlanner(IPresentScale scale, ISleighLoader loader)
{
    public bool CanLoad(IEnumerable<string> presents)
    {
        List<int> weights = presents.Select(scale.Weigh).ToList();
        return loader.CanLift(weights);
    }
}
```

Lägg märke till kommentarerna: vågen mäter i **gram**, släden räknar i **kilo**. Det står till och med utskrivet, och ändå är det lätt att missa. Ingen del är fel, men de pratar inte samma språk.

---

## Steg 2: enhetstesterna, alla gröna

Varje del får sina egna tester. Vågen och släden testas för sig, och planeraren testas med **låtsasdelar** (NSubstitute) så att den inte behöver den riktiga vågen eller släden:

`Verkstaden.Tests/UnitTests.cs`

```csharp
using NSubstitute;
using Verkstaden;

namespace Verkstaden.Tests;

public class PresentScaleTests
{
    [Fact]
    public void Weigh_Teddy_Returns450Grams()
    {
        var scale = new PresentScale();
        Assert.Equal(450, scale.Weigh("nallebjörn"));
    }

    [Fact]
    public void Weigh_UnknownPresent_Throws()
    {
        var scale = new PresentScale();
        Assert.Throws<ArgumentException>(() => scale.Weigh("hoverboard"));
    }
}

public class SleighLoaderTests
{
    [Fact]
    public void CanLift_UnderTheLimit_ReturnsTrue()
    {
        var loader = new SleighLoader();
        Assert.True(loader.CanLift([100, 200]));
    }

    [Fact]
    public void CanLift_OverTheLimit_ReturnsFalse()
    {
        var loader = new SleighLoader();
        Assert.False(loader.CanLift([400, 200]));
    }
}

public class SleighPlannerUnitTests
{
    [Fact]
    public void CanLoad_SendsTheWeightsToTheLoader()
    {
        var scale = Substitute.For<IPresentScale>();
        scale.Weigh("nallebjörn").Returns(450);
        scale.Weigh("tåg").Returns(1200);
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
}
```

Lägg märke till hur testet av `SleighLoader` skickar in `[100, 200]` och `[400, 200]`: egna, påhittade siffror. Och `SleighPlannerUnitTests` låter loadern svara `true` vad vi än skickar. Ingen testar vad *vågen* faktiskt skickar *till släden*.

Testerna behöver två hjälpklasser: en handskriven låtsas-AI och en databas i minnet (den senare förklaras i exemplet `verkstaden_testa_mot_sqlite.md`):

`Verkstaden.Tests/Fakes.cs`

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

Och resten av verkstaden som testerna behöver (chatten, breven och nedräkningen):

`Verkstaden/Chat.cs`

```csharp
namespace Verkstaden;

public interface IChatClient
{
    Task<string> AskAsync(string prompt);
}

public class ChatFailedException(string message) : Exception(message);

public class SantaChatService(IChatClient client)
{
    public async Task<string> ReplyAsync(string userText)
    {
        string prompt = $"Du är Tomten, svara snällt på svenska.\n{userText}";
        string answer = await client.AskAsync(prompt);

        if (answer.StartsWith("FAILURE"))
            throw new ChatFailedException(answer);

        return answer;
    }
}
```

`Verkstaden/Letters.cs`

```csharp
using Microsoft.EntityFrameworkCore;

namespace Verkstaden;

public class Wish
{
    public int Id { get; set; }
    public string Child { get; set; } = "";
    public string Letter { get; set; } = "";
    public string Reply { get; set; } = "";
}

public class WishDbContext(DbContextOptions<WishDbContext> options) : DbContext(options)
{
    public DbSet<Wish> Wishes => Set<Wish>();
}

public interface IWishRepository
{
    Task AddAsync(Wish wish);
    Task<List<Wish>> GetAllAsync();
}

public class WishRepository(WishDbContext db) : IWishRepository
{
    public async Task AddAsync(Wish wish)
    {
        db.Wishes.Add(wish);
        await db.SaveChangesAsync();
    }

    public async Task<List<Wish>> GetAllAsync() =>
        await db.Wishes.OrderBy(w => w.Id).ToListAsync();
}

public class LetterService(SantaChatService chat, IWishRepository wishes)
{
    public async Task<string> HandleLetterAsync(string child, string letter)
    {
        if (string.IsNullOrWhiteSpace(child))
            throw new ArgumentException("Barnet måste ha ett namn", nameof(child));

        string reply = await chat.ReplyAsync(letter);   // kastar ChatFailedException vid FAILURE

        await wishes.AddAsync(new Wish { Child = child.Trim(), Letter = letter, Reply = reply });
        return reply;
    }
}
```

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

---

## Steg 3: integrationstestet, rött

Nu sätter vi ihop **riktiga delar**: den riktiga vågen och den riktiga släden, via planeraren. Samma fil innehåller även brevtesterna, men det är det första testet som är intressant:

`Verkstaden.Tests/IntegrationTests.cs`

```csharp
using Verkstaden;

namespace Verkstaden.Tests;

public class SleighIntegrationTests
{
    [Fact]
    public void CanLoad_TeddyAndTrain_FitsOnTheSleigh()
    {
        // Riktiga delar, inga låtsasdelar
        var planner = new SleighPlanner(new PresentScale(), new SleighLoader());

        bool result = planner.CanLoad(["nallebjörn", "tåg"]);   // 450 g + 1200 g = 1,65 kg

        Assert.True(result);
    }
}

public class LetterIntegrationTests : IDisposable
{
    private readonly TestDatabase _db = new();
    private readonly FakeChatClient _ai = new();   // bara AI:n är en låtsasdel: det är den enda som lämnar huset

    private LetterService CreateService() =>
        new(new SantaChatService(_ai), new WishRepository(_db.Context));

    public void Dispose() => _db.Dispose();

    [Fact]
    public async Task HandleLetterAsync_GoodAnswer_IsSavedInTheDatabase()
    {
        _ai.Answer = "God jul, Greta!";
        LetterService service = CreateService();

        string reply = await service.HandleLetterAsync("Greta", "Jag vill ha ett tåg");

        Assert.Equal("God jul, Greta!", reply);
        List<Wish> saved = await new WishRepository(_db.Context).GetAllAsync();
        Wish wish = Assert.Single(saved);
        Assert.Equal("Greta", wish.Child);
        Assert.Equal("God jul, Greta!", wish.Reply);
    }

    [Fact]
    public async Task HandleLetterAsync_AiFails_SavesNothing()
    {
        _ai.Answer = "FAILURE: tjänsten ligger nere";
        LetterService service = CreateService();

        await Assert.ThrowsAsync<ChatFailedException>(() => service.HandleLetterAsync("Greta", "Hej"));

        Assert.Empty(await new WishRepository(_db.Context).GetAllAsync());
    }

    [Fact]
    public async Task HandleLetterAsync_TwoLetters_AreKeptInOrder()
    {
        LetterService service = CreateService();

        await service.HandleLetterAsync("Greta", "Första brevet");
        await service.HandleLetterAsync("Olle", "Andra brevet");

        List<Wish> saved = await new WishRepository(_db.Context).GetAllAsync();
        Assert.Equal(["Greta", "Olle"], saved.Select(w => w.Child));
    }
}
```

Kör `dotnet test`. Resultatet:

```
Failed!  - Failed:     1, Passed:    11, Skipped:     0, Total:    12
```

Elva gröna och ett rött. Det röda testet är `CanLoad_TeddyAndTrain_FitsOnTheSleigh`, med `Expected: True, Actual: False`. En nallebjörn och ett tåg väger 1,65 kilo, men släden fick siffrorna `450` och `1200` och trodde att de var kilo.

Det här är poängen med hela dagen: **grönt i alla enhetstester betyder inte att helheten fungerar.**

---

## Steg 4: lagningen, enheten i namnet

Vi byter namn så att enheten syns överallt. `Weigh` blir `WeighInGrams`, och släden tar emot gram och har sin gräns i gram:

`Verkstaden/Sleigh.cs` (lagad)

```csharp
namespace Verkstaden;

public interface IPresentScale
{
    int WeighInGrams(string present);
}

public interface ISleighLoader
{
    bool CanLift(IEnumerable<int> weightsInGrams);
}

public class PresentScale : IPresentScale
{
    private readonly Dictionary<string, int> _grams = new(StringComparer.OrdinalIgnoreCase)
    {
        ["nallebjörn"] = 450,
        ["tåg"] = 1200,
        ["cykel"] = 14000
    };

    public int WeighInGrams(string present)
    {
        if (!_grams.TryGetValue(present, out int grams))
            throw new ArgumentException($"Okänd present: {present}", nameof(present));

        return grams;
    }
}

public class SleighLoader : ISleighLoader
{
    public const int MaxWeightInGrams = 500_000;   // 500 kilo

    public bool CanLift(IEnumerable<int> weightsInGrams) => weightsInGrams.Sum() <= MaxWeightInGrams;
}

public class SleighPlanner(IPresentScale scale, ISleighLoader loader)
{
    public bool CanLoad(IEnumerable<string> presents)
    {
        List<int> weights = presents.Select(scale.WeighInGrams).ToList();
        return loader.CanLift(weights);
    }
}
```

Enhetstesterna måste följa med, eftersom namnen och siffrorna ändrats (släden tar nu `100_000` gram i stället för `100` kilo):

`Verkstaden.Tests/UnitTests.cs` (lagad)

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

Kör `dotnet test` igen:

```
Passed!  - Failed:     0, Passed:    12, Skipped:     0, Total:    12
```

Tolv gröna, och integrationstestet (som vi **inte rörde**) är grönt. Det var testet som sa vad som var fel, och det var det som visade att vi var klara.

---

## Hela koden

Hela lösningen är samlad ovan, fil för fil. Det lagade slutresultatet för de två filer som ändrades:

```csharp
namespace Verkstaden;

public interface IPresentScale
{
    int WeighInGrams(string present);
}

public interface ISleighLoader
{
    bool CanLift(IEnumerable<int> weightsInGrams);
}

public class PresentScale : IPresentScale
{
    private readonly Dictionary<string, int> _grams = new(StringComparer.OrdinalIgnoreCase)
    {
        ["nallebjörn"] = 450,
        ["tåg"] = 1200,
        ["cykel"] = 14000
    };

    public int WeighInGrams(string present)
    {
        if (!_grams.TryGetValue(present, out int grams))
            throw new ArgumentException($"Okänd present: {present}", nameof(present));

        return grams;
    }
}

public class SleighLoader : ISleighLoader
{
    public const int MaxWeightInGrams = 500_000;   // 500 kilo

    public bool CanLift(IEnumerable<int> weightsInGrams) => weightsInGrams.Sum() <= MaxWeightInGrams;
}

public class SleighPlanner(IPresentScale scale, ISleighLoader loader)
{
    public bool CanLoad(IEnumerable<string> presents)
    {
        List<int> weights = presents.Select(scale.WeighInGrams).ToList();
        return loader.CanLift(weights);
    }
}
```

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
