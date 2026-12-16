# 🛷 Tomtens rullband: skriv integrationstestet och lag felet

Tomtens verkstad har ett rullband. På det ligger presenterna, och i änden står släden. Vågen väger varje present och släden bestämmer om den orkar lyfta. Alla enhetstester är gröna.

Det är julafton imorgon. Släden vägrar lyfta.

![Släden står kvar på marken trots att alla enhetstester är gröna](../lectures/images/slade_lyfter_inte.png)

Nisse Bosse, som byggde vågen, svär att den är rätt. Nisse Tore, som byggde släden, svär att den är rätt. Båda har rätt. Det är därför det är så svårt.

> 🟢 **Nivå:** grön. Du behöver ha läst `integrationstester_och_testpyramiden.md` eller sett måndagens föreläsning. Börja med 🟢, resten är extra.

---

## Förberedelser

Du behöver samma projekt som i exemplet `verkstaden_enhetstester_grona_integration_rod.md`. Följ det exemplets förberedelser och steg 1 och 2, men **hoppa över** filen `IntegrationTests.cs` (den skriver du själv i den här övningen). Alltså: `Chat.cs`, `Sleigh.cs`, `Letters.cs` och `Countdown.cs` i `Verkstaden`, samt `Fakes.cs` och `UnitTests.cs` i `Verkstaden.Tests`.

Kör `dotnet test`. Åtta gröna? Då är du redo.

---

## 🟢 Varv 1: skriv testet som borde vara grönt

Skapa `RullbandTests.cs` i `Verkstaden.Tests`. Skriv **två** integrationstester med riktiga delar (`new SleighPlanner(new PresentScale(), new SleighLoader())`, inga låtsasdelar):

1. En nallebjörn och ett tåg ska rymmas på släden. (450 g + 1200 g = 1,65 kg. Släden tål 500 kilo.)
2. Trettio cyklar ska rymmas på släden. (En cykel väger 14 000 gram, alltså 14 kilo. 30 × 14 = 420 kilo.)

Använd `planner.CanLoad(...)` och `Assert.True`. För trettio cyklar kan du skriva `Enumerable.Repeat("cykel", 30)`.

**Förutsäg:** blir de gröna eller röda? Kör sedan `dotnet test`.

<details>
<summary>Lösningsförslag</summary>

```csharp
using Verkstaden;

namespace Verkstaden.Tests;

public class RullbandTests
{
    [Fact]
    public void CanLoad_TeddyAndTrain_FitsOnTheSleigh()
    {
        var planner = new SleighPlanner(new PresentScale(), new SleighLoader());

        bool result = planner.CanLoad(["nallebjörn", "tåg"]);

        Assert.True(result);
    }

    [Fact]
    public void CanLoad_ThirtyBicycles_FitsOnTheSleigh()
    {
        var planner = new SleighPlanner(new PresentScale(), new SleighLoader());

        bool result = planner.CanLoad(Enumerable.Repeat("cykel", 30));   // 30 x 14 kg = 420 kg

        Assert.True(result);
    }
}
```

Båda blir **röda**: `Expected: True, Actual: False`. De åtta enhetstesterna är fortfarande gröna.

</details>

---

## 🟢 Varv 2: vem har fel?

Titta på felmeddelandet och på `Sleigh.cs`. Svara med egna ord, i två eller tre meningar:

1. Vad skickar vågen till planeraren för en nallebjörn?
2. Vad tror släden att siffran betyder?
3. Vilken av klasserna är **fel**?

<details>
<summary>Lösningsförslag</summary>

1. Vågen skickar `450`, och det betyder 450 **gram**.
2. Släden tror att `450` är **kilo**. Två present-tyngder (450 och 1200) blir 1650 "kilo", och gränsen är 500.
3. **Ingen av dem är fel var för sig.** Felet sitter i sömmen mellan dem: de har olika antaganden om enheten. Det är precis den sortens fel som enhetstester inte kan se, eftersom varje enhetstest hittade på sina egna siffror.

</details>

---

## 🟢 Varv 3: lag felet

Det finns många sätt att laga det här. Vi tar det enklaste och tydligaste: **skriv enheten i namnet.**

1. I `IPresentScale` och `PresentScale`: byt namn på `Weigh` till `WeighInGrams`. Ta bort kommentaren "Vågen mäter i GRAM".
2. I `ISleighLoader` och `SleighLoader`: byt parameternamnet `weights` till `weightsInGrams`, byt `MaxWeight` till `MaxWeightInGrams` och sätt värdet till `500_000` (500 kilo i gram). Ta bort kommentaren "Släden räknar i KILO".
3. I `SleighPlanner`: byt `scale.Weigh` till `scale.WeighInGrams`.
4. Låt enhetstesterna följa med. Sök efter `Weigh(` i `UnitTests.cs` och byt till `WeighInGrams(`. Släden tar nu gram, så `[100, 200]` ska bli `[100_000, 200_000]` och `[400, 200]` ska bli `[400_000, 200_000]`.

Kör `dotnet test`.

<details>
<summary>Lösningsförslag</summary>

`Sleigh.cs` efter lagningen:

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

Alla tester ska nu vara gröna (tio, med dina två nya). Du kan ha löst det genom att i stället räkna om i planeraren (`weights.Select(g => g / 1000)`). Det fungerar också, men då har du lagat med en omräkning på ett ställe där båda klasserna fortfarande har missvisande namn. Att skriva enheten i namnet gör att nästa utvecklare slipper gissa.

</details>

---

## 🟢 Varv 4: det gröna testet som ljög

Lägg till ett tredje integrationstest: **fyrtio cyklar** (40 × 14 = 560 kilo) ska **inte** rymmas på släden. Använd `Assert.False`.

Här kommer twisten. Det här testet är grönt **även innan** du lagade felet. Dra tillbaka lagningen i tankarna (eller använd `git stash` om du använder git) och förutsäg: var testet grönt av rätt skäl?

<details>
<summary>Lösningsförslag</summary>

```csharp
[Fact]
public void CanLoad_FortyBicycles_IsTooHeavyForTheSleigh()
{
    var planner = new SleighPlanner(new PresentScale(), new SleighLoader());

    bool result = planner.CanLoad(Enumerable.Repeat("cykel", 40));   // 40 x 14 kg = 560 kg

    Assert.False(result);
}
```

Före lagningen blev testet grönt av **fel skäl**: släden fick 560 000 ("kilo") och sa nej, men den hade sagt nej till vilken last som helst över 500 gram. Rätt svar av fel orsak. Det är en av anledningarna till att man alltid vill se ett test **rött** minst en gång: då vet man att det kan bli rött, och av vad.

</details>

---

## 🟡 Varv 5: okänd present

Vad ska hända om någon lägger ett `"hoverboard"` på rullbandet? Skriv ett integrationstest som visar att planeraren (med riktiga delar) kastar `ArgumentException`. Du behöver inte ändra någon kod: testet ska bli grönt direkt.

<details>
<summary>Lösningsförslag</summary>

```csharp
[Fact]
public void CanLoad_UnknownPresent_Throws()
{
    var planner = new SleighPlanner(new PresentScale(), new SleighLoader());

    Assert.Throws<ArgumentException>(() => planner.CanLoad(["hoverboard"]));
}
```

Felet kastas av vågen och går rakt igenom planeraren. Det är också något ett integrationstest visar: att felet *kommer fram* genom flera lager.

</details>

---

## 🔴 Varv 6: gör det omöjligt att blanda ihop

Att skriva enheten i namnet hjälper, men man kan fortfarande skicka `500` när man menar kilo. Ett starkare sätt är att låta **typen** bära enheten.

Skapa `Weight.cs` i `Verkstaden`: en `readonly record struct Weight(int Grams)` med

- `Weight.FromGrams(int)` och `Weight.FromKilograms(int)`
- en `+`-operator som adderar två vikter
- operatorerna `<=` och `>=` som jämför två vikter

Skriv tre tester först (TDD): 14 kilo är 14 000 gram, `450 g + 1200 g` är `1650 g`, och `1650 g <= 500 kg` men inte `560 kg <= 500 kg`.

(Att göra om `IPresentScale` och `ISleighLoader` till att använda `Weight` är en större ändring som du inte behöver göra här. Poängen är att se idén.)

<details>
<summary>Lösningsförslag</summary>

```csharp
namespace Verkstaden;

public readonly record struct Weight(int Grams)
{
    public static Weight FromGrams(int grams) => new(grams);
    public static Weight FromKilograms(int kilograms) => new(kilograms * 1000);

    public static Weight operator +(Weight left, Weight right) => new(left.Grams + right.Grams);
    public static bool operator <=(Weight left, Weight right) => left.Grams <= right.Grams;
    public static bool operator >=(Weight left, Weight right) => left.Grams >= right.Grams;
}
```

```csharp
public class WeightTests
{
    [Fact]
    public void FromKilograms_14_Is14000Grams()
    {
        Assert.Equal(14000, Weight.FromKilograms(14).Grams);
    }

    [Fact]
    public void Plus_AddsTheGrams()
    {
        Weight total = Weight.FromGrams(450) + Weight.FromGrams(1200);

        Assert.Equal(Weight.FromGrams(1650), total);
    }

    [Fact]
    public void LessThanOrEqual_GramsAgainstKilograms_ComparesTheRealWeight()
    {
        Assert.True(Weight.FromGrams(1650) <= Weight.FromKilograms(500));
        Assert.False(Weight.FromKilograms(560) <= Weight.FromKilograms(500));
    }
}
```

Nu går det inte att jämföra gram med kilo av misstag: båda sidor är en `Weight`, och omvandlingen sker på ett enda ställe. (Om du bara skrev `<=` och fick kompilatorn att klaga på att `>=` saknas: det är ett krav i C# att de kommer i par.) Har du löst det med ett eget namn eller en annan form är det helt okej.

</details>

---

## Och sedan då?

Har du gjort varv 1 till 4 har du gjort tisdagens integrationsövning. Nästa steg är `testa_mot_sqlite_i_minnet.md`.

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
