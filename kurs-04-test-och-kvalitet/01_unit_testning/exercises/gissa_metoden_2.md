# 🕵️ Gissa metoden, sida 2

Nu gör vi det lite knepigare. Samma lek som på sida 1: jag säger **inte** vad metoden ska göra, bara **hur den beter sig**. Du gissar och skriver koden.

Den här gången hänger det på **gränserna**: den sista platsen, noll, och exakt på strecket. Tomtens verkstad är full av sånt som går fel precis där. 🎅

Kunden pratar fortfarande så här:

> Om vi antar att jag **X**, så vill jag att **Y** ska hända när jag **Z**.

**Så här gör du:**

1. Läs meningarna. Vad är det för metod? Var går gränsen?
2. Skriv koden. Klicka upp tipsen om du fastnar, ett i taget.
3. Öppna *Testkod* och kör testerna. Gröna? Då gissade du rätt. 🟢
4. Spara *Lösningsförslag* till sist. Har du löst det annorlunda är det inte fel: huvudsaken är att testerna blir gröna!

Lägg alla metoder i klassen `Workshop` (samma som på sida 1).

## 🏆 Tomtenivå

Klara en övning = alla dess tester gröna. Räkna dina klara övningar:

| Klara | Din nivå |
|---|---|
| 0–1 | 🧝 Nisse |
| 2 | 🎒 Tomtens hjälpreda |
| 3 | 🎅 Tomten själv |

**Bonus:** gissa **fel med flit** först och **ropa ut** din gissning i rummet innan du kör. Ropa "Det är bara `/ 2`!" och se vad som händer. Fel gissning som ropas ut ger +1 ⭐ per övning. Det är så man lär sig.

---

## 🟡 Övning 1: Första och sista presenten

> **Scen.** Natten innan julafton. Nissen Pelle sträcker in huvudet i säcken: *"Tomten! Vad ligger överst, och vad ligger underst?"* Tomten svarar: *"Hur ska jag veta? Jag har inte tittat på tre år!"* 😅

> 🎭 **Twist:** med *en* enda present är första och sista samma present. Vad ska stå då?

> **Scen.** Natten innan julafton. Nissen Pelle sträcker in huvudet i säcken och ropar: *"Tomten! Vad ligger överst, och vad ligger underst?"* Tomten svarar: *"Hur ska jag veta? Jag har inte tittat på tre år!"* 😅

Skriv en metod `FirstAndLastGift` som tar en lista med presenter, `string[] gifts`.

1. Om vi antar att jag ger **`["Docka", "Bil", "Pussel"]`**, så vill jag att jag får **`"Docka och Pussel"`** när jag anropar `FirstAndLastGift`.
2. Om vi antar att jag ger **`["Docka"]`** (bara en present), så vill jag att jag får **`"Docka"`** när jag anropar `FirstAndLastGift`.
3. Om vi antar att jag ger **en tom lista**, så vill jag att jag får ett **`ArgumentException`** när jag anropar `FirstAndLastGift`.

<details>
<summary>Tips</summary>

1. Vilken plats är den första? Vilken är den sista? Tänk på att listor börjar på plats 0.
2. Den sista platsen är `gifts.Length - 1`. Eller `gifts[^1]`, "ett från slutet".
3. Med bara en present är första och sista **samma**. Då ska den inte stå två gånger.

</details>

<details>
<summary>Testkod (AAA)</summary>

```csharp
public class FirstAndLastGiftTests
{
    [Fact]
    public void Three_gifts_gives_first_and_last()
    {
        // Arrange
        string[] gifts = ["Docka", "Bil", "Pussel"];

        // Act
        var result = Workshop.FirstAndLastGift(gifts);

        // Assert
        Assert.Equal("Docka och Pussel", result);
    }

    [Fact]
    public void One_gift_is_named_once()
    {
        // Arrange
        string[] gifts = ["Docka"];

        // Act
        var result = Workshop.FirstAndLastGift(gifts);

        // Assert
        Assert.Equal("Docka", result);
    }

    [Fact]
    public void An_empty_bag_is_refused()
    {
        // Arrange
        string[] gifts = [];

        // Act + Assert
        Assert.Throws<ArgumentException>(() => Workshop.FirstAndLastGift(gifts));
    }
}
```

</details>

<details>
<summary>Lösningsförslag</summary>

```csharp
public static string FirstAndLastGift(string[] gifts)
{
    if (gifts.Length == 0)
        throw new ArgumentException("Säcken är tom.", nameof(gifts));

    if (gifts.Length == 1)
        return gifts[0];

    return $"{gifts[0]} och {gifts[^1]}";
}
```

</details>

---

## 🟡 Övning 2: Renarna i par

> **Scen.** Renarna står uppställda vid släden. Rudolf räknar: *"Ett, två … jag är ensam!"* Dasher suckar: *"Du är alltid ensam, Rudolf."* 🔴

Renarna drar släden två och två. Skriv en metod `ReindeerPairs` som tar antalet renar, `int reindeer`, och ger tillbaka hur många **hela par** det blir.

1. Om vi antar att jag ger **8**, så vill jag att jag får **`4`** när jag anropar `ReindeerPairs`.
2. Om vi antar att jag ger **9**, så vill jag att jag får **`4`** när jag anropar `ReindeerPairs`. (Den nionde står ensam och sur.)
3. Om vi antar att jag ger **ett negativt tal**, så vill jag att jag får ett **`ArgumentOutOfRangeException`** när jag anropar `ReindeerPairs`.

<details>
<summary>Tips</summary>

1. Heltalsdivision i C# kastar bort resten: `9 / 2` blir `4`.
2. Noll renar är ett riktigt svar: noll par. Det är bara *negativa* tal som är konstiga.
3. Kontrollera indata först: `ArgumentOutOfRangeException.ThrowIfNegative(reindeer);`

</details>

<details>
<summary>Testkod (AAA)</summary>

```csharp
public class ReindeerPairsTests
{
    [Fact]
    public void Eight_reindeer_make_four_pairs()
    {
        // Arrange
        int reindeer = 8;

        // Act
        var pairs = Workshop.ReindeerPairs(reindeer);

        // Assert
        Assert.Equal(4, pairs);
    }

    [Fact]
    public void Nine_reindeer_still_make_four_pairs()
    {
        // Arrange
        int reindeer = 9;

        // Act
        var pairs = Workshop.ReindeerPairs(reindeer);

        // Assert
        Assert.Equal(4, pairs);
    }

    [Fact]
    public void Negative_reindeer_is_refused()
    {
        // Arrange
        int reindeer = -1;

        // Act + Assert
        Assert.Throws<ArgumentOutOfRangeException>(() => Workshop.ReindeerPairs(reindeer));
    }
}
```

</details>

<details>
<summary>Lösningsförslag</summary>

```csharp
public static int ReindeerPairs(int reindeer)
{
    ArgumentOutOfRangeException.ThrowIfNegative(reindeer);

    return reindeer / 2;
}
```

</details>

---

## 🟡 Övning 3: Vilken sorts paket?

> **Scen.** Vid postbordet vägs paket. Nissen Lisa lägger upp ett på exakt 5.0 kilo. *"Tungt!"* säger Pelle. *"Mellan!"* säger Lisa. De bråkar till kl 03. Metoden ska avgöra. ⚖️

Posten sorterar paketen efter vikt. Skriv en metod `PackageClass` som tar vikten i kilo, `double kg`, och ger tillbaka en text.

1. Om vi antar att jag ger **1.0**, så vill jag att jag får **`"Lätt"`** när jag anropar `PackageClass`.
2. Om vi antar att jag ger **5.0**, så vill jag att jag får **`"Mellan"`** när jag anropar `PackageClass`.
3. Om vi antar att jag ger **5.1**, så vill jag att jag får **`"Tung"`** när jag anropar `PackageClass`.
4. Om vi antar att jag ger **0 eller mindre**, så vill jag att jag får ett **`ArgumentOutOfRangeException`** när jag anropar `PackageClass`.

<details>
<summary>Tips</summary>

1. Rita en tallinje. Var går strecken? Vilken sida hör **exakt 1.0** och **exakt 5.0** till?
2. Exakt på strecket hör till den **lägre** gruppen: 1.0 är fortfarande lätt, 5.0 är fortfarande mellan.
3. Ordningen spelar roll: kontrollera `kg <= 1.0` före `kg <= 5.0`. Och ogiltig vikt först av allt.

</details>

<details>
<summary>Testkod (AAA)</summary>

```csharp
public class PackageClassTests
{
    [Fact]
    public void Exactly_one_kilo_is_light()
    {
        // Arrange
        double kg = 1.0;

        // Act
        var result = Workshop.PackageClass(kg);

        // Assert
        Assert.Equal("Lätt", result);
    }

    [Fact]
    public void Exactly_five_kilos_is_medium()
    {
        // Arrange
        double kg = 5.0;

        // Act
        var result = Workshop.PackageClass(kg);

        // Assert
        Assert.Equal("Mellan", result);
    }

    [Fact]
    public void Just_above_five_kilos_is_heavy()
    {
        // Arrange
        double kg = 5.1;

        // Act
        var result = Workshop.PackageClass(kg);

        // Assert
        Assert.Equal("Tung", result);
    }

    [Fact]
    public void Zero_kilos_is_refused()
    {
        // Arrange
        double kg = 0;

        // Act + Assert
        Assert.Throws<ArgumentOutOfRangeException>(() => Workshop.PackageClass(kg));
    }
}
```

</details>

<details>
<summary>Lösningsförslag</summary>

```csharp
public static string PackageClass(double kg)
{
    ArgumentOutOfRangeException.ThrowIfNegativeOrZero(kg);

    if (kg <= 1.0)
        return "Lätt";

    if (kg <= 5.0)
        return "Mellan";

    return "Tung";
}
```

</details>

---

## 🤔 Fundera efteråt

🗣️ **Rop-runda:** vilken gissning ropade du ut som blev fel? Berätta! Alla fel gissningar är värda att dela.

I övning 3 skrev vi `<=`. Byt ett av dem till `<` och kör testerna. **Vilket test blir rött?** Så fångar ett gränsvärdestest en liten, liten miss. 🕷️

Och en till: vad ska `PackageClass(1.0000001)` ge? Är det ett test du vill ha?

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
