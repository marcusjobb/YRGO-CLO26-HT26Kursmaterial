# 🕵️ Gissa metoden, sida 3

Sista sidan, och den är för dig som vill ha en nöt att knäcka. 🥜 Samma lek: jag berättar **hur metoden beter sig**, du gissar koden.

Den här gången finns det en **fälla**. I en av övningarna räcker tre exempel för att gissa **fel**. Det är ingen slump: just det är lärdomen. Ett grönt test bevisar inte att koden är rätt, bara att den klarar *just det testet*.

Den här sidan är **fredagens läxa**, och du kan ta med frågor till handledningen kl 09–11. Ingen deadline.

Kunden pratar som vanligt:

> Om vi antar att jag **X**, så vill jag att **Y** ska hända när jag **Z**.

Lägg metoderna i klassen `Workshop`.

## 🏆 Tomtenivå

| Klara övningar | Din nivå |
|---|---|
| 0–1 | 🧝 Nisse |
| 2 | 🎒 Tomtens hjälpreda |
| 3 | 🎅 Tomten själv |
| 3, och du hittade fällan **innan** jag avslöjade den | 👑 Tomtens bäste vän |

**Gissa fel med flit!** Skriv den enkla, lite lata lösningen först. **Ropa ut** den (eller skriv den i chatten under handledningen). Se testerna bli röda. Rött är ett tips, inte ett straff. 🔴

---

## 🔴 Övning 1: Önskelistan städas

> **Scen.** Postsäcken är full. Nissen Pelle drar upp en lapp: *"Dockaaa,,, bil , "*. Nissen Lisa suckar: *"Vem skrev det här? Spindeln?"* 🕷️ Tomten vill ha **rena listor**, annars blir det fel present.

Barnen skriver sina önskelistor för hand, och de blir rörigt. Skriv en metod `CleanWishList` som tar en text, `string? text`, med önskningar separerade av komma, och ger tillbaka en `string[]`.

1. Om vi antar att jag ger **`"docka, bil"`**, så vill jag att jag får **`["docka", "bil"]`** när jag anropar `CleanWishList`.
2. Om vi antar att jag ger **`" docka ,, bil , "`** (mellanslag, dubbla komman och ett komma på slutet), så vill jag att jag får **`["docka", "bil"]`** när jag anropar `CleanWishList`.
3. Om vi antar att jag ger **`null`, en tom text eller bara mellanslag**, så vill jag att jag får **en tom lista** (inget fel!) när jag anropar `CleanWishList`.

<details>
<summary>Tips</summary>

1. Börja med vakten: är texten `null`, tom eller bara blanksteg ska du lämna tillbaka en tom lista direkt.
2. `text.Split(',')` delar vid komma. Finns det alternativ som både trimmar och slänger tomma delar?
3. `Split(',', StringSplitOptions.RemoveEmptyEntries | StringSplitOptions.TrimEntries)` gör båda sakerna på en gång.

</details>

<details>
<summary>Testkod (AAA)</summary>

```csharp
public class CleanWishListTests
{
    [Fact]
    public void Two_wishes_are_split()
    {
        // Arrange
        string text = "docka, bil";

        // Act
        var wishes = Workshop.CleanWishList(text);

        // Assert
        Assert.Equal(["docka", "bil"], wishes);
    }

    [Fact]
    public void Mess_is_cleaned_up()
    {
        // Arrange
        string text = " docka ,, bil , ";

        // Act
        var wishes = Workshop.CleanWishList(text);

        // Assert
        Assert.Equal(["docka", "bil"], wishes);
    }

    [Theory]
    [InlineData(null)]
    [InlineData("")]
    [InlineData("   ")]
    public void Nothing_gives_an_empty_list(string? text)
    {
        // Act
        var wishes = Workshop.CleanWishList(text);

        // Assert
        Assert.Empty(wishes);
    }
}
```

</details>

<details>
<summary>Lösningsförslag</summary>

```csharp
public static string[] CleanWishList(string? text)
{
    if (string.IsNullOrWhiteSpace(text))
        return [];

    return text.Split(',', StringSplitOptions.RemoveEmptyEntries | StringSplitOptions.TrimEntries);
}
```

</details>

---

## 🔴 Övning 2: Skottåret (⚠️ fällan)

> **Scen.** Tomtens gamla kalender säger att år 1900 hade 29 februari. Tomten kollar sina anteckningar: *"Det kan inte stämma … eller?"* 🤨

> 🎭 **Twist:** en enkel regel klarar alla tre exemplen. Men den är **fel**. Gissa den enkla regeln, **ropa ut den**, och kör sedan 1900.

Tomtens kalender behöver veta om februari har 29 dagar. Skriv en metod `IsLeapYear` som tar ett årtal, `int year`.

1. Om vi antar att jag ger **2024**, så vill jag att jag får **`true`** när jag anropar `IsLeapYear`.
2. Om vi antar att jag ger **2027**, så vill jag att jag får **`false`** när jag anropar `IsLeapYear`.
3. Om vi antar att jag ger **2028**, så vill jag att jag får **`true`** när jag anropar `IsLeapYear`.

Skriv din gissning, kör de tre testerna. Gröna? Bra. **Men är du säker på att du har rätt?** 🤨

<details>
<summary>Tips</summary>

1. Alla tre exemplen klaras av en mycket enkel regel. Vilken? Skriv den först.
2. Nu kommer fällan: kör din metod på **1900** och **2000**. Är du säker på vad som är rätt?
3. Verklig regel: delbart med 4 är skottår, **utom** när det är delbart med 100, **utom igen** när det är delbart med 400.

</details>

<details>
<summary>Testkod (AAA)</summary>

```csharp
public class IsLeapYearTests
{
    [Fact]
    public void Year_2024_is_a_leap_year()
    {
        // Arrange
        int year = 2024;

        // Act
        var result = Workshop.IsLeapYear(year);

        // Assert
        Assert.True(result);
    }

    [Fact]
    public void Year_2027_is_not_a_leap_year()
    {
        // Arrange
        int year = 2027;

        // Act
        var result = Workshop.IsLeapYear(year);

        // Assert
        Assert.False(result);
    }

    [Fact]
    public void Year_2028_is_a_leap_year()
    {
        // Arrange
        int year = 2028;

        // Act
        var result = Workshop.IsLeapYear(year);

        // Assert
        Assert.True(result);
    }

    // Fällan: de här två fanns inte i kundens meningar.
    [Fact]
    public void Year_1900_is_not_a_leap_year()
    {
        // Arrange
        int year = 1900;

        // Act
        var result = Workshop.IsLeapYear(year);

        // Assert
        Assert.False(result);
    }

    [Fact]
    public void Year_2000_is_a_leap_year()
    {
        // Arrange
        int year = 2000;

        // Act
        var result = Workshop.IsLeapYear(year);

        // Assert
        Assert.True(result);
    }
}
```

</details>

<details>
<summary>Lösningsförslag</summary>

```csharp
public static bool IsLeapYear(int year)
{
    return year % 4 == 0 && (year % 100 != 0 || year % 400 == 0);
}
```

Metoden `year % 4 == 0` klarar de tre första testerna, men inte 1900. Det är hela poängen.

</details>

---

## 🔴 Övning 3: Hur många presenter?

> **Scen.** Ett barn skriver *"sju"*. Ett annat skriver *"-3"*. Ett tredje skriver *"1001"* och tittar hoppfullt på Tomten. Tomten: *"Det första var ingen siffra. De andra var siffror, men … nej."* 🎁

Ett barn skriver in hur många presenter det vill ha, som text. Skriv en metod `ParseGiftCount` som tar `string? input` och ger tillbaka ett `int?` (ett heltal, eller `null`).

1. Om vi antar att jag ger **`" 12 "`** (med mellanslag runt), så vill jag att jag får **`12`** när jag anropar `ParseGiftCount`.
2. Om vi antar att jag ger **`"sju"`, en tom text eller `null`**, så vill jag att jag får **`null`** (det var ingen siffra) när jag anropar `ParseGiftCount`.
3. Om vi antar att jag ger **`"-3"` eller `"1001"`** (ett riktigt tal, men omöjligt), så vill jag att jag får ett **`ArgumentOutOfRangeException`** när jag anropar `ParseGiftCount`.

Märk skillnaden: *ingen siffra alls* ger `null`, men *en siffra som är orimlig* ger ett fel. Varför tror du att kunden vill ha det så?

<details>
<summary>Tips</summary>

1. `int.TryParse` kraschar aldrig. Den svarar `true` eller `false`, och lägger talet i en `out`-variabel.
2. Först: gick det att tolka som tal? Nej, då `null`. Sedan: är talet rimligt? Nej, då ett fel.
3. Rimligt är 0 till och med 1000. `TryParse` tål mellanslag runt talet utan att du trimmar själv.

</details>

<details>
<summary>Testkod (AAA)</summary>

```csharp
public class ParseGiftCountTests
{
    [Fact]
    public void Spaces_around_the_number_are_fine()
    {
        // Arrange
        string input = " 12 ";

        // Act
        var count = Workshop.ParseGiftCount(input);

        // Assert
        Assert.Equal(12, count);
    }

    [Theory]
    [InlineData("sju")]
    [InlineData("")]
    [InlineData(null)]
    public void Not_a_number_gives_null(string? input)
    {
        // Act
        var count = Workshop.ParseGiftCount(input);

        // Assert
        Assert.Null(count);
    }

    [Theory]
    [InlineData("-3")]
    [InlineData("1001")]
    public void An_impossible_number_is_refused(string input)
    {
        // Act + Assert
        Assert.Throws<ArgumentOutOfRangeException>(() => Workshop.ParseGiftCount(input));
    }
}
```

</details>

<details>
<summary>Lösningsförslag</summary>

```csharp
public static int? ParseGiftCount(string? input)
{
    if (!int.TryParse(input, out int count))
        return null;

    if (count < 0 || count > 1000)
        throw new ArgumentOutOfRangeException(nameof(input), "Antalet måste vara mellan 0 och 1000.");

    return count;
}
```

</details>

---

## 🤔 Fundera efteråt

🗣️ **Rop-runda på fredag:** vilken gissning var mest fel? Den vinner priset **"Spindeln i bilen"** 🕷️.

- I övning 2 klarade en **fel** metod alla tre exemplen. Hur många tester behöver man egentligen för att vara säker? Finns det ett slut?
- I övning 3: vad blir resultatet för `"0"` och `"1000"`? Rätt eller fel enligt kunden, och vilket test skulle du lägga till för att slippa gissa?
- Du har nu gissat nio metoder. Vilken var **roligast**, och vilken var **svårast**? Ta med svaret till handledningen på fredag. 🎅

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
