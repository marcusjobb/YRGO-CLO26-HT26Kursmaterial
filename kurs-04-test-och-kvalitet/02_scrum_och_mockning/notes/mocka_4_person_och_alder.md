# Mocka 4: en person, ett födelsedatum och en ålder som ändras varje dag

> **Mockning, fyra små övningsnoter:** [1 Kundlista](mocka_1_kundlista_nsubstitute.md) · [2 En ofärdig klass](mocka_2_ofardig_klass.md) · [3 Slumptal och gissa talet](mocka_3_slumptal_gissa_talet.md) · 4 Person och ålder (du är här)

Vi ska göra en klass `Person` med ett namn, ett födelsedatum och en ålder. Det låter enkelt. Men åldern har en finess: **den ändras varje dag**. I morgon fyller Leia år, och då ska hennes ålder stiga med ett, utan att någon rör objektet.

Det betyder att åldern *inte* får sparas som ett tal när personen skapas. Den ska **räknas ut varje gång någon frågar**, med hjälp av dagens datum. Och dagens datum är ett beroende, precis som slumpen i not 3.

## Problemet: tiden är ett beroende

Vad händer om `Person` själv läser `DateTime.Now`? Då får du olika svar beroende på när du kör testet. Ett test som är grönt idag är rött den 24 december, som är Leias födelsedag. Det är ett test med tidsinställd bomb.

Lösningen är den vanliga: vi låter klassen *be om* dagens datum, så att testet kan bestämma vilken dag det är.

## Mappar

```text
MockPractice/
└── Alder/                             (den här noten)
    ├── IClock.cs
    ├── SystemClock.cs
    ├── Person.cs
    └── PersonTests.cs
```

## Steg 1: ett kontrakt för "vad är det för dag"

📁 `Alder/IClock.cs`

```csharp
namespace MockPractice;

public interface IClock
{
    DateOnly Today { get; }
}
```

Bara en egenskap. Vi behöver bara veta dagens datum. Vi använder `DateOnly`, för åldern bryr sig inte om klockslaget.

## Steg 2: den riktiga klockan

📁 `Alder/SystemClock.cs`

```csharp
namespace MockPractice;

/// <summary>Den riktiga klockan: dagens datum från datorn.</summary>
public class SystemClock : IClock
{
    public DateOnly Today => DateOnly.FromDateTime(DateTime.Now);
}
```

Ett tunt skal, precis som `SystemRandom`. Ingen logik, inget test.

## Steg 3: Person

Titta på `Age`. Det är **en egenskap med bara `get`** (ingen `set`), och den räknar varje gång:

📁 `Alder/Person.cs`

```csharp
namespace MockPractice;

public class Person
{
    private readonly IClock _clock;

    public string Name { get; }
    public DateOnly Birthday { get; }

    // Ingen lagrad siffra: åldern räknas ut varje gång någon frågar.
    public int Age
    {
        get
        {
            var today = _clock.Today;
            var age = today.Year - Birthday.Year;
            if (today < Birthday.AddYears(age)) age--;
            return age;
        }
    }

    public Person(string name, DateOnly birthday, IClock clock)
    {
        Name = name;
        Birthday = birthday;
        _clock = clock;
    }
}
```

Läs `Age` rad för rad:

1. Vi frågar klockan vilken dag det är.
2. Vi tar årets skillnad: `2026 - 2000 = 26`.
3. Men har personen inte fyllt år *än i år*? Då är hen ett år yngre. `Birthday.AddYears(age)` ger årets födelsedag, och är `today` före den, räknar vi ner med ett.

Notera också att `Age` inte lagras i något fält. Det är det som gör att den "ändras varje dag".

## Steg 4: testerna

Vi bestämmer vilken dag klockan visar. Leia är född den 24 december 2000:

📁 `Alder/PersonTests.cs`

```csharp
namespace MockPractice;
using NSubstitute;

public class PersonTests
{
    private static readonly DateOnly Birthday = new(2000, 12, 24);

    [Fact]
    public void Age_IsStillTheOldOne_TheDayBeforeTheBirthday()
    {
        // Arrange: klockan står på dagen före födelsedagen.
        var clock = Substitute.For<IClock>();
        clock.Today.Returns(new DateOnly(2026, 12, 23));
        var leia = new Person("Leia", Birthday, clock);

        // Act + Assert
        Assert.Equal(25, leia.Age);
    }

    [Fact]
    public void Age_GoesUpByOne_OnTheBirthday()
    {
        var clock = Substitute.For<IClock>();
        clock.Today.Returns(new DateOnly(2026, 12, 24));
        var leia = new Person("Leia", Birthday, clock);

        Assert.Equal(26, leia.Age);
    }

    [Fact]
    public void Age_IsCalculatedAgain_WhenTheDayChanges()
    {
        // Arrange: första frågan får ett datum, nästa fråga får dagen efter.
        var clock = Substitute.For<IClock>();
        clock.Today.Returns(new DateOnly(2026, 12, 23), new DateOnly(2026, 12, 24));
        var leia = new Person("Leia", Birthday, clock);

        // Act
        var before = leia.Age;
        var after = leia.Age;

        // Assert
        Assert.Equal(25, before);
        Assert.Equal(26, after);
    }
}
```

Tre tester, och alla tre bevisar något om **`Person`**:

- **`Age_IsStillTheOldOne_TheDayBeforeTheBirthday`:** klockan står på 23 december 2026, och Leia är 25. Hon fyller 26 imorgon.
- **`Age_GoesUpByOne_OnTheBirthday`:** klockan står på 24 december, och nu är hon 26. Det är en *gränsfall*, och gränsfall är där buggarna bor.
- **`Age_IsCalculatedAgain_WhenTheDayChanges`:** det här är hela poängen med noten. `Returns(a, b)` ger olika datum i följd: första gången någon frågar är det den 23:e, andra gången den 24:e. Vi frågar `Age` två gånger och får två olika svar. Det visar att åldern *räknas om varje gång*.

Kör `dotnet test`. Tre gröna.

<!-- WOW-MOMENT: ändra Age till en lagrad siffra och se testet om dagen som ändras bli rött -->

## Prova själv: skapa buggen

Det vanligaste misstaget när man skriver den här klassen är att räkna ut åldern *en gång* i konstruktorn och spara den. Gör det. Byt ut egenskapen mot:

```csharp
public int Age { get; }

public Person(string name, DateOnly birthday, IClock clock)
{
    Name = name;
    Birthday = birthday;
    _clock = clock;

    var today = clock.Today;
    Age = today.Year - birthday.Year;
    if (today < birthday.AddYears(Age)) Age--;
}
```

Kör testerna. Vilket test blir rött, och varför? Svar: `Age_IsCalculatedAgain_WhenTheDayChanges`. Åldern räknades ut en gång, och bryr sig inte om att nästa fråga kommer en dag senare. Hade vi inte haft det testet hade buggen levt i produktion tills någon firade en födelsedag.

Ångra ändringen.

## 🟢 Prova själv

Skriv ett test som kontrollerar att en person som är född *samma dag som klockan visar* är 0 år.

<details>
<summary>Lösningsförslag</summary>

```csharp
[Fact]
public void Age_IsZero_OnTheDayOfBirth()
{
    var clock = Substitute.For<IClock>();
    clock.Today.Returns(Birthday);
    var grogu = new Person("Grogu", Birthday, clock);

    Assert.Equal(0, grogu.Age);
}
```

Du kan använda `Birthday` direkt som "idag", eftersom det är samma datum.

</details>

## Det finns en inbyggd variant

Sedan .NET 8 finns klassen `TimeProvider` inbyggd, som gör samma sak som vår `IClock`. Det finns också ett testpaket (`Microsoft.Extensions.TimeProvider.Testing`) med en klocka du kan ställa fram. På ett riktigt jobb är det ofta det du ska välja. Vi bygger vår egen här för att du ska *se* hur det fungerar, och principen är exakt densamma.

## Proffsens tips

Tiden är det vanligaste dolda beroendet. Sök efter `DateTime.Now` och `DateTime.UtcNow` i en gammal kodbas och du hittar en lista över allt som är svårt att testa. Och glöm aldrig gränsfallen: dagen före, dagen på, dagen efter. Det är där tidsbuggar bor, precis som kladdkakan som ser färdig ut på ytan men är rå i mitten.

**Det var den sista noten.** Du har nu mockat en lista, en ofärdig klass, slumpen och tiden. Det är de fyra vanligaste ställena där mockning behövs.

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
