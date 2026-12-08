# Jultomten_live: kod och tester

> **Läs först:** lektionens anteckningar förklarar bakgrunden, alltså vad ett testprojekt är och hur du kopplar in xUnit.
>
> - [Koppla in xUnit: ett testprojekt bredvid din kod](../notes/koppla_in_xunit.md)
> - [Genväg: en färdig projektmall med konsolapp och xUnit](../notes/projektmall_konsol_xunit.md)
> - [TDD: skriv testet först](../notes/tdd_artikel_csharp_boken.md)

Här är koden från Jultomten_live, bit för bit. Under varje kodbit står vad den gör och vad du ska lägga märke till. Hela koden samlad finns längst ner. Testrapporten finns i [testrapport_jultomten_live.md](testrapport_jultomten_live.md).

Projektet har två delar:

| Del | Innehåll |
|-----|----------|
| `Jultomten_live` | Programmet: små klasser med logik (`ChildRegistry`, `CookieJar`, `GiftBag`, `NiceList`, `Greeter`) |
| `Jultomten_live.Tests` | xUnit-testerna som kontrollerar att klasserna beter sig som vi vill |

Testerna är skrivna i tre steg som du kommer att se om och om igen: **Arrange** (ställ in indata), **Act** (anropa koden) och **Assert** (kontrollera svaret).

---

## ChildRegistry: är texten en ålder?

Metoden tar emot text och ska ge tillbaka en ålder som tal, eller `null` om texten inte duger. Först sorterar vi bort tomma texter:

```cs
public static int? ParseChildAge(string input)
{
    if (string.IsNullOrWhiteSpace(input)) return null;
    if (string.IsNullOrEmpty(input)) return null;
```

Lägg märke till returtypen `int?`. Frågetecknet betyder "ett heltal, eller ingenting". Det är så vi kan säga "det här var ingen ålder" utan att kasta ett undantag. Fundera också: behövs den andra `if`-raden, eller räcker den första?

Sedan försöker vi göra om texten till ett tal:

```cs
    if (!int.TryParse(input, out int age))
        return null;
```

`TryParse` kraschar aldrig. Den svarar `true` eller `false` och lägger talet i `age` om det gick. Texten `"sju"` blir `false`, och då returnerar vi `null`.

Till sist kontrollerar vi att åldern är rimlig:

```cs
    if (age < 0 || age > 17)
        return null;

    return int.Parse(input);
}
```

Barn är 0 till 17 år. Allt annat blir `null`. Titta på sista raden: vi har redan talet i `age`. Varför tolkar vi texten en gång till?

Testet kontrollerar att text inte är en ålder:

```cs
[Fact]
public void Text_is_not_an_age()
{
    // Arrange
    string input = "sju";

    // Act
    var age = ChildRegistry.ParseChildAge(input);

    // Assert
    Assert.Null(age);
}
```

`[Fact]` markerar att det här är ett test. `Assert.Null` är lyckat om svaret är `null`. Det finns bara ett test, så det mesta i metoden är ännu inte kontrollerat. Vilka gränsvärden skulle du testa? Tips: `-1`, `0`, `17` och `18`.

---

## CookieJar: kakor till renarna

Tomten delar kakor lika mellan renarna. Först en vakt som stoppar omöjliga fall:

```cs
public static int CookiesPerReindeer(int cookies, int reindeer)
{
    if (reindeer <= 0)
        throw new ArgumentOutOfRangeException(nameof(reindeer), "Tomten behöver minst en ren.");

    return cookies / reindeer;
}
```

Att dela med noll kraschar programmet, så vi kastar ett eget undantag med ett begripligt meddelande. `nameof(reindeer)` ger parameterns namn utan att vi skriver det för hand. Det går inte sönder om vi byter namn på parametern.

Lägg märke till att `cookies / reindeer` är heltalsdivision. Vad blir `10 / 3`? Och vad hände med den sista kakan?

Testet kontrollerar att noll renar vägras:

```cs
[Fact]
public void Zero_reindeer_is_refused()
{
    // Arrange
    int cookies = 10;
    int reindeer = 0;

    // Act + Assert
    Assert.Throws<ArgumentOutOfRangeException>(
        () => CookieJar.CookiesPerReindeer(cookies, reindeer));
}
```

När vi väntar oss ett undantag slår vi ihop Act och Assert. Pilen `() =>` är koden som ska krascha, och `Assert.Throws` kontrollerar att det blev just den sortens krasch.

---

## GiftBag: presentsäcken

Säcken tar emot en lista presenter. Konstruktorn vägrar `null`:

```cs
public GiftBag(string[] gifts)
{
    ArgumentNullException.ThrowIfNull(gifts);
        _gifts = gifts;
}
```

`ThrowIfNull` är en genväg för "om det är null, kasta". Sedan sparar vi listan i fältet `_gifts`. Fundera: vad händer om någon ändrar arrayen utifrån efteråt? Pekar säcken på samma lista?

Indexeraren låter oss skriva `bag[1]` som om säcken vore en lista:

```cs
public string this[int position]
{
    get
    {
        if (position < 0 || position >= _gifts.Length)
            throw new ArgumentOutOfRangeException(
                nameof(position), "Så många presenter finns inte i säcken.");

        return _gifts[position];
    }
}
```

Vi kontrollerar själva att positionen finns, så att vi kan ge ett eget meddelande på svenska. Positionerna börjar på 0. En säck med två presenter har alltså position 0 och 1, men inte 2.

Testet kontrollerar just det:

```cs
[Fact]
public void Position_outside_the_bag_is_refused()
{
    // Arrange
    var bag = new GiftBag(["Docka", "Bil"]);

    // Act + Assert
    Assert.Throws<ArgumentOutOfRangeException>(() => bag[2]);
}
```

`["Docka", "Bil"]` är en kortare skrivning för en ny lista. Vi testar position 2, den första som är *för stor*. Gränsvärden är där fel brukar gömma sig.

Sedan en metod som plockar ut första bokstaven i en önskan:

```cs
public static string FirstLetterOfWish(string wish)
{
    // får ej vara null
    // får ej vara ""
    if (string.IsNullOrEmpty(wish)) return "";
    // får ej vara "   "
    if (string.IsNullOrWhiteSpace(wish)) return "";
    // Tar bort spaces innan och efter
    wish = wish.Trim();
    if (wish.Length < 1) return "";

    return wish.Trim()[0].ToString().ToUpper();
}
```

Kommentarerna i koden är regler vi skrev innan vi skrev koden: null, tomt och blanksteg ska ge `""`. `Trim()` tar bort blanksteg i början och slutet, och `[0]` är första tecknet. Sedan görs det till en text och till versal. Bokstäver som å, ä och ö fungerar, och det kontrollerar vi i testerna nedan.

Testerna för den här metoden använder `[Theory]`. Ett `[Fact]` har en enda indata. En `[Theory]` kör samma test flera gånger, en gång per `[InlineData]`:

```cs
[Theory]
[InlineData("")]
[InlineData(" ")]
[InlineData("     ")]
[InlineData("\t")]
[InlineData("\n")]
[InlineData(" \t \n ")]
public void Empty_or_whitespace_returns_empty_string(string wish)
{
    var result = GiftBag.FirstLetterOfWish(wish);

    Assert.Equal("", result);
}
```

Det blir sex tester på en gång. `\t` är en tabb och `\n` en radbrytning, och de räknas också som "blanka".

Här har varje rad två värden: önskan och det vi väntar oss:

```cs
[Theory]
[InlineData("åka skidor", "Å")]
[InlineData("ägg", "Ä")]
[InlineData("önskelista", "Ö")]
public void Handles_swedish_letters(string wish, string expected)
{
    var result = GiftBag.FirstLetterOfWish(wish);

    Assert.Equal(expected, result);
}
```

`Assert.Equal(expected, result)` tar alltid det förväntade först och det faktiska sedan. Byter man plats blir felmeddelandet förvirrande. Se hela filen längst ner för alla testerna.

---

## NiceList: städa och godkänn namn

Först metoden som städar ett namn:

```cs
public static string GetProperName(string? name)
{
    if (string.IsNullOrEmpty(name))
        return "";

    if (string.IsNullOrWhiteSpace(name))
        return "";

    name = name.Trim();
    name = Regex.Replace(name.Trim(), @"\s+", " ");

    return name;
}
```

`string?` betyder att `null` är tillåtet som indata. `Trim()` tar bort blanksteg i kanterna, och `Regex.Replace` med `\s+` ersätter *flera* blanksteg i rad med ett enda mellanslag. Namnet `"  Pelle   Kanin "` blir alltså `"Pelle Kanin"`. Reguljära uttryck är en egen vecka i kursen, så ta dem i lugn takt.

Sedan metoden som avgör om ett namn är godkänt:

```cs
public static bool IsValidChildName(string? name)
{
    if (string.IsNullOrEmpty(name))
        return false;

    if (string.IsNullOrWhiteSpace(name))
        return false;

    name = GetProperName(name);
    return name.Length >= 2;
}
```

Den städar först och räknar sedan längden. Ett namn måste ha minst två tecken. Därför är `"  X"` inte godkänt, trots att texten är tre tecken lång, men `"  Pelle  Kanin  "` är det.

Testerna ligger i filen `GreeterTests.cs`, fast de testar `NiceList`. Titta på namnen. Stämmer de med vad testen faktiskt kontrollerar?

```cs
[Fact]
public void Null_is_not_a_valid_name_with_spaces()
{
    // Arrange
    string? name = "  X";

    // Act
    var result = NiceList.IsValidChildName(name);

    // Assert
    Assert.False(result);
}
```

Ett bra testnamn berättar vad som testas. Här står det "Null", men indatan är `"  X"`. Det är en bra övning att byta namn så att namnet och testet stämmer överens.

---

## Greeter: den minsta klassen

```cs
public static string Greet(string name)
{
    return $"Hej {name}!";
}
```

`$"..."` är en *interpolerad sträng*: det som står i `{ }` byts mot variabelns värde. Det här är den enda klassen utan tester. Vad skulle du testa, och vad ska hända om `name` är `null`?

---

## Hela koden

### ChildRegistry.cs

```cs
using System;
using System.Collections.Generic;
using System.Text;

namespace Jultomten_live
{
    public class ChildRegistry
    {
        public static int? ParseChildAge(string input)
        {
            if (string.IsNullOrWhiteSpace(input)) return null;
            if (string.IsNullOrEmpty(input)) return null;

            if (!int.TryParse(input, out int age))
                return null;

            if (age < 0 || age > 17)
                return null;

            return int.Parse(input);
        }
    }
}
```

### CookieJar.cs

```cs
using System;
using System.Collections.Generic;
using System.Text;

namespace Jultomten_live
{
    public class CookieJar
    {
        public static int CookiesPerReindeer(int cookies, int reindeer)
        {
            if (reindeer <= 0)
                throw new ArgumentOutOfRangeException(nameof(reindeer), "Tomten behöver minst en ren.");

            return cookies / reindeer;
        }
    }
}
```

### GiftBag.cs

```cs
using System;
using System.Collections.Generic;
using System.Text;

namespace Jultomten_live
{
    public class GiftBag
    {
        private readonly string[] _gifts;

        public GiftBag(string[] gifts)
        {
            ArgumentNullException.ThrowIfNull(gifts);
                _gifts = gifts;
        }

        public string this[int position]
        {
            get
            {
                if (position < 0 || position >= _gifts.Length)
                    throw new ArgumentOutOfRangeException(
                        nameof(position), "Så många presenter finns inte i säcken.");

                return _gifts[position];
            }
        }

        public static string FirstLetterOfWish(string wish)
        {
            // får ej vara null
            // får ej vara ""
            if (string.IsNullOrEmpty(wish)) return "";
            // får ej vara "   "
            if (string.IsNullOrWhiteSpace(wish)) return "";
            // Tar bort spaces innan och efter
            wish = wish.Trim();
            if (wish.Length < 1) return "";

            return wish.Trim()[0].ToString().ToUpper();
        }
    }
}
```

### NiceList.cs

```cs
using System.Text.RegularExpressions;

namespace Jultomten_live;

public static class NiceList
{
    public static bool IsValidChildName(string? name)
    {
        if (string.IsNullOrEmpty(name))
            return false;

        if (string.IsNullOrWhiteSpace(name))
            return false;

        name = GetProperName(name);
        return name.Length >= 2;
    }

    public static string GetProperName(string? name)
    {
        if (string.IsNullOrEmpty(name))
            return "";

        if (string.IsNullOrWhiteSpace(name))
            return "";

        name = name.Trim();
        name = Regex.Replace(name.Trim(), @"\s+", " ");

        return name;
    }
}
```

### Greeter.cs

```cs
namespace Jultomten_live;

public static class Greeter
{
    public static string Greet(string name)
    {
        return $"Hej {name}!";
    }
}
```

### ChildRegistryTests.cs

```cs
using System;
using System.Collections.Generic;
using System.Text;

namespace Jultomten_live.Tests
{
    public class ChildRegistryTests
    {
        [Fact]
        public void Text_is_not_an_age()
        {
            // Arrange
            string input = "sju";

            // Act
            var age = ChildRegistry.ParseChildAge(input);

            // Assert
            Assert.Null(age);
        }


    }
}
```

### CookieJarTests.cs

```cs
using System;
using System.Collections.Generic;
using System.Text;

namespace Jultomten_live.Tests
{
    public class CookieJarTests
    {
        [Fact]
        public void Zero_reindeer_is_refused()
        {
            // Arrange
            int cookies = 10;
            int reindeer = 0;

            // Act + Assert
            Assert.Throws<ArgumentOutOfRangeException>(
                () => CookieJar.CookiesPerReindeer(cookies, reindeer));
        }
    }
}
```

### GiftBagTests.cs

```cs
using System;
using System.Collections.Generic;
using System.Text;

namespace Jultomten_live.Tests
{
    public class GiftBagTests
    {
        [Fact]
        public void Position_outside_the_bag_is_refused()
        {
            // Arrange
            var bag = new GiftBag(["Docka", "Bil"]);

            // Act + Assert
            Assert.Throws<ArgumentOutOfRangeException>(() => bag[2]);
        }
    }
}
```

### GreeterTests.cs

```cs
namespace Jultomten_live.Tests;
using Jultomten_live;

public class GreeterTests
{
    [Fact]
    public void Null_is_not_a_valid_name()
    {
        // Arrange
        string? name = null;

        // Act
        var result = NiceList.IsValidChildName(name);

        // Assert
        Assert.False(result);
    }

    [Fact]
    public void Null_is_not_a_valid_name_with_spaces()
    {
        // Arrange
        string? name = "  X";

        // Act
        var result = NiceList.IsValidChildName(name);

        // Assert
        Assert.False(result);
    }

    [Fact]
    public void Null_is_a_valid_name_with_too_many_spaces()
    {
        // Arrange
        string? name = "  Pelle  Kanin  ";

        // Act
        var result = NiceList.IsValidChildName(name);

        // Assert
        Assert.True(result);
    }


}
```

### FirstLetterOfWishTests.cs

```cs
namespace Jultomten_live.Tests;

public class FirstLetterOfWishTests
{
    [Fact]
    public void Null_returns_empty_string()
    {
        var result = GiftBag.FirstLetterOfWish(null!);

        Assert.Equal("", result);
    }

    [Theory]
    [InlineData("")]
    [InlineData(" ")]
    [InlineData("     ")]
    [InlineData("\t")]
    [InlineData("\n")]
    [InlineData(" \t \n ")]
    public void Empty_or_whitespace_returns_empty_string(string wish)
    {
        var result = GiftBag.FirstLetterOfWish(wish);

        Assert.Equal("", result);
    }

    [Theory]
    [InlineData("cykel", "C")]
    [InlineData("Lego", "L")]
    [InlineData("x", "X")]
    public void Returns_first_letter_as_uppercase(string wish, string expected)
    {
        var result = GiftBag.FirstLetterOfWish(wish);

        Assert.Equal(expected, result);
    }

    [Theory]
    [InlineData("  docka", "D")]
    [InlineData("docka  ", "D")]
    [InlineData("\t\n  pussel", "P")]
    public void Ignores_leading_whitespace(string wish, string expected)
    {
        var result = GiftBag.FirstLetterOfWish(wish);

        Assert.Equal(expected, result);
    }

    [Theory]
    [InlineData("åka skidor", "Å")]
    [InlineData("ägg", "Ä")]
    [InlineData("önskelista", "Ö")]
    public void Handles_swedish_letters(string wish, string expected)
    {
        var result = GiftBag.FirstLetterOfWish(wish);

        Assert.Equal(expected, result);
    }

    [Theory]
    [InlineData("1000 kr", "1")]
    [InlineData("!!!", "!")]
    public void Digits_and_symbols_are_returned_unchanged(string wish, string expected)
    {
        var result = GiftBag.FirstLetterOfWish(wish);

        Assert.Equal(expected, result);
    }

    [Fact]
    public void Only_the_first_letter_is_returned()
    {
        var result = GiftBag.FirstLetterOfWish("trumpet");

        Assert.Single(result);
    }
}
```

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
