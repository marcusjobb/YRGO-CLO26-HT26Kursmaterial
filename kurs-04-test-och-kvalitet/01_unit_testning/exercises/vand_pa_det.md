# 🕵️ Mysteriet med den försvunna presenten

**Natten till den 24 december.** Släden står lastad, renarna stampar och tomten drar på sig mössan.

Men **en present är borta**. Den låg inte i säcken, och ingen minns att den lämnade verkstaden. Tre metoder i tomtens system är misstänkta. **En av dem ljuger** och har en bugg. De andra två är oskyldiga.

Du är **utredare**. 🔍 Du får se koden, men du får inte köra den på måfå. Du ska **bevisa** vem som är skyldig, och beviset är **ett rött test**.

> Det här är onsdagens eftermiddagspass, efter TDD-föreläsningen. I måndags gissade du koden utifrån testerna. Nu är det tvärtom: du får **koden** och skriver **testerna**. Därför heter övningen *Vänd på det*.

---

## Så spelar ni

Jobba **två och två**. Ni är ett detektivpar.

1. Skapa projekten (se *Förberedelser*) och klistra in `Workshop` med alla tre misstänkta.
2. Läs **vittnesmålen**: det är vad kunden säger att metoden ska göra. Det är *facit på hur den ska bete sig*.
3. Skriv **tre tester per misstänkt** (3 × 3 = nio tester). Använd AAA.
4. Kör. **Förutsäg först:** vilket test tror ni blir rött?
5. Hittar ni en bugg? Skriv upp det röda testet. Det är ert bevis. 🔴

### Poäng

| Vad | Poäng |
|---|---|
| Ett grönt test som kollar ett **eget** fall (inte samma som ett annat) | 1 |
| Ett test med ett **gränsfall** (precis vid gränsen) | 2 |
| Ett test som kontrollerar att ett **fel kastas** | 2 |
| **Ett rött test som avslöjar den skyldige** | 5 |
| Ni **lagar** buggen och alla tester blir gröna | 3 |

Det är inget fel att gissa fel i början. En oskyldig metod som får grönt test är bara ett **alibi**. 😇

> Grönt betyder bara "ingen har hittat något ännu". Det är **ett** rött test som pekar ut tjuven.

**Fusk-varning:** *Testkod (AAA)* är facit på testerna. Öppna den **efter** att ni skrivit egna, annars hittar ni tjuven utan att ha utrett något. 🙈

---

## Förberedelser

```bash
dotnet new classlib -n Mysteriet -f net10.0
dotnet new xunit -n Mysteriet.Tests -f net10.0
dotnet add Mysteriet.Tests reference Mysteriet
```

Ta bort `Class1.cs` och `UnitTest1.cs`. Skapa `Workshop.cs` i `Mysteriet` och klistra in:

```csharp
namespace Mysteriet;

public static class Workshop
{
    public static int ElvesNeeded(int gifts)
    {
        if (gifts < 0)
            throw new ArgumentOutOfRangeException(nameof(gifts), "Antalet paket kan inte vara negativt.");

        return (gifts + 9) / 10;
    }

    public static bool CanTakeOff(int weightKg)
    {
        if (weightKg < 0)
            throw new ArgumentOutOfRangeException(nameof(weightKg), "Vikten kan inte vara negativ.");

        return weightKg < 500;
    }

    public static string ShortenWish(string? wish, int maxLength)
    {
        if (maxLength < 1)
            throw new ArgumentOutOfRangeException(nameof(maxLength), "Max måste vara minst 1.");

        if (string.IsNullOrWhiteSpace(wish))
            return "";

        var trimmed = wish.Trim();

        if (trimmed.Length <= maxLength)
            return trimmed;

        return trimmed[..(maxLength - 1)] + "…";
    }
}
```

Lägg testerna i `Mysteriet.Tests`, till exempel en testklass per misstänkt. Börja varje fil med `using Mysteriet;`.

---

## 🟢 Misstänkt 1: Alvräknaren (`ElvesNeeded`)

*Står i verkstaden och räknar. Verkar ärlig.*

**Vittnesmål (kunden säger):**

1. Om vi antar att jag har **10 paket**, så vill jag att jag får **1 alv** när jag anropar `ElvesNeeded`.
2. Om vi antar att jag har **11 paket**, så vill jag att jag får **2 alvar**. (En alv hinner bara med 10.)
3. Om vi antar att jag har **ett negativt antal paket**, så vill jag att jag får ett **`ArgumentOutOfRangeException`**.

Fundera också: vad ska hända med **0** paket? Det är ett gränsfall. 🕷️

<details>
<summary>Tips</summary>

1. Börja med vittnesmålen: ett test per mening. Det ger dig tre tester direkt.
2. Gränsen går mellan **10** och **11**. Testa båda.
3. Kasta-testet skriver du med `Assert.Throws<ArgumentOutOfRangeException>(() => ...)`.

</details>

<details>
<summary>Testkod (AAA)</summary>

```csharp
public class ElvesNeededTests
{
    [Fact]
    public void Zero_gifts_needs_no_elves()
    {
        // Arrange
        int gifts = 0;

        // Act
        var elves = Workshop.ElvesNeeded(gifts);

        // Assert
        Assert.Equal(0, elves);
    }

    [Fact]
    public void Ten_gifts_needs_one_elf()
    {
        var elves = Workshop.ElvesNeeded(10);

        Assert.Equal(1, elves);
    }

    [Fact]
    public void Eleven_gifts_needs_two_elves()
    {
        var elves = Workshop.ElvesNeeded(11);

        Assert.Equal(2, elves);
    }

    [Fact]
    public void Negative_gifts_is_refused()
    {
        Assert.Throws<ArgumentOutOfRangeException>(() => Workshop.ElvesNeeded(-1));
    }
}
```

</details>

---

## 🟡 Misstänkt 2: Släden (`CanTakeOff`)

*Står vid startbanan och ser lite nervös ut. Vill inte prata om sin lastgräns.*

**Vittnesmål (kunden säger):**

1. Om vi antar att lasten väger **300 kg**, så vill jag att jag får **`true`** (släden lyfter) när jag anropar `CanTakeOff`.
2. Om vi antar att lasten väger **501 kg**, så vill jag att jag får **`false`** (för tungt).
3. Om vi antar att lasten väger **exakt 500 kg**, så vill jag att jag får **`true`**. *"Släden orkar precis 500 kg, inte ett gram mindre."*
4. Om vi antar att vikten är **negativ**, så vill jag att jag får ett **`ArgumentOutOfRangeException`**.

Fyra vittnesmål, men ni ska skriva **tre** tester. Välj de tre som ni tror **bevisar mest**. 🤔

<details>
<summary>Tips</summary>

1. Vilken mening handlar om en **gräns**? Det är där fel brukar gömma sig.
2. 300 och 501 ligger *långt* från gränsen. Vad händer **precis på** den?
3. Ett grönt test på 300 kg bevisar nästan ingenting. Det gör alla metoder gröna som returnerar `true` för små tal.

</details>

<details>
<summary>Testkod (AAA)</summary>

```csharp
public class CanTakeOffTests
{
    [Fact]
    public void Light_load_can_take_off()
    {
        // Arrange
        int weightKg = 300;

        // Act
        var canTakeOff = Workshop.CanTakeOff(weightKg);

        // Assert
        Assert.True(canTakeOff);
    }

    [Fact]
    public void Too_heavy_load_cannot_take_off()
    {
        var canTakeOff = Workshop.CanTakeOff(501);

        Assert.False(canTakeOff);
    }

    [Fact]
    public void Exactly_500_kg_can_take_off()
    {
        var canTakeOff = Workshop.CanTakeOff(500);

        Assert.True(canTakeOff);
    }

    [Fact]
    public void Negative_weight_is_refused()
    {
        Assert.Throws<ArgumentOutOfRangeException>(() => Workshop.CanTakeOff(-1));
    }
}
```

</details>

---

## 🔴 Misstänkt 3: Önskebrevet (`ShortenWish`)

*Klipper i barnens önskebrev så att de får plats på etiketten. Har ett ovanligt lugn.*

**Vittnesmål (kunden säger):**

1. Om vi antar att önskningen är **`"Cykel"`** och max är **10**, så vill jag att jag får **`"Cykel"`** (oförändrad).
2. Om vi antar att önskningen är **`"En jättestor cykel"`** och max är **8**, så vill jag att jag får **`"En jätt…"`**. Totalt 8 tecken, där sista tecknet är `…`.
3. Om vi antar att önskningen är **`null`** eller bara mellanslag, så vill jag att jag får en **tom text**.
4. Om vi antar att max är **0**, så vill jag att jag får ett **`ArgumentOutOfRangeException`**.

Det här är det knepigaste fallet. **Vad händer om önskningen är exakt lika lång som max?** 📏

<details>
<summary>Tips</summary>

1. Längden av `"En jätt…"` ska vara **exakt** max. Skriv `Assert.Equal(8, result.Length)` i testet.
2. Testa att texten är **precis lika lång** som max. Ska den kortas?
3. `null` är ett gränsfall som man glömmer: skriv `Workshop.ShortenWish(null, 10)`.

</details>

<details>
<summary>Testkod (AAA)</summary>

```csharp
public class ShortenWishTests
{
    [Fact]
    public void Short_wish_is_unchanged()
    {
        var result = Workshop.ShortenWish("Cykel", 10);

        Assert.Equal("Cykel", result);
    }

    [Fact]
    public void Wish_of_exactly_max_length_is_unchanged()
    {
        var result = Workshop.ShortenWish("Cykel", 5);

        Assert.Equal("Cykel", result);
    }

    [Fact]
    public void Long_wish_is_cut_and_ends_with_ellipsis()
    {
        var result = Workshop.ShortenWish("En jättestor cykel", 8);

        Assert.Equal("En jätt…", result);
        Assert.Equal(8, result.Length);
    }

    [Fact]
    public void Null_wish_gives_empty_text()
    {
        var result = Workshop.ShortenWish(null, 10);

        Assert.Equal("", result);
    }

    [Fact]
    public void Max_length_zero_is_refused()
    {
        Assert.Throws<ArgumentOutOfRangeException>(() => Workshop.ShortenWish("Cykel", 0));
    }
}
```

</details>

---

## 🏆 Anklagelsen

När ni har kört alla tester ska ni fylla i:

> **Vi anklagar:** ______________ (metodnamn)
> **Beviset (testets namn):** ______________
> **Testet blev rött för att …** ______________

Visa det för läraren. Stämmer beviset får ni **5 poäng**. Laga sedan buggen, kör om alla tester och se dem bli gröna: **+3 poäng**. 🟢

---

## 🤔 Fundera efteråt

- Hur många av era **gröna** tester sa ingenting om den skyldige? (De fanns ändå med och gav alibin åt de oskyldiga.)
- Vilket test hittade tjuven? Var det ett vanligt värde eller ett **gränsvärde**?
- Tre exempel räckte inte för att bevisa att en metod är rätt. Räcker **fyra**? Nio? Vad är det som avgör?

<details>
<summary>Lösningsförslag</summary>

**Den skyldige är `CanTakeOff`.** Se på raden:

```csharp
return weightKg < 500;
```

Vittnesmålet sa att **exakt 500 kg** ska få lyfta. Med `<` blir svaret `false` för just 500. Alltså blev en 500 kg tung present kvar på marken, och det är den som saknades. 🎁

Testet som avslöjar den (rött mot buggen):

```csharp
[Fact]
public void Exactly_500_kg_can_take_off()
{
    var canTakeOff = Workshop.CanTakeOff(500);

    Assert.True(canTakeOff);
}
```

Rött, med meddelandet `Expected: True, Actual: False`. 🔴

Och här är det viktiga: testerna **300 kg** och **501 kg** blir *gröna* även med buggen. De bevisar ingenting om gränsen. Bara ett test **precis vid gränsen** hittar felet.

Lagningen:

```csharp
return weightKg <= 500;
```

Kör alla tester igen: 🟢 allihop.

**De oskyldiga:**

- `ElvesNeeded` räknar `(gifts + 9) / 10`, vilket avrundar uppåt. Gränsen mellan 10 och 11 paket stämmer.
- `ShortenWish` klipper bara när texten är **längre** än max (`<=` släpper igenom exakt max), och klipper till `maxLength - 1` tecken plus `…`.

Har du hittat någon annan väg till samma bevis, till exempel testat 499, 500 och 501 i en `[Theory]`? Det är också rätt. Det finns fler sätt att fånga en tjuv. 🕵️

</details>

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
