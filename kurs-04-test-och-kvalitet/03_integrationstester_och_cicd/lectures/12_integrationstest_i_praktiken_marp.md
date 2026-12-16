---
marp: true
theme: nion-dark
paginate: true
footer: "© 2025–2026 Nion Education. Får inte användas av andra skolor utan tillstånd."
---

<!-- _class: title -->

# 🧩 Integrationstest i praktiken

Riktiga delar ihop, låtsasdel bara vid kanten

Marcus Ackre Medina · YRGO · CLO26

![w:520 Nissar som tävlar vid ett arbetsbord](images/nissar_sprint.png)

<!-- Kodkälla för hela bildspelet: live/kurs-04-test-och-kvalitet/v52_referens/ (bugg/ och fixad/), provkörd med dotnet test 2026-12-15. Siffrorna "11 gröna och 1 rött" och "12 av 12" gäller referensprojektet utan CountdownWithNow och tidstesterna (de hör till föreläsning 14). -->

---

## Tjalle har en idé

**Nisse Tjalle:** Jag skriver ett test som kör hela vägen: vågen, släden, allt!

**Nisse Kajsa:** Då mockar vi bara allt. Går jättefort!

**Nisse Tjalle:** Okej. Jag mockar vågen och jag mockar släden.

**Tomten:** Och vad är det du testar då?

**Nisse Tjalle:** ...

**Tomten:** Luft, Tjalle. Du testar luft. 🌬️

![w:300 En nisse som fuskar med en svarsnyckel medan Tomten kikar](images/fuskaren.png)

---

## Cliffhangern

Om du byter ut **alla** delar mot låtsasdelar testar du bara att låtsasdelarna är snälla mot varandra.

Men du **vill** byta ut *något*, annars blir testet långsamt och dyrt.

*Vad ska man byta ut, och vad ska man behålla?*

![w:360 Tomten som provsmakar kladdkaka](images/nisse_lon.png)

---

## Regeln

**Riktiga delar tillsammans. Låtsasdel bara vid kanten.**

**Kanten** är det som lämnar ditt hus:

- 🌐 nätverk och AI-tjänster
- 📧 mejl och sms
- 🕒 klockan
- 💳 betalning

Det som ligger **inne** i ditt program (dina egna klasser) ska vara **äkta**.

---

## Vår verkstad: gränssnitten

```csharp
public interface IPresentScale
{
    int Weigh(string present);
}

public interface ISleighLoader
{
    bool CanLift(IEnumerable<int> weights);
}
```

Två delar som ska prata med varandra. Vågen ger ett heltal. Släden tar emot heltal.

*Notera: inget säger **vilken enhet** talen har.* 🤔

---

## Vågen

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

---

## Släden och planeraren

```csharp
public class SleighLoader : ISleighLoader
{
    public const int MaxWeight = 500;

    // Släden räknar i KILO
    public bool CanLift(IEnumerable<int> weights) => weights.Sum() <= MaxWeight;
}
```

```csharp
public class SleighPlanner(IPresentScale scale, ISleighLoader loader)
{
    public bool CanLoad(IEnumerable<string> presents)
    {
        List<int> weights = presents.Select(scale.Weigh).ToList();
        return loader.CanLift(weights);
    }
}
```

---

## Enhetstester: vågen och släden

```csharp
[Fact]
public void Weigh_Teddy_Returns450Grams()
{
    var scale = new PresentScale();
    Assert.Equal(450, scale.Weigh("nallebjörn"));
}

[Fact]
public void CanLift_UnderTheLimit_ReturnsTrue()
{
    var loader = new SleighLoader();
    Assert.True(loader.CanLift([100, 200]));
}
```

Och ett test för att över gränsen ger `false`. Alla gröna. ✅

---

## Enhetstest: planeraren med mockar

```csharp
[Fact]
public void CanLoad_SendsTheWeightsToTheLoader()
{
    var scale = Substitute.For<IPresentScale>();
    scale.Weigh("nallebjörn").Returns(450);
    scale.Weigh("tåg").Returns(1200);
    var loader = Substitute.For<ISleighLoader>();
    loader.CanLift(Arg.Any<IEnumerable<int>>()).Returns(true);
    var planner = new SleighPlanner(scale, loader);

    bool result = planner.CanLoad(["nallebjörn", "tåg"]);

    Assert.True(result);
    loader.Received(1).CanLift(Arg.Is<IEnumerable<int>>(w => w.SequenceEqual(new[] { 450, 1200 })));
}
```

---

## Kör alla tester

```bash
dotnet test
```

```text
Passed!  - Failed: 0, Passed: 11
```

Elva gröna. Tjalle och Kajsa jublar. 🎉

*Men vi har inte låtit vågen och släden mötas.*

![w:340 Två nissar som firar](images/nisse_planning_poker.png)

---

## Integrationstestet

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

🙋 **Skrik om du kan svaret:** grönt eller rött?

---

## 🔴 Rött!

```text
Failed Verkstaden.Tests.SleighIntegrationTests
    .CanLoad_TeddyAndTrain_FitsOnTheSleigh
Assert.True() Failure
Expected: True
Actual:   False

Failed!  - Failed: 1, Passed: 11, Total: 12
```

Elva gröna, **ett rött**. Samma kod, men nu **tillsammans**.

![w:400 Tomten och nissar som drar och skjuter en släde som inte rör sig](images/slade_lyfter_inte.png)

---

## Varför?

Vågen: nalle 450, tåg 1200. Tillsammans **1 650**.

Släden: gränsen är 500. `1650 <= 500`? **Nej.**

Fast Tjalles tal är **gram** (1,65 kilo), och Kajsa tror att det är **kilo**.

Ingen av klasserna är fel. **Skarven** är fel.

Precis som rymdsonden i morse.

![w:360 Två nissar i olika rum som missförstår varandra](images/tva_rum_en_vag.png)

---

## 🎤 Citat för dagen

> **"Shake It Off"**
> Taylor Swift, *1989* (2014)

Så säger man till ett rött test. Rött är inget misslyckande. Det är ett **tips**. 🔴➡️🟢

![w:360 Tomten som dansar och skakar av sig snön](images/tomte_shake_it_off.png)

<!-- Källa: låttiteln "Shake It Off", Taylor Swift, singel 19 aug 2014, albumet 1989 (27 okt 2014) (kontrollerad med WebSearch, Wikipedia: https://en.wikipedia.org/wiki/Shake_It_Off). Bara titeln citeras, ingen låttext. -->

---

## Lagningen: enheten i namnet

```csharp
public interface IPresentScale
{
    int WeighInGrams(string present);
}

public interface ISleighLoader
{
    bool CanLift(IEnumerable<int> weightsInGrams);
}
```

Nu **står** enheten där ingen kan missa den.

---

## Släden räknar nu i gram

```csharp
public class SleighLoader : ISleighLoader
{
    public const int MaxWeightInGrams = 500_000;   // 500 kilo

    public bool CanLift(IEnumerable<int> weightsInGrams) => weightsInGrams.Sum() <= MaxWeightInGrams;
}
```

Och i enhetstesterna blir siffrorna enhetsriktiga:

```csharp
Assert.True(loader.CanLift([100_000, 200_000]));
```

---

## 🟢 Grönt

```text
Passed!  - Failed: 0, Passed: 12, Total: 12
```

Och vilka tester hittade felet? **Inte** enhetstesterna. Det var **integrationstestet**, ett enda.

![w:380 Nissar som firar vid en tavla med gröna kort](images/scrumtavla_nissar.png)

---

## 🍰 Marcus tips

Skriv **enheten i namnet**. `WeightInGrams`, `TimeoutInSeconds`, `PriceInOre`. Det kostar tre sekunder att skriva och sparar dig tre timmar att felsöka.

Och skriv **ett** integrationstest för varje skarv du är rädd för. Inte hundra. Ett.

Det är som en kladdkaka: du smakar på varje del, men du bakar en liten **provkaka** innan du bjuder släkten.

---

## 🧠 Fundera själv

I er chatbox, vilken skarv är **mest skör**?

- Chatten som tar emot svaret från AI:n
- Historiken som sparas och skickas med igen
- Det som formaterar texten

Skriv ett integrationstest på **papper**: vilka riktiga delar, vad är kanten, vad ska hända?

Nästa föreläsning: när en av delarna är en **databas**. 🗄️

![w:300 Detektiv-Tomten med förstoringsglas](images/detektiv_tomte.png)
