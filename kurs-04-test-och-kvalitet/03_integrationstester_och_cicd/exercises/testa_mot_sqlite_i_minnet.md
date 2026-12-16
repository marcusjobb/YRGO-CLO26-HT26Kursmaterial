# ❄️ Snöglobens databas: testa mot SQLite i minnet

Nisse Tore har ett problem. Han sparar barnens önskningar i en databas, och han **tror** att allt sparas rätt. Men han har aldrig sett en rad komma ut igen. Förra året försvann tre önskningar av någon anledning, och Greta fick en kofot i stället för ett tåg.

I år ska det testas. Du får en snöglob: en liten, tom databas som finns i minnet, som skakas fram nya för varje test, och som försvinner när testet är klart.

![En snöglob med en liten databas i](../lectures/images/databas_snoglob.png)

> 🟢 **Nivå:** grön. Du behöver ha läst `testa_mot_databas_sqlite.md` eller sett måndagens föreläsning. Börja med 🟢, resten är extra.

---

## Förberedelser

Du fortsätter i projektet från exemplet `verkstaden_testa_mot_sqlite.md`, som ger dig `Letters.cs` (med `Wish`, `WishRepository` och `LetterService`) och `Fakes.cs` (med `TestDatabase` och `FakeChatClient`). Har du gjort `tomtens_rullband_integrationstest.md` har du redan allt.

Skapa en ny testfil: `WishRepositoryTests.cs`. Den börjar så här:

```csharp
using Verkstaden;

namespace Verkstaden.Tests;

public class WishRepositoryTests : IDisposable
{
    private readonly TestDatabase _db = new();

    public void Dispose() => _db.Dispose();

    // dina tester här
}
```

Det är raderna `_db = new()` och `Dispose()` som ger varje test en ny, tom databas.

---

## 🟢 Varv 1: spara och hämta

Skriv ett test som sparar en önskning och hämtar ut den igen:

1. Skapa `new WishRepository(_db.Context)`.
2. Spara en `Wish` med `Child = "Greta"`, `Letter = "Ett tåg"` och `Reply = "Ho ho ho"`.
3. Hämta alla med `GetAllAsync()`.
4. Kolla att det finns **exakt en** (`Assert.Single`), att den heter `Greta`, och att `Id` är större än 0.

Testet är `async`, och metodnamnet ska vara `AddAsync_ThenGetAll_ReturnsTheWish`.

**Förutsäg:** varför kan vi kräva `Id > 0`? Vi sätter ju aldrig något `Id` själva.

<details>
<summary>Lösningsförslag</summary>

```csharp
[Fact]
public async Task AddAsync_ThenGetAll_ReturnsTheWish()
{
    var repo = new WishRepository(_db.Context);

    await repo.AddAsync(new Wish { Child = "Greta", Letter = "Ett tåg", Reply = "Ho ho ho" });

    Wish wish = Assert.Single(await repo.GetAllAsync());
    Assert.Equal("Greta", wish.Child);
    Assert.True(wish.Id > 0);   // databasen har gett wishen ett id
}
```

`Id > 0` fungerar för att **databasen** hittar på id:t när raden sparas. Det är något ett test med en låtsas-databas aldrig skulle kunna visa dig.

</details>

---

## 🟢 Varv 2: en tom snöglob

Skriv ett test som kollar att en **tom** databas ger en tom lista. Det låter för enkelt, men det är en av de vanligaste platserna där koden kraschar (till exempel om någon skrev `.First()` i stället för `.ToList()`).

<details>
<summary>Lösningsförslag</summary>

```csharp
[Fact]
public async Task GetAllAsync_EmptyDatabase_ReturnsEmptyList()
{
    var repo = new WishRepository(_db.Context);

    Assert.Empty(await repo.GetAllAsync());
}
```

</details>

---

## 🟢 Varv 3: i rätt ordning

Spara två önskningar (`Olle` först, sedan `Greta`) och kolla att de kommer ut i **samma ordning**. Använd `Assert.Equal(["Olle", "Greta"], all.Select(w => w.Child))`.

<details>
<summary>Lösningsförslag</summary>

```csharp
[Fact]
public async Task GetAllAsync_TwoWishes_AreReturnedInTheOrderTheyWereSaved()
{
    var repo = new WishRepository(_db.Context);
    await repo.AddAsync(new Wish { Child = "Olle", Letter = "Skidor" });
    await repo.AddAsync(new Wish { Child = "Greta", Letter = "Tåg" });

    List<Wish> all = await repo.GetAllAsync();

    Assert.Equal(["Olle", "Greta"], all.Select(w => w.Child));
}
```

Ordningen kommer av `OrderBy(w => w.Id)` i `GetAllAsync`. Tar du bort det kan du få en slumpad ordning från databasen. Ett bra test att ha: det låser en regel som annars bara finns i någons huvud.

</details>

---

## 🟢 Varv 4: ingen smutsig snö

Skriv ett fjärde test som sparar **en** önskning (`Kalle`, `Kaka`) och kollar att det finns exakt en (`Assert.Single`).

Det intressanta är inte koden utan frågan: de tre andra testerna har redan sparat önskningar i den här klassen. Varför blir det ändå bara **en** rad i det här testet?

<details>
<summary>Lösningsförslag</summary>

```csharp
[Fact]
public async Task EachTest_StartsWithAnEmptyDatabase()
{
    var repo = new WishRepository(_db.Context);
    await repo.AddAsync(new Wish { Child = "Kalle", Letter = "Kaka" });

    Assert.Single(await repo.GetAllAsync());
}
```

Varje test får en **ny instans** av testklassen (det gör xUnit), och därmed en ny `TestDatabase` med en ny anslutning och en ny, tom databas. När testet är klart anropas `Dispose()`, anslutningen stängs, och hela snöglobens innehåll är borta.

</details>

---

## 🟡 Varv 5: när AI:n sviker

Skriv ett integrationstest för `LetterService`: när AI:n svarar `FAILURE: tjänsten ligger nere` ska `ChatFailedException` kastas **och ingenting** sparas.

Skapa tjänsten så här:

```csharp
var ai = new FakeChatClient { Answer = "FAILURE: tjänsten ligger nere" };
var service = new LetterService(new SantaChatService(ai), new WishRepository(_db.Context));
```

<details>
<summary>Lösningsförslag</summary>

```csharp
[Fact]
public async Task HandleLetterAsync_AiFails_SavesNothing()
{
    var ai = new FakeChatClient { Answer = "FAILURE: tjänsten ligger nere" };
    var service = new LetterService(new SantaChatService(ai), new WishRepository(_db.Context));

    await Assert.ThrowsAsync<ChatFailedException>(() => service.HandleLetterAsync("Greta", "Hej"));

    Assert.Empty(await new WishRepository(_db.Context).GetAllAsync());
}
```

Det är den sista raden som är poängen: det räcker inte att koden kastar ett fel, vi vill också veta att vi inte lämnade en halv önskning i databasen.

</details>

---

## 🔴 Varv 6: Greta, greta och GRETA

Det visar sig att barn skriver sina namn hur som helst. Nissarna vill kunna hämta **alla önskningar från ett barn** oavsett stora och små bokstäver. Gör det med TDD:

1. Lägg `Task<List<Wish>> GetByChildAsync(string child);` i `IWishRepository`.
2. Skriv testet först: spara `Greta`, `greta` och `Olle`, anropa `GetByChildAsync("GRETA")` och förvänta dig **två** träffar. Det blir rött (kompilerar inte ens än: det är i sin ordning).
3. Lägg till metoden i `WishRepository` så att testet blir rött av **rätt skäl** (`Expected: 2, Actual: 0`).
4. Gör det grönt.

Tips: EF Core kan översätta `ToLower()` i en `Where` till SQL.

<details>
<summary>Lösningsförslag</summary>

Interfacet:

```csharp
public interface IWishRepository
{
    Task AddAsync(Wish wish);
    Task<List<Wish>> GetAllAsync();
    Task<List<Wish>> GetByChildAsync(string child);
}
```

Först en version som blir rött av rätt skäl (SQLite jämför text med skiftlägeskänslighet, så `"GRETA"` matchar ingen):

```csharp
public async Task<List<Wish>> GetByChildAsync(string child) =>
    await db.Wishes
        .Where(w => w.Child == child)
        .OrderBy(w => w.Id)
        .ToListAsync();
```

Sedan den gröna versionen:

```csharp
public async Task<List<Wish>> GetByChildAsync(string child) =>
    await db.Wishes
        .Where(w => w.Child.ToLower() == child.ToLower())
        .OrderBy(w => w.Id)
        .ToListAsync();
```

Testet:

```csharp
[Fact]
public async Task GetByChildAsync_IgnoresUpperAndLowerCase()
{
    var repo = new WishRepository(_db.Context);
    await repo.AddAsync(new Wish { Child = "Greta", Letter = "Tåg" });
    await repo.AddAsync(new Wish { Child = "greta", Letter = "Cykel" });
    await repo.AddAsync(new Wish { Child = "Olle", Letter = "Skidor" });

    List<Wish> gretas = await repo.GetByChildAsync("GRETA");

    Assert.Equal(2, gretas.Count);
}
```

Här märks en sak som bara ett test mot en **riktig** databas kan visa: att skiftlägesregeln ligger i databasen och inte i C#. Du har säkert ett annat sätt att lösa det (till exempel `EF.Functions.Like`). Det är också giltigt, men tänk på att olika databaser beter sig olika, och att SQLite inte alltid beter sig som din produktionsdatabas.

</details>

---

## Och sedan då?

Varv 1 till 4 är tisdagens databasövning. Vill du ha något som blinkar och bråkar: `jaga_den_flaky_testet.md`.

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
