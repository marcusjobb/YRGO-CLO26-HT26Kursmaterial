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

**Nisse Kajsa:** Jag har testat `LetterService` med en mock för databasen. Grönt!

**Tomten:** Bra. Då kör vi på julafton.

*(23 december, kväll.)*

**Tomten:** Kajsa. Greta skrev ett brev. Programmet **kraschade**. Det stod "no such table".

**Nisse Kajsa:** ...Mocken har ju aldrig sett en tabell. 😳

![w:320 Tomten som öppnar ett fel paket](images/tomte_fel_present.png)

---

## Cliffhangern

Mocken sa "sparat!" utan att spara något. Den kunde inte upptäcka att tabellen saknades.

Vi vill testa mot en **riktig** databas. Men:

- inte mot **produktionsdatabasen** (barnens riktiga brev!)
- inte en som **delas** mellan testerna
- inte en som tar **tio sekunder** att starta

*Finns det en databas som är riktig, snabb och försvinner av sig själv?*

![w:380 Tomten som tittar på en tom lista](images/tomte_last_fel.png)

---

## 🙋 Skrik om du kan svaret

Vilken databas vi har använt i kursen **försvinner** när programmet stängs, och går att skapa på en millisekund?

(Tips: den lagrar allt i **arbetsminnet** i stället för i en fil.)

Svar på nästa bild.

---

## SQLite i minnet

**SQLite** kan köras i läget `DataSource=:memory:`. Då bor hela databasen i **RAM**.

- 🏎️ Skapas på millisekunder
- 🧹 Försvinner när anslutningen stängs
- ✅ Är en **riktig** relationsdatabas: tabeller, SQL, begränsningar

Microsofts egen guide för EF Core pekar ut det som det bättre alternativet för tester, jämfört med EF Cores `InMemory`-leverantör.

<!-- Källa (kontrollerad med WebSearch 2026-12-15): Microsoft Learn, EF Core "Choosing a testing strategy" och "Testing without the database" (https://learn.microsoft.com/ef/core/testing/choosing-a-testing-strategy): InMemory-leverantören beskrivs som starkt begränsad och avrådd; SQLite i minnet ger bättre kompatibilitet med relationsdatabaser; en ny databas skapas när anslutningen öppnas och raderas när den stängs. -->

![w:300 Snökula med en databas i](images/databas_snoglob.png)

---

## Entiteten och kontexten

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

Ett brev, ett svar, ett barn. Inget konstigt. EF Core, som i kurs 3. 🎅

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
    private readonly SqliteConnection _connection = new("DataSource=:memory:");

    public WishDbContext Context { get; }

    public TestDatabase()
    {
        _connection.Open();   // databasen lever så länge anslutningen är öppen
```

Stänger du anslutningen är databasen **borta**. Därför öppnar vi den själva och håller den öppen.

---

## Skapa tabellerna och städa

```csharp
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

`EnsureCreated()` bygger tabellerna. `Dispose()` släcker ljuset. 💡

*(Det här är slutet av klassen från förra bilden.)*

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

![w:320 Nissar som provtittar en snökula](images/nissar_sprint.png)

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

Det här testet **kan inte skrivas** med en mock. Det går bara mot en riktig tabell. 🔍

![w:280 Detektiv-Tomten med förstoringsglas](images/detektiv_tomte.png)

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

Vänd på det: vad händer om vi delar databasen mellan testerna? Nästa bild. 👇

---

## 🙋 Skrik om du kan svaret

Test 1 sparar ett brev från Greta. Test 3 förväntar sig **exakt två** brev.

Om båda testerna delar **samma** databas, vad händer?

A. Inget, de påverkar inte varandra
B. Test 3 hittar **tre** brev och blir rött, men bara ibland
C. Databasen blir snällare

Svar på nästa bild.

---

## Svar: B (och det är det värsta)

Det blir rött **ibland**, beroende på **i vilken ordning** testerna körs. Ett sådant test kallas **flaky** (mer om det sist idag).

Lösningen: **en ny, tom databas för varje test.**

xUnit skapar en **ny instans av testklassen** för varje test. Då körs konstruktorn (`new TestDatabase()`) och `Dispose()` varje gång.

Ny snökula, nytt test. ❄️

<!-- Källa: xUnit skapar en ny instans av testklassen för varje testmetod (xUnit.net-dokumentationen, "Shared Context between Tests"): https://xunit.net/docs/shared-context -->

![w:320 En maskerad nisse som sabotar en maskin](images/sabotor.png)

---

## ⚠️ Men det är inte din riktiga databas

SQLite är **ingen** SQL Server. Några skillnader du kan stöta på:

- 🔤 SQL Server jämför text utan hänsyn till versaler som standard, SQLite **gör skillnad** på `A` och `a`
- 🧩 Funktioner som bara finns i en databas (till exempel `EF.Functions.DateDiffDay` för SQL Server) fungerar inte i SQLite

Därför: använd SQLite i minnet för det **vanliga**, och **ett** test mot den riktiga databasen om något är databas-specifikt.

<!-- Källa: Microsoft Learn, EF Core "Choosing a testing strategy" (https://learn.microsoft.com/ef/core/testing/choosing-a-testing-strategy), kontrollerad med WebSearch 2026-12-15. -->

![w:300 Tomten som ser skrämd ut](images/tomte_vettskramd.png)

---

## 🍰 Marcus tips

Mocka **inte** det du vill veta något om. En mock av databasen kan aldrig berätta att tabellen saknas.

Det är som att provsmaka kladdkakan med ett foto på kakan. Fotot ser jättegott ut. 📷

Ta en liten **riktig** bit: en egen ugn, en egen form, en egen provkaka. Som SQLite i minnet: liten, riktig och slängd efter användning.

![w:320 Tomten som provsmakar en kaka](images/tomte_product_owner.png)

---

## 🧠 Fundera själv

I er chatbox:

- Sparar ni historiken någonstans? Fil, databas, minne?
- Vilket test skulle upptäcka att sparandet **inte** händer när AI:n felar?
- Vilken **kant** lämnar ert program? (AI-tjänsten? Klockan?)

Nästa föreläsning: **hur mycket** av koden testar vi egentligen, och vad är ett flaky test? 🧮
