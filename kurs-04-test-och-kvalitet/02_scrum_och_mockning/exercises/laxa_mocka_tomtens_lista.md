# 🎁 Läxa: mocka Tomtens önskelista

Det är natten före julafton. Nissarna sitter i packhallen med en enorm hög brev från barnen. De har en liten maskin, `GiftPlanner`, som ska läsa varje barns önskelista och skriva ut en rad: *"Kalle Kanin vill ha: cykel, pussel"*.

Maskinen hämtar listorna från **Tomtens lista-låda** (`IWishListStore`). I verkligheten är det en gammal, seg databas i källaren. Ingen vill vänta på den varje gång ett test körs. Så i dag låtsas vi att den finns.

Det här är **torsdagens läxa** (och fredagens, om du behöver). Den är bygd för att gå att klara helt själv. Ingen deadline, inga fällor. Du behöver bara ha gjort onsdagens övningar, särskilt `mocka_chatten_nsubstitute.md`.

> 🟢 **Nivå:** varv 1 till 4 är gröna, och de är **läxan**. Varv 5 och 6 är 🟡 och 🔴 och är **extra**. Du blir inte sämre av att hoppa över dem.

---

## Så jobbar du

För varje varv:

1. **Förutsäg** på en lapp: *"jag tror att det blir rött/grönt för att …"*.
2. Skriv testet och kör.
3. Fick du rätt? Det är hela poängen. 🎯

Ett test som aldrig varit rött har inte bevisat något. Har ett test blivit grönt direkt: ändra förväntat värde, se det bli rött, ändra tillbaka.

---

## Förberedelser

```bash
dotnet new classlib -n Gifts -f net10.0
dotnet new xunit -n Gifts.Tests -f net10.0
dotnet add Gifts.Tests reference Gifts
dotnet add Gifts.Tests package NSubstitute
```

Ta bort `Class1.cs` och `UnitTest1.cs`. Skapa de här filerna i `Gifts`:

`IWishListStore.cs`

```csharp
namespace Gifts;

public interface IWishListStore
{
    IReadOnlyList<string> GetWishes(string child);
    void Save(string child, string wish);
}
```

`GiftPlanner.cs`

```csharp
namespace Gifts;

public class GiftPlanner(IWishListStore store)
{
    public string PlanFor(string child)
    {
        // Tänk på att lägga till Try Catch
        var wishes = store.GetWishes(child);

        if (wishes.Count == 0)
            return "Inga önskningar än";

        return $"{child} vill ha: {string.Join(", ", wishes)}";
    }

    public void AddWish(string child, string wish)
    {
        store.Save(child, wish);
    }
}
```

Skapa `GiftPlannerTests.cs` i `Gifts.Tests`, med `using NSubstitute;` och `using Gifts;` överst.

Läs koden en gång. Ser du att `GiftPlanner` ber om sin lista-låda i konstruktorn? Det är det som gör att du kan byta ut den.

---

## 🟢 Varv 1: Kalle Kanin önskar sig något

*Kalle Kanin har skrivit att han vill ha en cykel och ett pussel.*

Skriv `PlanFor_ChildWithTwoWishes_ListsBoth`:

- Skapa en låtsas-låda: `var store = Substitute.For<IWishListStore>();`
- Säg åt den: när någon frågar efter `"Kalle Kanin"`, svara med `cykel` och `pussel`. Det blir `store.GetWishes("Kalle Kanin").Returns(new[] { "cykel", "pussel" });`
- Anropa `planner.PlanFor("Kalle Kanin")` och kolla att svaret är `"Kalle Kanin vill ha: cykel, pussel"`.

**Förutsäg:** rött eller grönt? (Grönt direkt. Koden finns. Bevisa att testet kan bli rött: ändra `pussel` i `Returns` till `boll`, kör, se det rött, ändra tillbaka.)

<details>
<summary>Lösningsförslag</summary>

```csharp
[Fact]
public void PlanFor_ChildWithTwoWishes_ListsBoth()
{
    // Arrange
    var store = Substitute.For<IWishListStore>();
    store.GetWishes("Kalle Kanin").Returns(new[] { "cykel", "pussel" });
    var planner = new GiftPlanner(store);

    // Act
    string result = planner.PlanFor("Kalle Kanin");

    // Assert
    Assert.Equal("Kalle Kanin vill ha: cykel, pussel", result);
}
```

Det här är en **stub**: lådan svarar med färdiga svar så att testet kan gå vidare.

</details>

---

## 🟢 Varv 2: Ett tomt brev

*Nisse Nöt har skickat ett brev, men glömt skriva något i det. Maskinen ska inte krascha, den ska säga att listan är tom.*

Skriv `PlanFor_ChildWithNoWishes_SaysNoWishesYet`:

- Låt `GetWishes("Nisse Nöt")` returnera en **tom** lista: `Array.Empty<string>()`.
- Förvänta dig `"Inga önskningar än"`.

**Förutsäg:** vad händer om du *inte* skriver någon `Returns` alls? Prova det som en liten bonus och fundera över varför. (NSubstitute returnerar en tom lista som standard för det här interfacet, så testet blir grönt ändå. Men det är bättre att skriva ut det, så att läsaren ser vad testet handlar om.)

<details>
<summary>Lösningsförslag</summary>

```csharp
[Fact]
public void PlanFor_ChildWithNoWishes_SaysNoWishesYet()
{
    // Arrange
    var store = Substitute.For<IWishListStore>();
    store.GetWishes("Nisse Nöt").Returns(Array.Empty<string>());
    var planner = new GiftPlanner(store);

    // Act
    string result = planner.PlanFor("Nisse Nöt");

    // Assert
    Assert.Equal("Inga önskningar än", result);
}
```

</details>

---

## 🟢 Varv 3: Sparades önskningen?

*Ett barn skriver en ny önskning. Maskinen ska lägga den i lådan, en gång.*

Nu är det inte svaret som är poängen, utan att **något hände** med lådan. Det är en **mock**.

Skriv `AddWish_NewWish_SavesToStoreOnce`:

- Anropa `planner.AddWish("Kalle Kanin", "skridskor")`.
- Kolla `store.Received(1).Save("Kalle Kanin", "skridskor");`

Notera att `Save` returnerar `void`, så du behöver inget `await` här.

**Förutsäg:** ändra `Received(1)` till `Received(2)`. Rött eller grönt? (Rött. Läs felmeddelandet, det berättar vad som faktiskt anropades.)

<details>
<summary>Lösningsförslag</summary>

```csharp
[Fact]
public void AddWish_NewWish_SavesToStoreOnce()
{
    // Arrange
    var store = Substitute.For<IWishListStore>();
    var planner = new GiftPlanner(store);

    // Act
    planner.AddWish("Kalle Kanin", "skridskor");

    // Assert
    store.Received(1).Save("Kalle Kanin", "skridskor");
}
```

</details>

---

## 🟢 Varv 4: Inga tomma önskningar

*Ibland skriver ett barn bara ett mellanslag på raden "jag önskar mig". Det är ingen riktig önskning, och den ska **inte** sparas.*

Det här varvet är ett riktigt TDD-varv, för koden saknar vakten än:

1. 🔴 **Röd:** skriv `AddWish_BlankWish_DoesNotSave`. Anropa `planner.AddWish("Kalle Kanin", "   ")` och kolla `store.DidNotReceive().Save(Arg.Any<string>(), Arg.Any<string>());`. Kör: rött, för koden sparar allt.
2. 🟢 **Grön:** lägg till en vakt i `AddWish` som returnerar direkt om `wish` är tom eller bara mellanslag. Tips: `string.IsNullOrWhiteSpace(wish)`.
3. 🔵 **Blå:** läs metoden. Är den fortfarande lätt att läsa? Kör alla tester igen.

<details>
<summary>Lösningsförslag</summary>

Testet:

```csharp
[Fact]
public void AddWish_BlankWish_DoesNotSave()
{
    // Arrange
    var store = Substitute.For<IWishListStore>();
    var planner = new GiftPlanner(store);

    // Act
    planner.AddWish("Kalle Kanin", "   ");

    // Assert
    store.DidNotReceive().Save(Arg.Any<string>(), Arg.Any<string>());
}
```

Vakten i `GiftPlanner`:

```csharp
public void AddWish(string child, string wish)
{
    if (string.IsNullOrWhiteSpace(wish))
        return;

    store.Save(child, wish);
}
```

`DidNotReceive()` är motsatsen till `Received()`: "den här sparades **aldrig**". Gjorde du vakten annorlunda, till exempel genom att kasta ett fel? Det är också en vettig väg, om du ändrar testet så att det väntar sig felet.

</details>

---

## ✅ Det här är läxan

Varv 1 till 4 är hela läxan. Har du gjort dem har du:

- 🎭 skapat en låtsas-låda med `Substitute.For<T>()`
- 🪄 styrt svaret med `Returns` (stub)
- 👀 kollat anrop med `Received` och `DidNotReceive` (mock)
- 🔴🟢🔵 gjort ett riktigt TDD-varv med en mock

Nu är du redo för **Inlämning 1**. Bra jobbat. 🎅

Vill du ha mer? Varven nedan är **extra**.

---

## 🟡 Varv 5 (extra): Lådan går sönder

*Den gamla databasen i källaren har översvämmats. `GetWishes` kastar en `IOException`. Maskinen ska inte låta det rasa rakt igenom, utan kasta sitt eget, tydligare fel.*

Lägg till en ny klass i `Gifts`:

```csharp
namespace Gifts;

public class WishListUnavailableException(string message, Exception inner) : Exception(message, inner);
```

1. 🔴 **Röd:** skriv `PlanFor_StoreFails_ThrowsWishListUnavailable`. Få lådan att kasta: `store.GetWishes("Kalle Kanin").Throws(new IOException("källaren är översvämmad"));`. Förvänta dig `WishListUnavailableException` med `Assert.Throws`. (Kräver `using NSubstitute.ExceptionExtensions;`.)
2. 🟢 **Grön:** fånga `IOException` i `PlanFor` och kasta `new WishListUnavailableException("Önskelistan går inte att nå", ex)`. Skicka med originalfelet (`ex`) så att ingen information försvinner.
3. 🔵 **Blå:** kolla att `ex.InnerException` verkligen är din `IOException`. Skriv en rad i testet för det.

<details>
<summary>Lösningsförslag</summary>

```csharp
[Fact]
public void PlanFor_StoreFails_ThrowsWishListUnavailable()
{
    // Arrange
    var store = Substitute.For<IWishListStore>();
    store.GetWishes("Kalle Kanin").Throws(new IOException("källaren är översvämmad"));
    var planner = new GiftPlanner(store);

    // Act
    var ex = Assert.Throws<WishListUnavailableException>(() => planner.PlanFor("Kalle Kanin"));

    // Assert
    Assert.IsType<IOException>(ex.InnerException);
}
```

I `GiftPlanner`:

```csharp
public string PlanFor(string child)
{
    IReadOnlyList<string> wishes;
    try
    {
        wishes = store.GetWishes(child);
    }
    catch (IOException ex)
    {
        throw new WishListUnavailableException("Önskelistan går inte att nå", ex);
    }

    if (wishes.Count == 0)
        return "Inga önskningar än";

    return $"{child} vill ha: {string.Join(", ", wishes)}";
}
```

</details>

---

## 🔴 Varv 6 (extra): Lådan som svarar olika

*Första gången maskinen frågar har Kalle Kanin en önskning. En stund senare har han skrivit en till. Lådan ska svara olika för varje anrop.*

NSubstitute låter dig ge flera svar i rad:

```csharp
store.GetWishes("Kalle Kanin").Returns(
    new[] { "cykel" },
    new[] { "cykel", "pussel" });
```

Första anropet ger `cykel`, andra ger `cykel, pussel`.

Skriv `PlanFor_CalledTwice_ShowsNewWishTheSecondTime`. Anropa `PlanFor` två gånger. Kolla att första svaret är `"Kalle Kanin vill ha: cykel"` och andra `"Kalle Kanin vill ha: cykel, pussel"`.

**Tankenöt:** varför är det här ett bättre test än att skapa två olika låtsas-lådor? Och när skulle ett sådant test faktiskt vara användbart i en riktig app?

<details>
<summary>Lösningsförslag</summary>

```csharp
[Fact]
public void PlanFor_CalledTwice_ShowsNewWishTheSecondTime()
{
    // Arrange
    var store = Substitute.For<IWishListStore>();
    store.GetWishes("Kalle Kanin").Returns(
        new[] { "cykel" },
        new[] { "cykel", "pussel" });
    var planner = new GiftPlanner(store);

    // Act
    string first = planner.PlanFor("Kalle Kanin");
    string second = planner.PlanFor("Kalle Kanin");

    // Assert
    Assert.Equal("Kalle Kanin vill ha: cykel", first);
    Assert.Equal("Kalle Kanin vill ha: cykel, pussel", second);
}
```

Tankenöten har flera bra svar. Ett: det är samma `planner` och samma låda som svarar olika över tid, precis som i en riktig app där datat ändras mellan två anrop. Det testar att planeraren inte *kommer ihåg* gammalt svar av misstag.

</details>

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
