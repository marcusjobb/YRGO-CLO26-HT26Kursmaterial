# Mocka 2: testa mot en klass som inte är skriven än

> **Mockning, fyra små övningsnoter:** [1 Kundlista](mocka_1_kundlista_nsubstitute.md) · 2 En ofärdig klass (du är här) · [3 Slumptal och gissa talet](mocka_3_slumptal_gissa_talet.md) · [4 Person och ålder](mocka_4_person_och_alder.md)

Det här är den situation som gör mockning *oumbärlig* på ett riktigt jobb:

> Du ska bygga `BookingService`, som bokar biljetter. Den behöver veta vad en biljett kostar. Det jobbet har din kollega Lando fått: en klass som slår upp priser. Men Lando är sjuk, och hans klass finns inte än.

Vad gör man? Man väntar inte. Man **bestämmer vilka svar man förväntar sig**, och bygger sitt eget system mot dem. Landos riktiga klass kan stoppas in senare.

Och här är en pedagogisk bonus: genom att skriva ner *vilka svar vi vill ha* upptäcker vi vilka metoder interfacet behöver. Vi låter testet bestämma kontraktet, i stället för att gissa.

## Mappar

Du fortsätter i `MockPractice`-projektet från not 1. Ny mapp:

```text
MockPractice/
└── Bokning/                           (den här noten)
    ├── ITicketPrices.cs
    ├── BookingService.cs
    └── BookingServiceTests.cs
```

## Steg 1: skriv ner svaren vi förväntar oss

Innan någon kod finns: vad måste `BookingService` få veta av prisklassen? Vi skriver det som en tabell med frågor och svar:

| Frågan `BookingService` vill ställa | Exempel på svar vi väntar oss | Vilken metod behövs? |
|---|---|---|
| "Går det att boka till Tatooine?" | `true` | något som svarar ja eller nej: `bool` |
| "Går det att boka till Alderaan?" | `false` (av förklarliga skäl) | samma metod, annat svar |
| "Vad kostar en biljett till Tatooine?" | `100` | något som svarar med ett belopp: `decimal` |

Tre frågor, men bara **två olika sorters svar**. Då räcker det med två metoder. Inte fler.

## Steg 2: föreslå metoderna

Svaren talar om vad metoderna ska returnera. Det enda som återstår är att välja namn, och vad de tar emot (destinationen, i båda fallen):

📁 `Bokning/ITicketPrices.cs`

```csharp
namespace MockPractice;

public interface ITicketPrices
{
    bool IsOpen(string destination);
    decimal GetPrice(string destination);
}
```

Det är kontraktet till Lando. "Bygg en klass som kan det här, så fungerar min kod." Max två metoder, och varje metod finns för att ett svar behövdes.

## Steg 3: systemet vi testar

`BookingService` är *vår* klass, och den vi egentligen vill bevisa fungerar. Den tar emot priserna i konstruktorn (precis som `ChatSession` tog emot sin klient i SantaChat):

📁 `Bokning/BookingService.cs`

```csharp
namespace MockPractice;

public class BookingService
{
    private readonly ITicketPrices _prices;

    public BookingService(ITicketPrices prices) => _prices = prices;

    public decimal Book(string destination, int passengers)
    {
        if (!_prices.IsOpen(destination))
            throw new InvalidOperationException($"{destination} är stängd för bokning.");

        return _prices.GetPrice(destination) * passengers;
    }
}
```

Reglerna den följer: är destinationen stängd kastar den ett fel, och annars blir totalpriset *biljettpris gånger antal passagerare*.

## Steg 4: testerna

Nu spelar NSubstitute Landos roll. Vi bestämmer svaren i förväg, med tabellen från steg 1 som manus:

📁 `Bokning/BookingServiceTests.cs`

```csharp
namespace MockPractice;
using NSubstitute;

public class BookingServiceTests
{
    [Fact]
    public void Book_MultipliesThePriceWithThePassengers()
    {
        // Arrange: kollegans klass finns inte än. Vi bestämmer svaren i förväg.
        var prices = Substitute.For<ITicketPrices>();
        prices.IsOpen("Tatooine").Returns(true);
        prices.GetPrice("Tatooine").Returns(100m);
        var service = new BookingService(prices);

        // Act
        var total = service.Book("Tatooine", 3);

        // Assert
        Assert.Equal(300m, total);
    }

    [Fact]
    public void Book_Throws_AndNeverAsksForAPrice_WhenTheDestinationIsClosed()
    {
        // Arrange
        var prices = Substitute.For<ITicketPrices>();
        prices.IsOpen("Alderaan").Returns(false);
        var service = new BookingService(prices);

        // Act + Assert
        Assert.Throws<InvalidOperationException>(() => service.Book("Alderaan", 2));
        prices.DidNotReceive().GetPrice(Arg.Any<string>());
    }
}
```

Titta noga på vad som testas, för det är lärdomen i hela noten:

- Testet **`Book_MultipliesThePriceWithThePassengers`** kontrollerar att `BookingService` räknar `100 × 3 = 300`. Mocken är bara en källa till siffran 100. *Systemet* (multiplikationen) är det som bevisas.
- Testet **`Book_Throws_AndNeverAsksForAPrice_WhenTheDestinationIsClosed`** kontrollerar två saker om *systemet*: det kastar felet, och det frågar inte ens efter ett pris när destinationen är stängd. `DidNotReceive()` bevisar det senare. Det är en regel i `BookingService`, inte i mocken.

Kör `dotnet test`. Det är grönt, fast ingen har skrivit Landos klass.

## Och när Lando blir frisk?

Då skriver han en klass som uppfyller `ITicketPrices`:

```csharp
public class TicketPrices : ITicketPrices
{
    public bool IsOpen(string destination) => destination != "Alderaan";
    public decimal GetPrice(string destination) => 100m;   // förenklat
}
```

Din `BookingService` och dina tester behöver **inte ändras**. Kontraktet är detsamma. Du byter bara vad du skickar in i `new BookingService(...)`.

## 🟢 Prova själv

Skriv ett test som bevisar att `BookingService` frågar efter priset **exakt en gång** när du bokar till Tatooine.

<details>
<summary>Lösningsförslag</summary>

```csharp
[Fact]
public void Book_AsksForThePriceExactlyOnce()
{
    var prices = Substitute.For<ITicketPrices>();
    prices.IsOpen("Tatooine").Returns(true);
    prices.GetPrice("Tatooine").Returns(100m);
    var service = new BookingService(prices);

    service.Book("Tatooine", 3);

    prices.Received(1).GetPrice("Tatooine");
}
```

Varför är det här värt att kontrollera? Om någon i framtiden råkar skriva `GetPrice` i en loop per passagerare skulle varje anrop kosta ett nätverksanrop. Då blir testet rött och du får veta det.

</details>

## Proffsens tips

Det här kallas ibland *kontrakt först* (på engelska *contract-first*). Det är vanligt att två team på jobbet kommer överens om ett interface på måndagen och sedan jobbar vart för sig hela veckan. På fredagen sätter man ihop dem. Hela tricket är att kontraktet är litet. Två metoder är lättare att komma överens om än tjugo, precis som en kladdkaka med tre ingredienser är lättare att baka än en prinsesstårta.

**Nästa:** [3 Slumptal och gissa talet](mocka_3_slumptal_gissa_talet.md).

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
