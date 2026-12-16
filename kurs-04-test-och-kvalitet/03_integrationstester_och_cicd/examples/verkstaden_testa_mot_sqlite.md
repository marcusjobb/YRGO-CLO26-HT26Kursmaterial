# Verkstaden: testa mot en riktig databas (SQLite i minnet)

Fortsättning på `verkstaden_enhetstester_grona_integration_rod.md`: samma lösning, men nu med brev som ska **sparas** i en databas. Vi testar sparandet mot en riktig SQLite-databas i minnet.

![En snöglob med en liten databas i](../lectures/images/databas_snoglob.png)

---

## Steg 1: det som ska testas, ett brev blir en önskning

En `Wish` är en rad i databasen. `WishRepository` sparar och hämtar dem, och `LetterService` tar emot ett brev, frågar chatten och sparar svaret:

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

Lägg märke till att `LetterService` **ber** om chatten och repositoryt i konstruktorn. Det är Dependency Injection, och det är det som gör att vi kan sätta ihop dem i testet precis som vi vill.

---

## Steg 2: en tom databas för varje test

Här är hjälpklassen. Den öppnar en SQLite-databas i minnet och **håller anslutningen öppen**, för annars försvinner tabellerna mellan två anrop:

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

`FakeChatClient` är en handskriven låtsas-AI: den svarar det vi bestämt och minns vad den fick. Det är den enda låtsasdelen i integrationstesterna, för det är den enda delen som lämnar huset.

Lägg märke till `Dispose()`: när anslutningen stängs försvinner hela databasen. Därför kan inget läcka från ett test till nästa.

---

## Steg 3: integrationstesterna

Tre tester: ett lyckat brev, ett misslyckat (då ska **ingenting** sparas) och två brev i rätt ordning:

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

Lägg märke till att klassen implementerar `IDisposable` och har fältet `_db = new()`. xUnit skapar en ny instans av klassen för varje test, så varje test får sin egen databas.

---

## Hela koden

Allt som behövs för att köra exemplet finns i stegen ovan. Här är de tre filerna som hör till databasdelen, samlade:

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

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
