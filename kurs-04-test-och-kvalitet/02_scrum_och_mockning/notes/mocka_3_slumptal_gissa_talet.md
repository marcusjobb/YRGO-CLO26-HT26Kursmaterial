# Mocka 3: slumptal och spelet "Gissa talet"

> **Mockning, fyra små övningsnoter:** [1 Kundlista](mocka_1_kundlista_nsubstitute.md) · [2 En ofärdig klass](mocka_2_ofardig_klass.md) · 3 Slumptal och gissa talet (du är här) · [4 Person och ålder](mocka_4_person_och_alder.md)

Slumpen är det mest hatade beroendet i testvärlden. Ett test ska ge **samma svar varje gång**, och slumpen ger per definition ett nytt svar varje gång. Hur testar man något som styrs av tärningar?

Svaret: man tar ifrån koden dess tärningar och ger den våra egna.

## Spelet

Datorn tänker på ett hemligt tal mellan 1 och 100. Du gissar. Datorn säger "för lågt", "för högt" eller "rätt!". Och den räknar dina försök.

## Problemet: ett test som bara ibland är rött

Så här ser det ut om spelet slår sitt tal själv, med ett riktigt `Random`:

```csharp
var game = new GuessingGame();                   // slår ett riktigt slumptal inuti
Assert.Equal(GuessResult.TooLow, game.Guess(50)); // grönt ibland, rött ibland
```

Är det hemliga talet 73 är testet grönt. Är det 12 är det rött. Du kör det och det går bra. Du kör det på servern och det går dåligt. Det är ett **flaky test**, ett test som ibland ljuger. Det värsta som finns, för efter ett tag slutar alla lita på *alla* testerna.

## Mappar

Du fortsätter i `MockPractice`. Ny mapp:

```text
MockPractice/
└── Gissa/                             (den här noten)
    ├── IRandomNumber.cs
    ├── SystemRandom.cs
    ├── GuessResult.cs
    ├── GuessingGame.cs
    └── GuessingGameTests.cs
```

## Steg 1: ett kontrakt för "ge mig ett slumptal"

Vi gör som i de andra noterna: slumpen får ett interface. Spelet ska inte *slå* tärningen, det ska *be om* ett tal:

📁 `Gissa/IRandomNumber.cs`

```csharp
namespace MockPractice;

public interface IRandomNumber
{
    /// <summary>Ett slumptal från min (med) till max (utan).</summary>
    int Next(int minInclusive, int maxExclusive);
}
```

Lägg märke till kommentaren: "från min (med) till max (utan)". `Random.Next(1, 101)` ger tal från 1 till och med 100. Det är en klassisk fälla att slutvärdet **inte** ingår, och vi kommer att testa just det.

## Steg 2: den riktiga implementationen

I programmet ska det fortfarande vara riktigt slumpat. Den riktiga klassen är bara ett tunt skal runt .NET:s `Random`:

📁 `Gissa/SystemRandom.cs`

```csharp
namespace MockPractice;

/// <summary>Det riktiga slumptalet: Random från .NET.</summary>
public class SystemRandom : IRandomNumber
{
    public int Next(int minInclusive, int maxExclusive) => Random.Shared.Next(minInclusive, maxExclusive);
}
```

Den behöver inte testas. Den har ingen egen logik, bara en rad som skickar vidare. Ett test av den skulle bara testa att .NET fungerar.

> `Random` i .NET går faktiskt att mocka direkt, eftersom dess metoder är `virtual`. Men ett eget litet interface är tydligare: det säger precis vad *vi* behöver (ett tal mellan två gränser), inte allt som `Random` kan.

## Steg 3: spelet

Först resultatet av en gissning:

📁 `Gissa/GuessResult.cs`

```csharp
namespace MockPractice;

public enum GuessResult { TooLow, TooHigh, Correct }
```

Sedan själva spelet. Det hemliga talet hämtas i konstruktorn från `IRandomNumber`, och sedan är allt förutsägbart:

📁 `Gissa/GuessingGame.cs`

```csharp
namespace MockPractice;

public class GuessingGame
{
    private readonly int _secret;

    public int Attempts { get; private set; }

    public GuessingGame(IRandomNumber random)
    {
        _secret = random.Next(1, 101); // 1 till och med 100
    }

    public GuessResult Guess(int number)
    {
        Attempts++;
        if (number < _secret) return GuessResult.TooLow;
        if (number > _secret) return GuessResult.TooHigh;
        return GuessResult.Correct;
    }
}
```

Titta på `random.Next(1, 101)`. Det är *spelets* ansvar att be om rätt intervall.

## Steg 4: testerna

Nu bestämmer **vi** vilket tal slumpen "slår". Hjälpmetoden `GameWithSecret` gör det enkelt: ge mig ett spel där det hemliga talet är 42.

📁 `Gissa/GuessingGameTests.cs`

```csharp
namespace MockPractice;
using NSubstitute;

public class GuessingGameTests
{
    private static GuessingGame GameWithSecret(int secret)
    {
        var random = Substitute.For<IRandomNumber>();
        random.Next(1, 101).Returns(secret);
        return new GuessingGame(random);
    }

    [Theory]
    [InlineData(10, GuessResult.TooLow)]
    [InlineData(99, GuessResult.TooHigh)]
    [InlineData(42, GuessResult.Correct)]
    public void Guess_ComparesWithTheSecret(int guess, GuessResult expected)
    {
        var game = GameWithSecret(42);

        Assert.Equal(expected, game.Guess(guess));
    }

    [Fact]
    public void Attempts_CountsEveryGuess()
    {
        var game = GameWithSecret(42);

        game.Guess(1);
        game.Guess(2);
        game.Guess(42);

        Assert.Equal(3, game.Attempts);
    }

    [Fact]
    public void NewGame_AsksForANumberBetween1And100_Once()
    {
        var random = Substitute.For<IRandomNumber>();

        _ = new GuessingGame(random);

        random.Received(1).Next(1, 101);
    }
}
```

Gå igenom dem:

- **`Guess_ComparesWithTheSecret`** är ett `[Theory]` som kör samma test tre gånger: gissa 10 (för lågt), 99 (för högt) och 42 (rätt). Det är *spelets* jämförelse som bevisas.
- **`Attempts_CountsEveryGuess`** gissar tre gånger och kontrollerar att räknaren visar 3.
- **`NewGame_AsksForANumberBetween1And100_Once`** kontrollerar att spelet bad om ett tal, *en* gång, och i *rätt intervall* (`Next(1, 101)`). Här ser du `Received` göra ett riktigt jobb: det är en regel i spelet som vi inte kan se på annat sätt, eftersom slumpen bara ger oss ett tal.

Och en detalj: `random.Next(1, 101).Returns(secret)` svarar *bara* när intervallet är exakt 1 och 101. Ber spelet om något annat intervall får det `0` tillbaka, och testerna blir röda. Det är en bra bieffekt.

<!-- WOW-MOMENT: ändra 101 till 100 i spelet och se tre testfall bli röda, fast spelet "ser" rätt ut -->

## Prova själv: bryt spelet

Ändra `random.Next(1, 101)` till `random.Next(1, 100)` i `GuessingGame.cs`. Spelet ser fortfarande ut att fungera, men nu kan det hemliga talet aldrig bli 100. Det är exakt den sortens fel som ingen märker förrän en användare klagar.

Kör testerna. Tre blir röda: `NewGame_AsksForANumberBetween1And100_Once` (spelet bad om fel intervall) och två av fallen i `Guess_ComparesWithTheSecret`. Varför de två? Mocken svarar bara på `Next(1, 101)`. Ber spelet om något annat får det `0` tillbaka, och då är det hemliga talet 0 i testet. Det är en bra bieffekt: mocken skyddar intervallet åt dig.

Ångra ändringen.

## 🟢 Prova själv

Låt mocken svara med två olika hemliga tal till två olika spel i rad: 7 och 63. Kontrollera att båda spelen blir "rätt" när du gissar sitt eget tal.

<details>
<summary>Lösningsförslag</summary>

```csharp
[Fact]
public void TwoGames_CanHaveTwoDifferentSecrets()
{
    var random = Substitute.For<IRandomNumber>();
    random.Next(1, 101).Returns(7, 63);

    var first = new GuessingGame(random);
    var second = new GuessingGame(random);

    Assert.Equal(GuessResult.Correct, first.Guess(7));
    Assert.Equal(GuessResult.Correct, second.Guess(63));
}
```

`Returns(7, 63)` ger 7 första gången någon frågar och 63 andra gången, precis som `NextInQueue` i not 1.

</details>

## Proffsens tips

Allt som är *slumpat, beroende av tiden eller kommer utifrån* är ett beroende, och ska in genom konstruktorn. Slumptal, `DateTime.Now`, `Guid.NewGuid()`: alla tre gör ett test olika från körning till körning. På jobbet är en av de vanligaste orsakerna till "det fungerar på min dator" ett test som läser av klockan eller slår en tärning. Det är som att försöka testa en kladdkaka som ibland blir en sockerkaka: du vet inte om receptet eller ugnen är problemet.

**Nästa:** [4 Person och ålder](mocka_4_person_och_alder.md). Där handlar det om klockan.

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
