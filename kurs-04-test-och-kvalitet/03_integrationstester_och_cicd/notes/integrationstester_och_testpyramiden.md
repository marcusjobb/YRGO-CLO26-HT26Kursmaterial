# Integrationstester och testpyramiden: när delarna ska prata med varandra

> Den här texten hör ihop med måndagens föreläsningar (21 december, online) och övningarna `pyramiden_sortera_testerna.md` och `tomtens_rullband_integrationstest.md`. Du kan läsa den utan bildspelet.

Tomtens verkstad har många små delar. En våg som väger presenter. En släde som lastas. En chatt som svarar på barnens brev. Varje del har sina egna tester, och varje test är grönt. Det är en fin känsla.

Men ingen har frågat: **funkar delarna ihop?**

![Släden står kvar på marken trots att alla enhetstester är gröna](../lectures/images/slade_lyfter_inte.png)

---

## Steg 1: problemet, delar som var för sig är rätta

Så här ser verkstadens två delar ut. Vågen:

```csharp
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
```

Och släden:

```csharp
public class SleighLoader : ISleighLoader
{
    public const int MaxWeight = 500;

    // Släden räknar i KILO
    public bool CanLift(IEnumerable<int> weights) => weights.Sum() <= MaxWeight;
}
```

Båda klasserna gör exakt det de ska. Vågen svarar `450` för en nallebjörn, och det är rätt: 450 gram. Släden tål 500, och det är också rätt: 500 kilo. Testerna för båda är gröna.

Ser du felet? Det sitter **mellan** klasserna. Vågen pratar gram, släden pratar kilo, och ingen av dem har gjort något fel.

---

## Steg 2: ett unit test ser bara sin egen bit

Ett **unit test** (enhetstest) testar en liten bit i taget, och allt runt omkring byts mot låtsasdelar. Det är precis därför det är snabbt och pålitligt. Men det är också därför det **inte kan se** att två delar missförstår varandra. Låtsasdelen säger det du bett den säga, inte det den riktiga delen skulle ha sagt.

Ett **integrationstest** gör tvärtom: det tar **riktiga delar** och sätter ihop dem, och kollar att de fungerar tillsammans. Tänk på en bilfabrik. Varje del klarar sin egen provning: motorn startar, bromsarna bromsar. Men först när någon sätter ihop bilen och provkör den upptäcker man att bromsslangen inte når fram.

| | Unit test | Integrationstest |
|---|---|---|
| Vad testas | en liten bit (en klass, en metod) | flera riktiga delar ihop |
| Grannarna | låtsasdelar | riktiga delar |
| Hastighet | millisekunder | ofta sekunder |
| Hittar | fel i en bit | fel **mellan** bitar |
| Vanligt fel att leta efter | fel logik | olika antaganden, fel format, fel enhet |

---

## Steg 3: skriv integrationstestet

Vi sätter ihop planeraren med den riktiga vågen och den riktiga släden. Inga `Substitute.For`, inga fakes:

```csharp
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
```

Det är samma röda, gröna, blå som förut, och vi börjar i rött. En nallebjörn och ett tåg väger 1,65 kilo. Släden tål 500 kilo. Det borde gå galant. Men testet blir **rött**: `Expected: True, Actual: False`.

Varför? Planeraren skickar `450` och `1200` till släden. Släden tror att det är kilo, räknar ihop 1650 kilo, och vägrar lyfta. Felet syntes aldrig i enhetstesterna, för där fick släden egna, påhittade siffror.

*Det som hände är inget unikt för tomten. Det är ett av de vanligaste felen i riktiga system: två delar som var för sig är rätt, men som tolkar samma siffra olika.*

---

## Steg 4: lagningen, skriv enheten i namnet

Lösningen är liten. Vi låter **enheten stå i namnet**, så att ingen kan missförstå:

```csharp
public interface IPresentScale
{
    int WeighInGrams(string present);
}

public class SleighLoader : ISleighLoader
{
    public const int MaxWeightInGrams = 500_000;   // 500 kilo

    public bool CanLift(IEnumerable<int> weightsInGrams) => weightsInGrams.Sum() <= MaxWeightInGrams;
}
```

När vi kör om är alla tolv tester gröna, även integrationstestet. Och nästa utvecklare som läser `CanLift(weightsInGrams)` behöver inte gissa.

---

## Testpyramiden: hur många av vilket?

Om integrationstester hittar sådant som enhetstester missar, varför skriver vi inte bara integrationstester? Svaret är **kostnad**. De är långsammare, svårare att ställa in och svårare att felsöka: går testet rött vet du bara att *något* i kedjan är fel, inte *vad*.

Därför ritar man **testpyramiden** (en idé som brukar tillskrivas Mike Cohn):

```
        /\
       /E2E\          få: hela systemet, som en användare
      /------\
     /Integra-\       några: flera delar ihop
    /  tion    \
   /------------\
  /  Unit tests  \    många: små, snabba, billiga
 /________________\
```

- **Längst ner, många:** unit tests. De är snabba (millisekunder), billiga och pekar rakt på felet.
- **I mitten, några:** integrationstester. De kollar sömmarna: kod mot databas, klass mot klass.
- **Överst, få:** **E2E** (end-to-end, "från ände till ände"): hela programmet körs som en användare skulle göra. De är långsamma och sköra, så man har få.

En bra tumregel: när något går sönder, skriv testet så långt ner i pyramiden som möjligt. ![Testpyramiden byggd av presenter](../lectures/images/testpyramid_presenter.png)

Och glöm inte **glasstruten** (den omvända pyramiden): många E2E-tester och få unit tests. Den ser tilltalande ut ("vi testar ju allt!") men är dyr, långsam och går rött av slumpen.

---

## Proffsens tips

Fråga dig vid varje sömn i koden: *vem tror vad om den andra?* Enheter, format (datum, tecken), tidszoner och "kan det vara null?" är klassikerna. Skriv ett integrationstest för varje sömn som kostar mycket om den spricker, och låt enhetstesterna ta resten.

Och liknelsen: pyramiden är som kladdkakan. Du smakar på smeten flera gånger (unit tests), tar en provbit när den kommit ut (integration) och bjuder gästerna på hela kakan bara en gång (E2E).

---

## Hela koden

Den lagade versionen, fil för fil:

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

Integrationstestet:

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
