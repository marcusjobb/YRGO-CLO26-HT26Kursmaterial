---
marp: true
theme: nion-dark
paginate: true
footer: "© 2025–2026 Nion Education. Får inte användas av andra skolor utan tillstånd."
---

# 🎄 Kalender-katan

TDD på måndagens kalender: skottår, och en dag som inte fanns

Marcus Ackre Medina · YRGO · CLO26

---

## 📅 Dagen som inte fanns

Sverige, februari **1712**. Kalendern har kommit i otakt, efter ett försök att byta system som aldrig blev klart.

Lösningen blev så här: februari fick **30 dagar**. Det året fanns en **30 februari**. På riktigt.

Kalendrar är fulla av fällor. Idag testar vi tomtens.

### 🤔 Vilka datum tror du är mest knepiga för en nedräkning till julafton?

<!-- Källa: bl.a. Wikipedia "Swedish calendar" och timeanddate.com ("February 30"). Almanackan från 1712 med en vigsel den 30 februari brukar citeras som belägg. -->

---

![Vilken dag är det egentligen? w:860](images/kalender_jul.png)

---

## Kalendern från måndagen

```csharp
public static int DaysUntilChristmasEve(DateOnly today)
{
    var christmasEve = new DateOnly(today.Year, 12, 24);
    return christmasEve.DayNumber - today.DayNumber;
}
```

Kunden vill att nedräkningen alltid räknar mot **nästa** julafton, även när julafton har passerat. Och den ska funka även över ett **skottår**.

---

## ✍️ Skriv bandet (två och två, 90 sekunder)

Hur många dagar är det kvar till julafton (24 dec) de här dagarna?

| Idag är det | Dagar kvar |
|---|---|
| 24 december 2026 | ? |
| 25 december 2026 | ? |
| 25 december 2027 | ? |
| 1 mars 2028 | ? |

Tips: **2028 är ett skottår.** Ingen miniräknare. Skriv facit först!

---

## Facit

| Idag är det | Dagar kvar |
|---|---|
| 24 december 2026 | **0** |
| 25 december 2026 | **364** |
| 25 december 2027 | **365** (29 februari 2028 ligger emellan) |
| 1 mars 2028 | **298** |

Hur många fick 364 för den 25 december 2027? 😬 Det är **skottårsfällan**.

---

## 🔴 Ett test, fyra rader facit

```csharp
[Theory]
[InlineData(2026, 12, 24, 0)]
[InlineData(2026, 12, 25, 364)]
[InlineData(2027, 12, 25, 365)]
[InlineData(2028, 3, 1, 298)]
public void Counts_days_to_the_next_Christmas_Eve(
    int year, int month, int day, int expected)
{
    // Arrange
    var today = new DateOnly(year, month, day);

    // Act
    var days = ChristmasCalendar.DaysUntilChristmasEve(today);

    // Assert
    Assert.Equal(expected, days);
}
```

---

## 🔴 Förutsäg: vilka rader blir röda?

Med **måndagens** metod, som räknar mot årets julafton:

| Idag är det | Förväntat |
|---|---|
| 24 december 2026 | 0 |
| 25 december 2026 | 364 |
| 25 december 2027 | 365 |
| 1 mars 2028 | 298 |

**Skrik:** vilka rader blir röda?

<details>
<summary>Svar</summary>

Rad 2, 3 och 4. Alla datum efter 24 december räknar mot **förra** julafton och blir **negativa**. Rad 1 är grön. Det är **rött av rätt skäl**: `Actual: -1`.

</details>

---

## 🃏 Fuskaren, version kalender

En nisse fixade det snabbt:

```csharp
if (today > christmasEve)
    return 365 - (today.DayNumber - christmasEve.DayNumber);
```

Resultat: rad 1 🟢, rad 2 🟢 (`364`), rad 3 🔴 (`364`, men facit säger `365`).

Fuskaren **gissade att året alltid har 365 dagar**. Facit-bandet avslöjade det.

> Hade vi bara testat 25 december 2026 hade fuskaren klarat sig. 🕵️

---

![Fuskaren är tillbaka w:860](images/fuskaren.png)

---

## 🟢 Grönt, och 🔵 blått

```csharp
public static int DaysUntilChristmasEve(DateOnly today)
{
    var christmasEve = NextChristmasEve(today);
    return christmasEve.DayNumber - today.DayNumber;
}
private static DateOnly NextChristmasEve(DateOnly today)
{
    var thisYear = new DateOnly(today.Year, 12, 24);
    return today > thisYear ? new DateOnly(today.Year + 1, 12, 24)
        : thisYear;
}
```

- `DayNumber` räknar skottdagen åt oss, så vi slipper gissa antal dagar.
- 🔵 Vi plockade ut **`NextChristmasEve`** som en egen metod med ett tydligt namn.
- Kör testet: alla fyra rader 🟢.

---

## 🔓 Svaret på Ariane

Ett test med en fart **större än den gamla raketens**, med frågan:

> *Får talet plats i ett 16-bitars heltal?*

```csharp
int speed = 40000;
short stored = (short)speed;     // utan koll
Console.WriteLine(stored);       // -25536 😱
```

Utan en vakt blir ett för stort tal ett **minustal**, tyst. Med `checked` blir det ett **tydligt fel**:

```csharp
short stored = checked((short)speed);   // OverflowException
```

**Kanterna:** *väldigt stort tal* står redan på checklistan. 💡

---

## Vad vi lärde oss idag

1. **Facit först.** Du kan inte se ett fel om du inte vet vad rätt är.
2. 🔴🟢🔵 **Röd, grön, blå.** Rött av rätt skäl, så lite kod som möjligt, städa med trygghet.
3. **Testa kanterna.** Där buggar bor: tom, ett, gränsen, nonsens, för stort.
4. **Ett grönt test bevisar inte rätt kod.** Ett rött test kan bevisa fel.
5. **`[Theory]`** när samma regel ska prövas med många värden, och **listor** testas på kanterna.

💡 **Era tre lärdomar från berättelserna:** fel finns och någon måste leta (1947), kanterna avslöjar det som gick sönder (1996), och ett test ska vara så lätt att du skriver det hela tiden (1997).

---

## 🧑‍🍳 Proffsens tips

Ställ den här frågan till **varje** test du skriver, och till varje test som en AI skriver åt dig:

> **"Vad händer med det här testet om jag sätter tillbaka buggen?"**

Blir det inte rött är det **dekoration**.

Det är som att **smaka på kladdkakssmeten innan du tror att den är klar**. Du bestämmer hur den *ska* smaka först, sedan bakar du tills den gör det. Annars har du en kladdkaka som du *tycker* är bra, bara för att du lagade den själv. 🍫

---

## 🔎 Din tur: mysteriet

Nu är det **du** som är detektiven.

Tre misstänkta metoder. En har en bugg. Du får **koden**, du ska skriva tre tester per metod, och **bevisa** vem som är skyldig.

Du hittar det i `vand_pa_det.md`.

Jobba två och två. Poäng för varje bugg ni hittar med ett **rött** test. 🏆

---

![Detektiv-tomten på spåret w:860](images/detektiv_tomte.png)

---

## 🎤 Avslutningsfråga

Skriv på lappen (1 minut), utan att fråga grannen:

1. Vad betyder 🔴, 🟢 och 🔵?
2. Varför ska man se ett test **rött** innan man litar på det **grönt**?
3. Nämn **tre kanter** där buggar bor.

Vi tar några svar. Backspegeln tar resten. 🎅
