# Mocka 1: en kundlista med bara NSubstitute

> **Mockning, fyra små övningsnoter:** 1 Kundlista (du är här) · [2 En ofärdig klass](mocka_2_ofardig_klass.md) · [3 Slumptal och gissa talet](mocka_3_slumptal_gissa_talet.md) · [4 Person och ålder](mocka_4_person_och_alder.md)

Den här noten kan du läsa utan bildspelet. Den hör ihop med serien om SantaChat (`examples/santachat_4_nsubstitute.md`), men du behöver inte ha gjort den först. Här tränar vi på **själva verktyget** utan någon riktig klass alls.

Vi är på Mos Eisley, i baren. Bartendern har en lista över kunder: Luke, Leia och Han. Vi har *ingen riktig klass* som håller listan, bara ett kontrakt (ett interface), och vi låter NSubstitute spela rollen som listan.

> **En ärlig varning först.** I den här noten testar vi mocken, och det är precis det vi sa att man *inte* ska göra i riktiga tester (se SantaChat del 3). Vi gör det med flit, bara för att lära oss verktyget: `Returns`, `Received` och `Arg`. Från och med not 2 finns det alltid ett riktigt system som testas.

## Mappar och uppsättning

Vi gör ett eget litet övningsprojekt som du kan använda för alla fyra noterna:

```bash
dotnet new xunit -n MockPractice
cd MockPractice
dotnet add package NSubstitute
```

Ta bort `UnitTest1.cs`. En mapp per not:

```text
MockPractice/
├── MockPractice.csproj
└── Kunder/                         (den här noten)
    ├── ICustomerList.cs
    └── CustomerListTests.cs
```

## Kontraktet

Det enda vi skriver är *vad listan ska kunna*. Ingen klass som gör det, bara kontraktet:

📁 `Kunder/ICustomerList.cs`

```csharp
namespace MockPractice;

public interface ICustomerList
{
    int Count { get; }
    IReadOnlyList<string> GetAll();
    bool Contains(string name);
    string NextInQueue();
    void Add(string name);
    void Remove(string name);
}
```

Det är allt. Inga `List<string>` och ingen `class CustomerList`. Och ändå går det att testa.

## Test 1: bestäm vad listan svarar

`Substitute.For<ICustomerList>()` skapar en låtsaslista. Sedan säger vi vad `GetAll()` ska svara med `.Returns(...)`:

📁 `Kunder/CustomerListTests.cs`

```csharp
namespace MockPractice;
using NSubstitute;

public class CustomerListTests
{
    [Fact]
    public void GetAll_ReturnsTheThreeRebels()
    {
        // Arrange: ingen riktig klass finns. Substitute.For skapar en låtsaslista av interfacet.
        var customers = Substitute.For<ICustomerList>();
        customers.GetAll().Returns(new[] { "Luke", "Leia", "Han" });

        // Act
        var all = customers.GetAll();

        // Assert
        Assert.Equal(3, all.Count);
        Assert.Contains("Leia", all);
    }

    [Fact]
    public void Count_CanBeFaked_LikeAnyProperty()
    {
        var customers = Substitute.For<ICustomerList>();
        customers.Count.Returns(3);

        Assert.Equal(3, customers.Count);
    }

    [Fact]
    public void Contains_AnswersDifferentlyDependingOnTheName()
    {
        var customers = Substitute.For<ICustomerList>();
        customers.Contains("Han").Returns(true);

        Assert.True(customers.Contains("Han"));
        Assert.False(customers.Contains("Chewbacca")); // inget svar bestämt = false
    }

    [Fact]
    public void NextInQueue_GivesTheCustomersInOrder()
    {
        var customers = Substitute.For<ICustomerList>();
        customers.NextInQueue().Returns("Luke", "Leia", "Han");

        Assert.Equal("Luke", customers.NextInQueue());
        Assert.Equal("Leia", customers.NextInQueue());
        Assert.Equal("Han", customers.NextInQueue());
    }

    [Fact]
    public void Add_CanBeVerified_AfterTheFact()
    {
        var customers = Substitute.For<ICustomerList>();

        customers.Add("Lando");

        customers.Received(1).Add("Lando");
        customers.DidNotReceive().Remove(Arg.Any<string>());
    }
}
```

Gå igenom testen ett i taget:

- **`GetAll_ReturnsTheThreeRebels`:** vi bestämmer att listan innehåller tre namn, och kontrollerar att vi får tillbaka dem.
- **`Count_CanBeFaked_LikeAnyProperty`:** även egenskaper (`Count { get; }`) går att styra med `.Returns(3)`.
- **`Contains_AnswersDifferentlyDependingOnTheName`:** vi bestämmer att *just* `"Han"` ger `true`. Vi har inte sagt något om Chewbacca, och då får vi standardvärdet: `false`. En mock som du inte ställt in svarar "ingenting" (`false`, `0` eller en tom sträng).
- **`NextInQueue_GivesTheCustomersInOrder`:** `.Returns("Luke", "Leia", "Han")` ger tre olika svar i följd. Första anropet ger Luke, andra Leia, tredje Han.
- **`Add_CanBeVerified_AfterTheFact`:** vi *använder* mocken (`customers.Add("Lando")`) och frågar efteråt vad som hände. `Received(1)` betyder "exakt en gång, med det argumentet". `DidNotReceive()` betyder "aldrig". `Arg.Any<string>()` betyder "vilket namn som helst".

Kör `dotnet test`. Du ska få fem gröna tester.

## Det här är hela verktygslådan

| Du vill … | Skriv … |
|---|---|
| Skapa låtsaslistan | `Substitute.For<ICustomerList>()` |
| Bestämma ett svar | `customers.Contains("Han").Returns(true)` |
| Bestämma flera svar i följd | `customers.NextInQueue().Returns("Luke", "Leia", "Han")` |
| Styra en egenskap | `customers.Count.Returns(3)` |
| Kontrollera ett anrop | `customers.Received(1).Add("Lando")` |
| Kontrollera att något *inte* hände | `customers.DidNotReceive().Remove(Arg.Any<string>())` |

## 🟢 Prova själv

Skriv ett test som anropar `customers.Remove("Han")` och sedan kontrollerar att `Remove` anropades exakt en gång med `"Han"`, och att `Add` aldrig anropades.

<details>
<summary>Lösningsförslag</summary>

```csharp
[Fact]
public void Remove_CanBeVerified_AndNothingWasAdded()
{
    var customers = Substitute.For<ICustomerList>();

    customers.Remove("Han");

    customers.Received(1).Remove("Han");
    customers.DidNotReceive().Add(Arg.Any<string>());
}
```

Har du löst det på ett annat sätt är det inte fel. Huvudsaken är att testet blir rött om du byter `"Han"` mot `"Luke"` i `Received`.

</details>

## Proffsens tips

Namnge testerna som meningar: `Contains_AnswersDifferentlyDependingOnTheName` berättar vad som ska hända *innan* du läser koden. När ett test blir rött i ett CI-flöde klockan 16:55 en fredag är testnamnet det enda någon läser. Det är som en bra rubrik på en kladdkakerecept: du vill veta vad det är innan du bakar.

**Nästa:** [2 En ofärdig klass](mocka_2_ofardig_klass.md). Där finns det för första gången ett riktigt system att testa.

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
