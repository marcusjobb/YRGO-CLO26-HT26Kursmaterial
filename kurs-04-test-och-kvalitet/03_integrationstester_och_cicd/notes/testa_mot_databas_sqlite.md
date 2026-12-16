# Testa mot en databas: SQLite i minnet

> Den här texten hör ihop med måndagens föreläsning om databastester och övningen `testa_mot_sqlite_i_minnet.md`. Du kan läsa den utan bildspelet.

Tomtens verkstad tar emot brev. Barnen skriver, chatten svarar, och önskningen ska **sparas** så att nissarna vet vad som ska packas. Sparandet sker i en databas.

![En snöglob med en liten databas i](../lectures/images/databas_snoglob.png)

Hur testar man att sparandet fungerar? Ett **unit test** kan inte svara: där byter vi databasen mot en låtsasdel (`Substitute.For<IWishRepository>()`) och kollar bara att `AddAsync` anropades. Men vad händer *på riktigt* när raden ska in? Går den in? Får den ett id? Kommer den ut i rätt ordning? Det vet bara en riktig databas.

---

## Steg 1: tre dåliga sätt att testa mot en databas

1. **Mot den riktiga databasen.** Testerna fyller din produktionsdata med skräp, och går sönder när någon annan ändrar den. Gör aldrig så.
2. **Mot en delad testdatabas på en server.** Testerna blir långsamma, och om två personer kör samtidigt trampar de på varandras rader.
3. **Mot en databas som aldrig städas.** Test 2 går rött för att test 1 lämnade en rad kvar. Sådant får man leta efter länge.

Vi vill ha en databas som är **riktig nog** (den kör faktiska SQL-frågor) men **ny och tom för varje test**.

---

## Steg 2: SQLite i minnet

**SQLite** är en databas som inte behöver någon server. Den kan dessutom ligga helt i **minnet** (RAM), och försvinner när anslutningen stängs. Det är perfekt för tester: ingen fil att städa, ingen server att starta, och den är snabb.

Connection string:

```
DataSource=:memory:
```

Haken: databasen lever bara så länge **anslutningen är öppen**. Stänger EF Core anslutningen mellan två anrop är tabellen borta. Därför öppnar vi anslutningen själva och håller den öppen under hela testet:

```csharp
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

`EnsureCreated()` bygger tabellerna utifrån dina entiteter. Och `Dispose()` stänger anslutningen, vilket gör att hela databasen **försvinner**.

---

## Steg 3: en ny databas för varje test

xUnit skapar en **ny instans av testklassen för varje test**. Det betyder att en fältdeklaration som `private readonly TestDatabase _db = new();` ger varje test sin egen tomma databas. Och implementerar klassen `IDisposable` städar xUnit efter varje test.

```csharp
public class LetterIntegrationTests : IDisposable
{
    private readonly TestDatabase _db = new();
    private readonly FakeChatClient _ai = new();

    private LetterService CreateService() =>
        new(new SantaChatService(_ai), new WishRepository(_db.Context));

    public void Dispose() => _db.Dispose();
```

Titta på vad som är riktigt och vad som är låtsas. **Riktigt:** `SantaChatService`, `LetterService`, `WishRepository`, EF Core och SQLite. **Låtsas:** bara AI:n, för det är den enda delen som lämnar huset (nätverk, kostnad, slump). Det är en bra tumregel: *låtsas bara det som lämnar processen.*

---

## Steg 4: testerna

Ett brev som får ett bra svar ska hamna i databasen:

```csharp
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
```

Och det som är minst lika viktigt: när AI:n **misslyckas** ska **ingenting** sparas.

```csharp
[Fact]
public async Task HandleLetterAsync_AiFails_SavesNothing()
{
    _ai.Answer = "FAILURE: tjänsten ligger nere";
    LetterService service = CreateService();

    await Assert.ThrowsAsync<ChatFailedException>(() => service.HandleLetterAsync("Greta", "Hej"));

    Assert.Empty(await new WishRepository(_db.Context).GetAllAsync());
}
```

Det här testet kan inte skrivas som unit test med en låtsas-databas på något bra sätt. Med en riktig databas kan du **titta efter** vad som faktiskt finns där.

---

## Vad får du för pengarna, och vad kostar det?

| Fördel | Pris |
|---|---|
| Du testar att SQL:en och tabellerna faktiskt fungerar | Långsammare än unit tests (men fortfarande bråkdelar av en sekund) |
| Ingen server, ingen städning | SQLite beter sig inte exakt som SQL Server eller PostgreSQL |
| Varje test är isolerat | Du måste hålla anslutningen öppen (lätt att glömma) |

**Det sista är viktigt:** SQLite i minnet är ett bra *första* integrationstest. Vill du vara helt säker på att koden funkar mot just din produktionsdatabas finns **Testcontainers** (en riktig databas i Docker, bara under testet). Det tar vi inte här, men det är bra att känna till namnet.

---

## Proffsens tips

Ge testdatabasen en **egen hjälpklass** (som `TestDatabase` ovan) så att varje test bara behöver en rad. Och glöm inte kontrollerna åt andra hållet: skriv alltid ett test för "tom databas", och ett för "det gick fel, så ingenting sparades". Det är där riktiga buggar bor.

Liknelsen: en testdatabas i minnet är som en snöglob man skakar fram för varje test. Ny snö, ny scen, och när testet är klart ställer man tillbaka den på hyllan.

---

## Hela koden

Hjälpklassen och testerna, i den ordning vi använde dem:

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

Repository och tjänsten som testas:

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

Integrationstesterna:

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
