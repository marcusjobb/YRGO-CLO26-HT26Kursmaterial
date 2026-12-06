# Tomtens verkstad: skriv egna tester och metoder

Tomtens verkstad är full av små uträkningar, och tomtenissarna räknar fel hela tiden. Paketen blir för få, papperet tar slut och ingen vet om släden orkar lyfta. Tomten har tröttnat och säger: *"Skriv testerna först, så vet vi att det blir rätt."*

Det här är **tisdagens huvudpass**, ett eget arbete med sex små metoder. Du skriver både testerna och koden. Det gör inget om du inte hinner allt: varje metod är en egen liten seger. 🎅

> Du behöver ingen lärare. Allt du behöver står här, och i `koppla_in_xunit.md` och `tomtens_kalender_startkod.md` från måndagen.

---

## Så jobbar du med varje metod

Det är **röd, grön, blå** i liten skala:

1. **Läs kundens mening.** Vad ska metoden kunna?
2. **Skriv testerna först**, ett per exempel i tabellen (och gärna egna).
3. **Skriv en tom metod som ger fel svar**, till exempel `return 0;`. Använd inte `throw new NotImplementedException();`: då kraschar testet i stället för att säga *"förväntade 6, fick 0"*. Det är **rött av rätt skäl**. 🔴
4. **Kör testerna.** Se dem bli röda. Ett test du aldrig sett rött har du aldrig sett fungera.
5. **Skriv koden** så att alla testerna blir gröna. 🟢
6. **Städa** (blå): är namnen tydliga? Går något att göra enklare? Kör testerna igen.

Ta en metod i taget. Gå inte vidare förrän alla testerna är gröna.

---

## Förberedelser

Skapa ett nytt projekt, på samma sätt som i `koppla_in_xunit.md` (du kan göra samma sak i din IDE):

```bash
dotnet new classlib -n TomtensVerkstad -f net10.0
dotnet new xunit -n TomtensVerkstad.Tests -f net10.0
dotnet add TomtensVerkstad.Tests reference TomtensVerkstad
```

Ta bort de tomma filerna `Class1.cs` och `UnitTest1.cs`. Skapa filen `Workshop.cs` i `TomtensVerkstad`:

```csharp
namespace TomtensVerkstad;

public static class Workshop
{
    // Dina metoder hamnar här, en i taget
}
```

Tips: skapa **en testklass per metod** (till exempel `CountGiftsTests`) och döp testerna som påståenden, till exempel `Three_children_with_two_gifts_each_is_six`.

---

## 🟢 Metod 1: Hur många paket?

**Kunden säger:** *"Om 3 barn får 2 paket var, behöver jag 6 paket."*

Skriv `public static int CountGifts(int children, int giftsPerChild)`.

| Barn | Paket per barn | Förväntat |
|---|---|---|
| 3 | 2 | 6 |
| 0 | 5 | 0 |
| -1 | 2 | kastar `ArgumentOutOfRangeException` |

Hur testar man att något **kastar** ett fel? Så här:

```csharp
Assert.Throws<ArgumentOutOfRangeException>(() => Workshop.CountGifts(-1, 2));
```

Pilen `() =>` betyder *"gör det här"*. `Assert.Throws` kör det, och testet är grönt om felet kommer.

<details>
<summary>Lösningsförslag</summary>

Testerna:

```csharp
public class CountGiftsTests
{
    [Fact]
    public void Three_children_with_two_gifts_each_is_six()
    {
        var gifts = Workshop.CountGifts(3, 2);

        Assert.Equal(6, gifts);
    }

    [Fact]
    public void No_children_means_no_gifts()
    {
        var gifts = Workshop.CountGifts(0, 5);

        Assert.Equal(0, gifts);
    }

    [Fact]
    public void Negative_number_of_children_throws()
    {
        Assert.Throws<ArgumentOutOfRangeException>(() => Workshop.CountGifts(-1, 2));
    }
}
```

Metoden:

```csharp
public static int CountGifts(int children, int giftsPerChild)
{
    if (children < 0)
        throw new ArgumentOutOfRangeException(nameof(children));
    if (giftsPerChild < 0)
        throw new ArgumentOutOfRangeException(nameof(giftsPerChild));

    return children * giftsPerChild;
}
```

</details>

---

## 🟢 Metod 2: Hur många rullar papper?

**Kunden säger:** *"Varje paket behöver 2 meter papper. En rulle är 10 meter. Hur många hela rullar måste jag köpa?"*

Skriv `public static int WrapPaperRolls(int gifts)`.

| Paket | Förväntat | Varför |
|---|---|---|
| 0 | 0 | inget att slå in |
| 1 | 1 | 2 meter, men man köper en hel rulle |
| 5 | 1 | exakt 10 meter |
| 6 | 2 | 12 meter räcker inte med en rulle |

Titta på **5 och 6**. Det är där gränsen går. Vad händer om du glömmer att avrunda **uppåt**? Vilket test blir rött?

<details>
<summary>Tips</summary>

`10 / 10` är 1, men `12 / 10` är också 1 i heltalsdivision (decimalerna kastas). Du behöver runda uppåt. Ett knep med heltal är att lägga till 9 före divisionen. Eller använd `Math.Ceiling`, men då måste du dela med ett decimaltal.

</details>

<details>
<summary>Lösningsförslag</summary>

Testerna:

```csharp
public class WrapPaperRollsTests
{
    [Fact]
    public void No_gifts_needs_no_rolls()
    {
        Assert.Equal(0, Workshop.WrapPaperRolls(0));
    }

    [Fact]
    public void Five_gifts_fill_exactly_one_roll()
    {
        Assert.Equal(1, Workshop.WrapPaperRolls(5));
    }

    [Fact]
    public void Six_gifts_need_a_second_roll()
    {
        Assert.Equal(2, Workshop.WrapPaperRolls(6));
    }

    [Fact]
    public void One_gift_still_needs_a_whole_roll()
    {
        Assert.Equal(1, Workshop.WrapPaperRolls(1));
    }
}
```

Metoden:

```csharp
public static int WrapPaperRolls(int gifts)
{
    if (gifts < 0)
        throw new ArgumentOutOfRangeException(nameof(gifts));

    var meters = gifts * 2;
    return (meters + 9) / 10;
}
```

</details>

---

## 🟡 Metod 3: Snälla listan

**Kunden säger:** *"Ett barn kommer på snälla listan om hen har gjort fler snälla än stygga saker."*

Skriv `public static bool IsOnNiceList(int niceDeeds, int naughtyDeeds)`.

| Snälla | Stygga | Förväntat |
|---|---|---|
| 5 | 2 | `true` |
| 1 | 4 | `false` |
| 3 | 3 | ? |

Den sista raden har **inget givet svar**. Läs kundens mening noga: står det *fler* eller *minst lika många*? Skriv testet efter vad kunden **faktiskt sa**.

<details>
<summary>Lösningsförslag</summary>

Kunden sa *fler*, så lika många räcker inte. Testerna:

```csharp
public class IsOnNiceListTests
{
    [Fact]
    public void More_nice_than_naughty_is_on_the_list()
    {
        Assert.True(Workshop.IsOnNiceList(5, 2));
    }

    [Fact]
    public void More_naughty_than_nice_is_not_on_the_list()
    {
        Assert.False(Workshop.IsOnNiceList(1, 4));
    }

    [Fact]
    public void A_tie_is_not_enough()
    {
        Assert.False(Workshop.IsOnNiceList(3, 3));
    }
}
```

Metoden:

```csharp
public static bool IsOnNiceList(int niceDeeds, int naughtyDeeds)
{
    return niceDeeds > naughtyDeeds;
}
```

</details>

---

## 🟡 Metod 4: Orkar släden?

**Kunden säger:** *"Släden klarar högst 500 kilo."*

Skriv `public static bool CanSleighLift(double totalKg)`.

Det här är en klassisk gränsfallsmetod. Testa **tre sorters värden** runt gränsen: strax under, exakt på gränsen och strax över. Det är där fel gömmer sig.

| Kilo | Förväntat |
|---|---|
| 499 | `true` |
| 500 | `true` |
| 501 | `false` |
| -1 | kastar `ArgumentOutOfRangeException` |

Vilket test fångar att någon skriver `<` i stället för `<=`?

<details>
<summary>Lösningsförslag</summary>

Testerna:

```csharp
public class CanSleighLiftTests
{
    [Fact]
    public void Just_below_the_limit_is_fine()
    {
        Assert.True(Workshop.CanSleighLift(499));
    }

    [Fact]
    public void Exactly_at_the_limit_is_fine()
    {
        Assert.True(Workshop.CanSleighLift(500));
    }

    [Fact]
    public void Just_above_the_limit_is_too_heavy()
    {
        Assert.False(Workshop.CanSleighLift(501));
    }

    [Fact]
    public void Negative_weight_throws()
    {
        Assert.Throws<ArgumentOutOfRangeException>(() => Workshop.CanSleighLift(-1));
    }
}
```

Metoden:

```csharp
public static bool CanSleighLift(double totalKg)
{
    if (totalKg < 0)
        throw new ArgumentOutOfRangeException(nameof(totalKg));

    return totalKg <= 500;
}
```

</details>

---

## 🟡 Metod 5: Önskelappen

**Kunden säger:** *"På lappen ska det stå 'Pippi önskar sig en häst'."*

Skriv `public static string WishLabel(string childName, string gift)`.

| Namn | Önskning | Förväntat |
|---|---|---|
| `"Pippi"` | `"en häst"` | `"Pippi önskar sig en häst"` |
| `"  Pippi "` | `" en häst  "` | `"Pippi önskar sig en häst"` (mellanslagen bort) |
| `""` | `"en häst"` | kastar `ArgumentException` |
| `"Pippi"` | `"   "` | kastar `ArgumentException` |

Tips: `string.IsNullOrWhiteSpace(text)` kollar om en text är tom eller bara mellanslag, och `text.Trim()` tar bort mellanslag i början och slutet.

<details>
<summary>Lösningsförslag</summary>

Testerna:

```csharp
public class WishLabelTests
{
    [Fact]
    public void Combines_name_and_gift()
    {
        var label = Workshop.WishLabel("Pippi", "en häst");

        Assert.Equal("Pippi önskar sig en häst", label);
    }

    [Fact]
    public void Extra_spaces_are_trimmed()
    {
        var label = Workshop.WishLabel("  Pippi ", " en häst  ");

        Assert.Equal("Pippi önskar sig en häst", label);
    }

    [Fact]
    public void Empty_name_throws()
    {
        Assert.Throws<ArgumentException>(() => Workshop.WishLabel("", "en häst"));
    }

    [Fact]
    public void Empty_gift_throws()
    {
        Assert.Throws<ArgumentException>(() => Workshop.WishLabel("Pippi", "   "));
    }
}
```

Metoden:

```csharp
public static string WishLabel(string childName, string gift)
{
    if (string.IsNullOrWhiteSpace(childName))
        throw new ArgumentException("Barnet måste ha ett namn.", nameof(childName));
    if (string.IsNullOrWhiteSpace(gift))
        throw new ArgumentException("Önskningen får inte vara tom.", nameof(gift));

    return $"{childName.Trim()} önskar sig {gift.Trim()}";
}
```

</details>

---

## 🔴 Metod 6: Nedräkningstexten

**Kunden säger:** *"Skärmen i verkstaden ska säga 'Idag är det julafton!' på julafton, 'Imorgon är det julafton!' dagen före, och annars hur många dagar det är kvar."*

Skriv `public static string CountdownText(int days)`.

| Dagar kvar | Förväntad text |
|---|---|
| 0 | `Idag är det julafton!` |
| 1 | `Imorgon är det julafton!` |
| 17 | `Det är 17 dagar kvar till julafton.` |
| -1 | kastar `ArgumentOutOfRangeException` |

Texten måste vara **exakt** lika, med tecken och punkt. Ett test som kollar en text kollar *alla* tecken. 🔍

<details>
<summary>Lösningsförslag</summary>

Testerna:

```csharp
public class CountdownTextTests
{
    [Fact]
    public void Zero_days_is_Christmas_Eve()
    {
        Assert.Equal("Idag är det julafton!", Workshop.CountdownText(0));
    }

    [Fact]
    public void One_day_is_tomorrow()
    {
        Assert.Equal("Imorgon är det julafton!", Workshop.CountdownText(1));
    }

    [Fact]
    public void Several_days_are_counted()
    {
        Assert.Equal("Det är 17 dagar kvar till julafton.", Workshop.CountdownText(17));
    }

    [Fact]
    public void Negative_days_throws()
    {
        Assert.Throws<ArgumentOutOfRangeException>(() => Workshop.CountdownText(-1));
    }
}
```

Metoden:

```csharp
public static string CountdownText(int days)
{
    if (days < 0)
        throw new ArgumentOutOfRangeException(nameof(days));

    return days switch
    {
        0 => "Idag är det julafton!",
        1 => "Imorgon är det julafton!",
        _ => $"Det är {days} dagar kvar till julafton."
    };
}
```

</details>

---

## 🔴 Bonus: hitta på en egen metod

Nu är det din tur att vara kunden.

1. Hitta på en liten metod i tomtens verkstad. Några förslag: *renarnas fart*, *hur många pepparkakor går det på en burk*, *hur lång tid tar det att slå in X paket*.
2. Skriv **kundens mening** först, i en mening.
3. Skriv minst **tre tester**, varav ett **gränsfall** och ett som **kastar ett fel**.
4. Se dem röda, skriv metoden, se dem gröna.

---

## 🔴 Bryt koden med flit

När alla metoderna är gröna: ta dem en i taget och **förstör dem med flit**. Se om testerna märker det.

| Ändring | Vilket test blir rött? |
|---|---|
| I `IsOnNiceList`, byt `>` mot `>=` | ? |
| I `CanSleighLift`, byt `<=` mot `<` | ? |
| I `WrapPaperRolls`, ta bort `+ 9` | ? |

Blir **inget** test rött? Då hittade du ett hål i dina tester: lägg till testet som saknas. Ångra sedan sabotaget och se att allt är grönt igen. 🟢

---

## Fundera efteråt

- Vilken metod var svårast att skriva **testet** för, och vilken var svårast att skriva **koden** för?
- Hur många exempel behövde du för att lita på en metod? (Tre exempel är inte ett bevis!)
- Vilket gränsfall hade du glömt om kunden inte hade sagt det rakt ut?
- Blev något rött av fel skäl, till exempel en krasch i stället för *"förväntade X, fick Y"*?

Skriv ner svaren, så tar vi det på onsdag. Du behöver inte lämna in något.

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
