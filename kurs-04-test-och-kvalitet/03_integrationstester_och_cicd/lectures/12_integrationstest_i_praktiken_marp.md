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

## Mocka allt, och du testar luft

Nisse Tjalle vill skriva ett test som kör hela vägen. Så han mockar vågen och mockar släden.

Tomten undrar: *"Och vad är det du testar då?"*

Ingenting. Luft. 🌬️

Du **vill** byta ut något, annars blir testet långsamt. Men vad?

![w:300 En nisse som fuskar med en svarsnyckel medan Tomten kikar](images/fuskaren.png)

---

## Regeln

**Riktiga delar tillsammans. Låtsasdel bara vid kanten.**

**Kanten** är det som lämnar ditt hus:

- 🌐 nätverk och AI-tjänster
- 📧 mejl och sms
- 🕒 klockan
- 💳 betalning

Dina egna klasser ska vara **äkta**.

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

Vågen ger ett heltal. Släden tar emot heltal. Lägg märke till att inget säger **vilken enhet**. 🤔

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

## Enhetstester: alla gröna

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

Plus ett test för att över gränsen ger `false`, och ett för planeraren med mockar. Elva tester, **elva gröna**. 🎉

```text
Passed!  - Failed: 0, Passed: 11
```

---

## Planeraren med mockar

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

Mocken kollar att vikterna **skickas vidare**. Men vågen och släden har fortfarande aldrig träffats.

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

## 🙋 Skrik om du kan svaret: grönt eller rött?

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

Oh noes... lugnt. Rött är inget misslyckande, det är ett **tips**. 🔴➡️🟢

---

## Varför?

Vågen: nalle 450, tåg 1200. Tillsammans **1 650**. Släden: gränsen är 500. `1650 <= 500`? **Nej.**

Tjalles tal är **gram**. Kajsa tror att det är **kilo**.

Ingen klass är fel. **Skarven** är fel. Precis som rymdsonden i början.

![w:340 Två nissar i olika rum som missförstår varandra](images/tva_rum_en_vag.png)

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

```csharp
public const int MaxWeightInGrams = 500_000;   // 500 kilo

public bool CanLift(IEnumerable<int> weightsInGrams) => weightsInGrams.Sum() <= MaxWeightInGrams;
```

Nu **står** enheten där ingen kan missa den.

---

## 🟢 Grönt

```text
Passed!  - Failed: 0, Passed: 12, Total: 12
```

Vilka tester hittade felet? **Inte** enhetstesterna. Ett enda integrationstest.

![w:340 Nissar som firar vid en tavla med gröna kort](images/scrumtavla_nissar.png)

---

## 🍰 Marcus tips

Skriv **enheten i namnet**: `WeightInGrams`, `TimeoutInSeconds`, `PriceInOre`. Tre sekunder att skriva, tre timmar sparade. (Clean code!)

Och skriv **ett** integrationstest för varje skarv du är rädd för. Inte hundra. Ett.

Som en kladdkaka: du smakar på varje del, men du bakar en liten **provkaka** innan du bjuder släkten.

---

## TL;DW

**Vad är ett integrationstest?** Det är helt enkelt att vi testar att våra **riktiga delar fungerar ihop**.

- 🧩 Riktiga delar tillsammans, låtsasdel bara vid **kanten** (nätverk, mejl, klockan, betalning).
- 🔴 Felet sitter ofta i **skarven**, inte i klasserna. Alla enhetstester var gröna, ändå fel.
- 🏷️ Skriv **enheten i namnet**, och ett integrationstest per skarv du är rädd för.

---

## 🧠 Fundera själv

I er chatbox, vilken skarv är **mest skör**?

- Chatten som tar emot svaret från AI:n
- Historiken som sparas och skickas med igen
- Det som formaterar texten

Skriv ett integrationstest på **papper**: vilka riktiga delar, vad är kanten, vad ska hända? Nästa: när en av delarna är en **databas**. 🗄️
