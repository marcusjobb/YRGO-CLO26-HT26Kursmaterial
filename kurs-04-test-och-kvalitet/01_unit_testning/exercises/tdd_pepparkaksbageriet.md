# 🍪 Pepparkaksbageriet: TDD på riktigt

Tomten har öppnat ett bageri. Det består av **en ugn, en nisse och en dröm**. 🎅

Du bygger bageriets kod, och du gör det **testet först**. Varje regel du lägger till är en ny dag i bageriets historia: bageriet växer, nissarna blir fler, och till sist kommer en **bossnivå**.

Det här är **torsdagens läxa**. Ingen deadline, ingen lärare, och du behöver inte hinna allt. Varje nivå är en egen seger.

> Du behöver `koppla_in_xunit.md` och `tomtens_verkstad.md` om du fastnar. Där står hur testprojektet kopplas in och hur `Assert.Throws` funkar.

---

## Så jobbar du: 🔴 🟢 🔵

För **varje regel**, i den här ordningen:

1. 🔴 **Röd:** skriv testet. Skriv sedan en metod som ger **fel svar** (`return 0;`), och se testet bli rött.
2. 🟢 **Grön:** skriv så lite kod att testet blir grönt.
3. 🔵 **Blå:** städa koden. Kör testerna igen. Är de fortfarande gröna? Då gick inget sönder.

**Förutsäg innan du kör:** skriv upp på en lapp *"jag tror att det blir rött/grönt för att …"*. Först sedan trycker du på kör. Fick du rätt? Det är poängen. 🎯

---

## Förberedelser

```bash
dotnet new classlib -n Bageriet -f net10.0
dotnet new xunit -n Bageriet.Tests -f net10.0
dotnet add Bageriet.Tests reference Bageriet
```

Ta bort `Class1.cs` och `UnitTest1.cs`. Skapa `Bakery.cs` i `Bageriet`:

```csharp
namespace Bageriet;

public static class Bakery
{
    // Dina metoder hamnar här, en i taget
}
```

Skapa en testfil i `Bageriet.Tests` som börjar med `using Bageriet;`.

---

## 🟢 Dag 1: Ugnen och nissen

*Bageriet har en ugn och en nisse. Nissen vill veta hur många **plåtar** han måste baka.*

**Kunden säger:** *"Det går 12 pepparkakor på en plåt. Hur många plåtar behöver jag?"*

Skriv `public static int TraysNeeded(int cookies)`.

| Pepparkakor | Plåtar | Varför |
|---|---|---|
| 12 | 1 | exakt en full plåt |
| 13 | 2 | en kaka till kräver en ny plåt |
| 0 | 0 | ingen beställning |
| -1 | kastar `ArgumentOutOfRangeException` | det går inte att baka minus en kaka |

### 🔴 Röd

Skriv testerna. Skapa sedan metoden så här:

```csharp
public static int TraysNeeded(int cookies)
{
    return 0;
}
```

**Förutsäg:** hur många av de fyra testerna blir rött? (Tips: ett test är **redan** grönt, fast metoden är fel. Vilket? Och vad säger det om det testet?)

### 🟢 Grön

Skriv koden. Tänk på **13 kakor**: vad blir `13 / 12` med heltal? Du måste runda **uppåt**.

### 🔵 Blå

Läs din metod. Är namnen tydliga? Kör testerna. Gröna? Bra.

<details>
<summary>Tips</summary>

Heltalsdivision kastar decimalerna: `13 / 12` blir `1`. Lägg till `11` före divisionen, så blir `(13 + 11) / 12` lika med `2`. Eller använd `Math.Ceiling` med ett decimaltal.

</details>

<details>
<summary>Lösningsförslag</summary>

Testerna:

```csharp
public class TraysNeededTests
{
    [Fact]
    public void Twelve_cookies_fit_on_one_tray()
    {
        // Arrange
        int cookies = 12;

        // Act
        var trays = Bakery.TraysNeeded(cookies);

        // Assert
        Assert.Equal(1, trays);
    }

    [Fact]
    public void Thirteen_cookies_need_two_trays()
    {
        var trays = Bakery.TraysNeeded(13);

        Assert.Equal(2, trays);
    }

    [Fact]
    public void No_cookies_need_no_trays()
    {
        var trays = Bakery.TraysNeeded(0);

        Assert.Equal(0, trays);
    }

    [Fact]
    public void Negative_cookies_is_refused()
    {
        Assert.Throws<ArgumentOutOfRangeException>(() => Bakery.TraysNeeded(-1));
    }
}
```

Metoden:

```csharp
public static int TraysNeeded(int cookies)
{
    if (cookies < 0)
        throw new ArgumentOutOfRangeException(nameof(cookies), "Antalet pepparkakor kan inte vara negativt.");

    return (cookies + 11) / 12;
}
```

</details>

---

## 🟡 Dag 5: Ryktet sprider sig

*Hela byn har luktat på bageriet. Nissarna blir fler. Och nu kommer **kunderna**: de vill veta vad det kostar.*

**Kunden säger:** *"En pepparkaka kostar 5 kronor. Köper jag 10 eller fler får jag 10 procent rabatt."*

Skriv `public static int Price(int cookies)`.

| Pepparkakor | Pris | Varför |
|---|---|---|
| 9 | 45 kr | 9 × 5, ingen rabatt |
| 10 | 45 kr | 10 × 5 = 50, med 10 % rabatt blir det 45 |
| 20 | 90 kr | 100 med 10 % rabatt |
| -1 | kastar `ArgumentOutOfRangeException` | |

Titta på raderna för **9 och 10**. Tio kakor kostar *lika mycket* som nio. Nissarna kallar det "Tomtens extrakaka". 🍪

### 🔴 Röd

Skriv testerna, och sedan `return 0;`.

**Förutsäg:** blir de fyra testerna röda av **rätt skäl**? Vad står det i felmeddelandet? Är det *"Expected: 45, Actual: 0"*? Det är rött av rätt skäl.

### 🟢 Grön

Börja **utan** rabatt, så att 9 blir grönt. Lägg sedan till rabatten och se 10 och 20 bli gröna.

**Förutsäg:** vad händer med 9-testet när du lägger till rabatten? Ska det fortsätta vara grönt?

### 🔵 Blå

Finns det ett **magiskt tal** (5, 10, 90) som borde ha ett namn? Du kan göra konstanter:

```csharp
private const int PricePerCookie = 5;
private const int DiscountLimit = 10;
```

Kör testerna. Fortfarande 🟢?

<details>
<summary>Tips</summary>

Rabatten på 10 % kan du räkna med heltal: `total * 90 / 100`. Du slipper decimaltal. Det är `>=` 10 som gäller, inte `> 10`. Testet för **10** är det som skiljer dem åt.

</details>

<details>
<summary>Lösningsförslag</summary>

Testerna:

```csharp
public class PriceTests
{
    [Fact]
    public void Nine_cookies_cost_45_kr()
    {
        var price = Bakery.Price(9);

        Assert.Equal(45, price);
    }

    [Fact]
    public void Ten_cookies_get_ten_percent_off_and_cost_45_kr()
    {
        var price = Bakery.Price(10);

        Assert.Equal(45, price);
    }

    [Fact]
    public void Twenty_cookies_cost_90_kr()
    {
        var price = Bakery.Price(20);

        Assert.Equal(90, price);
    }

    [Fact]
    public void Negative_cookies_is_refused()
    {
        Assert.Throws<ArgumentOutOfRangeException>(() => Bakery.Price(-1));
    }
}
```

Metoden:

```csharp
public static int Price(int cookies)
{
    if (cookies < 0)
        throw new ArgumentOutOfRangeException(nameof(cookies), "Antalet pepparkakor kan inte vara negativt.");

    var total = cookies * 5;

    if (cookies >= 10)
        total = total * 90 / 100;

    return total;
}
```

</details>

---

## 🔴 Dag 12: Tomten själv beställer

*Nu är bageriet en **fabrik**. Femtio nissar, tre ugnar, och en kö ut på gatan. Tomten ringer och vill beställa 500 pepparkakor. Han vill också veta om det är en **liten, medel eller stor** beställning.*

**Kunden säger:**

- 1–9 pepparkakor: **Liten**
- 10–49 pepparkakor: **Medel**
- 50 eller fler: **Stor**
- 0 (eller färre): **ingen beställning**, kasta `ArgumentOutOfRangeException`

Skriv `public static string Category(int cookies)`.

Gränserna är **9 och 10**, och **49 och 50**. Det är där buggar bor. 🕷️

### Nytt verktyg: `[Theory]`

Du behöver testa många värden på samma regel. Då skulle du skriva sex nästan likadana `[Fact]`. Det finns ett kortare sätt: `[Theory]` med `[InlineData]`.

```csharp
[Theory]
[InlineData(9, "Liten")]
[InlineData(10, "Medel")]
public void Category_follows_the_limits(int cookies, string expected)
{
    var category = Bakery.Category(cookies);

    Assert.Equal(expected, category);
}
```

- `[Theory]` ersätter `[Fact]`. Det betyder: *samma test, flera omgångar.*
- Varje `[InlineData(...)]` är **en omgång**. Värdena går in i metodens parametrar, i samma ordning.
- I testfönstret ser du varje omgång för sig, så du ser **vilket** värde som blev rött.

### 🔴 Röd

Skriv ett `[Theory]` med de sex värdena `1, 9, 10, 49, 50, 500` och ett `[Fact]` för `0`. Skapa metoden med `return "";`.

**Förutsäg:** hur många av de sju testerna blir röda? (Svar: alla sex i Theory, och Fact-testet för 0 också, eftersom ingenting kastas.)

### 🟢 Grön

Skriv en **if-kedja**: en `if` per gräns.

### 🔵 Blå: nu händer det

If-kedjan funkar, men den är lång. C# har ett kortare sätt: ett **`switch`-uttryck** med jämförelser.

```csharp
return cookies switch
{
    <= 0 => throw new ArgumentOutOfRangeException(nameof(cookies), "En beställning måste ha minst en pepparkaka."),
    < 10 => "Liten",
    < 50 => "Medel",
    _ => "Stor"
};
```

Byt ut din if-kedja mot det här och kör testerna. 🔵

**Förutsäg:** blir de fortfarande gröna? **Det är precis därför du har testerna**: du kan städa utan att vara rädd. Skulle du råka skriva `< 11` i stället för `< 10`, blir *10-omgången* röd direkt. Prova! Ändra till `< 11`, se rött, ändra tillbaka, se grönt.

<details>
<summary>Tips</summary>

1. Kontrollera först om antalet är 0 eller mindre. Annars hamnar 0 i "Liten".
2. Gör if-kedjan i ordningen: ogiltigt, litet, medel, stort.
3. I `switch`-uttrycket körs raderna uppifrån och ned, så ordningen spelar roll.
4. `_` betyder "allt annat".

</details>

<details>
<summary>Lösningsförslag</summary>

Testerna:

```csharp
public class CategoryTests
{
    [Theory]
    [InlineData(1, "Liten")]
    [InlineData(9, "Liten")]
    [InlineData(10, "Medel")]
    [InlineData(49, "Medel")]
    [InlineData(50, "Stor")]
    [InlineData(500, "Stor")]
    public void Category_follows_the_limits(int cookies, string expected)
    {
        // Act
        var category = Bakery.Category(cookies);

        // Assert
        Assert.Equal(expected, category);
    }

    [Fact]
    public void Zero_cookies_is_not_an_order()
    {
        Assert.Throws<ArgumentOutOfRangeException>(() => Bakery.Category(0));
    }
}
```

🟢 Grön, med if-kedja:

```csharp
public static string Category(int cookies)
{
    if (cookies <= 0)
        throw new ArgumentOutOfRangeException(nameof(cookies), "En beställning måste ha minst en pepparkaka.");

    if (cookies < 10)
        return "Liten";

    if (cookies < 50)
        return "Medel";

    return "Stor";
}
```

🔵 Blå, med `switch`-uttryck:

```csharp
public static string Category(int cookies)
{
    return cookies switch
    {
        <= 0 => throw new ArgumentOutOfRangeException(nameof(cookies), "En beställning måste ha minst en pepparkaka."),
        < 10 => "Liten",
        < 50 => "Medel",
        _ => "Stor"
    };
}
```

Samma beteende, färre rader, och testerna bevisar att inget gick sönder.

</details>

---

## 👹 Bossnivå: Julaftonskvittot

*Det är julafton. Tomten ringer en sista gång: "Jag vill ha ett **kvitto** på allt, i en enda rad."*

Nu ska du **använda alla dina tre metoder** i en fjärde.

**Kunden säger:** *"Skriv ut kategori, antal, plåtar och pris. Ett kvitto för 20 pepparkakor ska se ut så här:"*

```
Medel: 20 st, 2 plåtar, 90 kr
```

Och en liten finess: **1 plåt** heter *plåt*, inte *plåtar*.

Skriv `public static string OrderSummary(int cookies)`.

| Pepparkakor | Kvitto |
|---|---|
| 20 | `Medel: 20 st, 2 plåtar, 90 kr` |
| 12 | `Medel: 12 st, 1 plåt, 54 kr` |
| 0 | kastar `ArgumentOutOfRangeException` |

Fundera innan du skriver något: **måste du kasta felet själv?** Eller kommer det av sig självt från en av de tre metoderna du redan har?

### 🔴🟢🔵 Samma sak som förut

1. Skriv de tre testerna. Skapa metoden med `return "";`. Se rött.
2. Skriv koden. Se grönt.
3. Städa. Se fortfarande grönt.

<details>
<summary>Tips</summary>

1. Kalla på `Category`, `TraysNeeded` och `Price` och spara svaren i variabler.
2. `Category(0)` kastar redan. Då kastar kvittot också, utan att du skriver något extra.
3. Singular eller plural: `var trayWord = trays == 1 ? "plåt" : "plåtar";`
4. Använd stränginterpolation: `$"{category}: {cookies} st"`.

</details>

<details>
<summary>Lösningsförslag</summary>

Testerna:

```csharp
public class OrderSummaryTests
{
    [Fact]
    public void Twenty_cookies_give_a_full_receipt()
    {
        // Arrange
        int cookies = 20;

        // Act
        var summary = Bakery.OrderSummary(cookies);

        // Assert
        Assert.Equal("Medel: 20 st, 2 plåtar, 90 kr", summary);
    }

    [Fact]
    public void One_tray_is_written_in_singular()
    {
        var summary = Bakery.OrderSummary(12);

        Assert.Equal("Medel: 12 st, 1 plåt, 54 kr", summary);
    }

    [Fact]
    public void Zero_cookies_is_not_an_order()
    {
        Assert.Throws<ArgumentOutOfRangeException>(() => Bakery.OrderSummary(0));
    }
}
```

Metoden:

```csharp
public static string OrderSummary(int cookies)
{
    var category = Category(cookies);
    var trays = TraysNeeded(cookies);
    var price = Price(cookies);
    var trayWord = trays == 1 ? "plåt" : "plåtar";

    return $"{category}: {cookies} st, {trays} {trayWord}, {price} kr";
}
```

Du skrev ingen egen `throw` här: `Category(0)` kastar, och felet följer med uppåt. Och eftersom du redan har testat de tre små metoderna kan du lita på dem här.

</details>

---

## 🛡️ Bonus: sabotera med flit

När allt är grönt: förstör bageriet med flit, ett ändringsförsök i taget. **Se om testerna märker det.**

| Ändring | Vilket test blir rött? |
|---|---|
| I `Price`, byt `>= 10` mot `> 10` | ? |
| I `TraysNeeded`, byt `+ 11` mot `+ 10` | ? |
| I `Category`, byt `< 50` mot `<= 50` | ? |

Blir **inget** test rött? Då har du hittat ett hål: skriv testet som saknas. Ångra sedan sabotaget.

---

## 🤔 Fundera efteråt

- Vilken regel var svårast att skriva **testet** för, och vilken var svårast att skriva **koden** för?
- Vad hände i den blå fasen i dag 12? Hade du vågat byta if-kedjan **utan** testerna?
- Hur många gånger gissade du rätt på "rött eller grönt"? Det blir fler med övning. 🎯
- Skriv en **dag 20** åt bageriet: vilken ny regel kommer härnäst? (Frakt? Glutenfria kakor? Rabattkod?) Skriv kundens mening och ett första rött test.

På fredag har vi handledning online. Ta med frågorna dit.


---

## 🎁 Extra bonus: Tomtens önskelista (en lista med `List<string>`)

Hann du hela bageriet? Då väntar en sista utmaning, och den handlar om en **lista**. Samma röd, grön, blå, men nu testar du en klass som har en `List<string>` inuti.

**Kunden säger:**

1. *"Om vi antar att jag lägger till `"Cykel"`, så vill jag att listan har **exakt ett** element, och att det är `"Cykel"`."*
2. *"Om vi antar att jag lägger till `null`, en tom text eller bara mellanslag, så vill jag att det **inte sparas**."*
3. *"Om vi antar att jag lägger till `"Cykel"` och sedan `"  cykel "`, så vill jag att listan fortfarande har **ett** element."*
4. *"Om vi antar att jag lägger till `"Cykel"` och sedan `"Docka"`, så vill jag att de ligger kvar i **den ordningen**."*

Skapa klassen `WishList` med metoden `bool Add(string? wish)` (den ger `true` om önskningen sparades) och en egenskap `IReadOnlyList<string> Wishes`. Börja med en tom klass som ger **fel svar** (`return false;`), skriv ett test i taget, och se det rött innan du lagar.

Hjälp dig av de här kontrollerna:

| Assert | Kollar |
|---|---|
| `Assert.Empty(list.Wishes)` | att listan är tom |
| `Assert.Single(list.Wishes)` | att den har exakt ett element |
| `Assert.Contains("Cykel", list.Wishes)` | att elementet finns någonstans |
| `Assert.Equal(new[] { "Cykel", "Docka" }, list.Wishes)` | att elementen och ordningen stämmer |

Tips: punkt 2 passar perfekt för en `[Theory]` med tre `[InlineData]`.

<details>
<summary>Lösningsförslag</summary>

```csharp
public class WishList
{
    private readonly List<string> _wishes = [];

    public IReadOnlyList<string> Wishes => _wishes;

    public bool Add(string? wish)
    {
        if (string.IsNullOrWhiteSpace(wish))
            return false;

        var clean = wish.Trim();

        if (_wishes.Contains(clean, StringComparer.OrdinalIgnoreCase))
            return false;

        _wishes.Add(clean);
        return true;
    }
}
```

```csharp
public class WishListTests
{
    [Fact]
    public void Added_wish_ends_up_in_the_list()
    {
        var list = new WishList();

        var added = list.Add("Cykel");

        Assert.True(added);
        Assert.Single(list.Wishes);
        Assert.Contains("Cykel", list.Wishes);
    }

    [Theory]
    [InlineData(null)]
    [InlineData("")]
    [InlineData("   ")]
    public void Empty_wishes_are_refused(string? wish)
    {
        var list = new WishList();

        var added = list.Add(wish);

        Assert.False(added);
        Assert.Empty(list.Wishes);
    }

    [Fact]
    public void Same_wish_twice_counts_once()
    {
        var list = new WishList();
        list.Add("Cykel");

        var added = list.Add("  cykel ");

        Assert.False(added);
        Assert.Single(list.Wishes);
    }

    [Fact]
    public void Wishes_keep_their_order()
    {
        var list = new WishList();
        list.Add("Cykel");
        list.Add("Docka");

        Assert.Equal(new[] { "Cykel", "Docka" }, list.Wishes);
    }
}
```

Har du löst det annorlunda ska du absolut inte tänka att du gjort fel. Huvudsaken är att testerna var röda först och blev gröna. 🎅

</details>

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
