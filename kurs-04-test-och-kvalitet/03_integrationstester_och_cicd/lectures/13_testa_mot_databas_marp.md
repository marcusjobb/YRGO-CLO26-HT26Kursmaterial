---
marp: true
theme: nion-dark
paginate: true
footer: "© 2025–2026 Nion Education. Får inte användas av andra skolor utan tillstånd."
---

<!-- _class: title -->

# 🗄️ Testa mot databas

SQLite i minnet: en riktig databas som försvinner efter testet

Marcus Ackre Medina · YRGO · CLO26

![w:520 En snökula med en liten databas och en nisse inuti](images/databas_snoglob.png)

<!-- Kodkälla: live/kurs-04-test-och-kvalitet/v52_referens/fixad/ (Letters.cs, Fakes.cs, IntegrationTests.cs), provkörd med dotnet test 2026-12-15. Paket: Microsoft.EntityFrameworkCore.Sqlite 10.0.15. -->

---

## Brevlådan

Tomten läser brev. Varje brev går till chatten, och önskningen sparas i en **databas**.

Nisse Kajsa testade med en **mock** av databasen. Grönt!

Den 23 december kraschade programmet: *"no such table"*.

Mocken har ju aldrig sett en tabell. 😳

![w:320 Tomten som öppnar ett fel paket](images/tomte_fel_present.png)

---

## Vi vill ha en riktig databas, men

- inte **produktionsdatabasen** (barnens riktiga brev!)
- inte en som **delas** mellan testerna
- inte en som tar **tio sekunder** att starta

## 🙋 Skrik om du kan svaret

Vilken databas i kursen försvinner när programmet stängs? (Tips: den bor i **arbetsminnet**.)

---

## SQLite i minnet

`DataSource=:memory:` ger en databas i **RAM**.

- 🏎️ Skapas på millisekunder
- 🧹 Försvinner när anslutningen stängs
- ✅ En **riktig** relationsdatabas: tabeller, SQL, begränsningar

Microsofts EF Core-guide pekar ut den som bättre än EF Cores `InMemory`-leverantör för tester.

<!-- Källa (kontrollerad med WebSearch 2026-12-15): Microsoft Learn, EF Core "Choosing a testing strategy" och "Testing without the database" (https://learn.microsoft.com/ef/core/testing/choosing-a-testing-strategy): InMemory-leverantören beskrivs som starkt begränsad och avrådd; SQLite i minnet ger bättre kompatibilitet med relationsdatabaser; en ny databas skapas när anslutningen öppnas och raderas när den stängs. -->

---

## Koden vi testar

```csharp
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
```

Ett brev, ett svar, ett barn. EF Core, som i kurs 3. 🎅

---

## Förrådet

```csharp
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
```

---

## Tjänsten som hanterar brevet

```csharp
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

Först svaret, sedan sparandet. Om AI:n misslyckas ska **inget** sparas.

---

## Tricket: håll anslutningen öppen

```csharp
public sealed class TestDatabase : IDisposable
{
    private readonly SqliteConnection _connection = new("DataSource=:memory:"); // Här sätter vi databasen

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
```

Stänger du anslutningen är databasen **borta**. `EnsureCreated()` bygger tabellerna.

---

## Och städningen

```csharp
    public void Dispose()
    {
        Context.Dispose();
        _connection.Dispose();
    }
}
```

`Dispose()` släcker ljuset. 💡 *(Slutet på klassen från förra bilden.)*

---

## Testklassen: bara AI:n är låtsas

```csharp
public class LetterIntegrationTests : IDisposable
{
    private readonly TestDatabase _db = new();
    private readonly FakeChatClient _ai = new();   // bara AI:n är en låtsasdel: det är den enda som lämnar huset

    private LetterService CreateService() =>
        new(new SantaChatService(_ai), new WishRepository(_db.Context));

    public void Dispose() => _db.Dispose();
```

Chatten, förrådet och databasen är **äkta**. Bara AI:n (kanten) är en fake.

---

## Test 1: ett gott svar sparas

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

---

## Test 2: AI:n misslyckas, inget sparas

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

Det här testet **går inte att skriva** med en mock. Det kräver en riktig tabell. 🔍

---

## Test 3: ordningen bevaras

```csharp
[Fact]
public async Task HandleLetterAsync_TwoLetters_AreKeptInOrder()
{
    LetterService service = CreateService();

    await service.HandleLetterAsync("Greta", "Första brevet");
    await service.HandleLetterAsync("Olle", "Andra brevet");

    List<Wish> saved = await new WishRepository(_db.Context).GetAllAsync();
    Assert.Equal(["Greta", "Olle"], saved.Select(w => w.Child));
}
```

---

## 🙋 Vad händer om testerna delar databas?

Test 1 sparar ett brev. Test 3 förväntar sig **exakt två**.

A. Inget, de påverkar inte varandra
B. Test 3 hittar **tre** och blir rött, men bara **ibland**
C. Databasen blir snällare

---

## 🙋

**Svar: B**, och det är det värsta. Det blir rött beroende på **ordningen** testerna körs i. Ett sådant test är **flaky** (mer om det sist idag).

Lösningen: **en ny, tom databas för varje test.** xUnit gör en ny instans av testklassen per test, så konstruktorn och `Dispose()` körs varje gång. Ny snökula, nytt test. ❄️

<!-- Källa: xUnit skapar en ny instans av testklassen för varje testmetod (xUnit.net-dokumentationen, "Shared Context between Tests"): https://xunit.net/docs/shared-context -->

---

## ⚠️ Men det är inte din riktiga databas

SQLite är **ingen** SQL Server. Två skillnader du kan stöta på:

- 🔤 SQL Server skiljer inte på `A` och `a` som standard. SQLite **gör det**.
- 🧩 Funktioner som bara finns i en databas (till exempel `EF.Functions.DateDiffDay` i SQL Server) fungerar inte i SQLite.

SQLite i minnet för det **vanliga**, och **ett** test mot den riktiga databasen om något är databas-specifikt.

<!-- Källa: Microsoft Learn, EF Core "Choosing a testing strategy" (https://learn.microsoft.com/ef/core/testing/choosing-a-testing-strategy), kontrollerad med WebSearch 2026-12-15. -->

---

## 🍰 Marcus tips

Mocka **inte** det du vill veta något om. En mock av databasen kan aldrig berätta att tabellen saknas.

Det är som att provsmaka kladdkakan med ett **foto** på kakan. Fotot ser jättegott ut. 📷

Ta en liten **riktig** bit: SQLite i minnet är liten, riktig och slängs efter användning.

---

## 🧠 Fundera själv

I er chatbox:

- Sparar ni historiken någonstans? Fil, databas, minne?
- Vilket test skulle upptäcka att sparandet **inte** händer när AI:n felar?

Nästa: **hur mycket** av koden testar vi egentligen, och vad är ett flaky test? 🧮
