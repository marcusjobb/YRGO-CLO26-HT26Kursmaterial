---
marp: true
theme: nion-dark
paginate: true
footer: "© 2025–2026 Nion Education. Får inte användas av andra skolor utan tillstånd."
---

<!-- _class: title -->

# Onsdag vecka 50

**Skrik ut svaren, och skriv facit först**

9 december · YRGO · CLO26

![w:520](images/tomte_vettskramd.png)

---

## 🎄 15 dagar till julafton

Tomten har ett problem: nissarna har fått en ny lönemaskin, och ingen vet om den räknar rätt.

Idag lär du dig **bevisa** att kod fungerar. Inte hoppas.

Dagens uppdrag:

**Förmiddag**

1. 🔁 Repetition: tester och AAA
2. 🎁 Läxan från tisdag: Tomtens verkstad
3. 📼 Föreläsning 1: skriv facit först (och tre lärdomar)
4. 🕵️ Gissa metoden, sida 2
5. 🔴🟢🔵 Föreläsning 2: röd, grön, blå live, och 😈 Sabotören

**Eftermiddag**

6. 🔁 Föreläsning 3: `[Theory]` och listor
7. 🎄 Föreläsning 4: Kalender-katan
8. 🔎 Mysteriet: vem är den skyldiga metoden?

---

## Repetition (15 min): tester och AAA

Fem rundor, **utan dator**. Vi kör på **SKRIK**: kan du svaret, skrik ut det! Fel svar är lika bra, så skrik ändå. Svar på nästa bild.

Poäng i klassen på tavlan: 🏆 **Tomtens uppvärmning**.

---

## Runda 1: sant eller falskt?

**Skrik SANT eller FALSKT** (tummen upp 👍 eller ner 👎):

1. Ett unit test kollar **en liten bit kod**, oftast en metod.
2. Ett test utan `[Fact]` körs ändå, för xUnit hittar det på namnet.
3. Ett rött test betyder alltid att **testet** är dåligt.
4. `Assert` är där du säger vad du **förväntar** dig.

---

## Svar: runda 1

1. 👍 En liten bit. Som att smaka på smeten, inte på hela kakan.
2. 👎 xUnit hoppar över den. Ett test som aldrig körs är det tråkigaste som finns.
3. 👎 Rött är ett **tips** om vad som ska lagas. Det är ofta **koden** som är fel.
4. 👍 *Assert* = kontrollera, mot det du väntar dig.

---

## Runda 2: AAA-pussel

Raderna är **blandade**. I vilken ordning står de? **Skrik** den första raden: Arrange, Act eller Assert?

```csharp
Assert.Equal(3, days);
var days = ChristmasCalendar.DaysUntilChristmasEve(today);
var today = new DateOnly(2026, 12, 21);
```

Vilken rad är **Act**? Vilken rad kunde inte ha stått först?

---

## Svar: runda 2

```csharp
// Arrange
var today = new DateOnly(2026, 12, 21);

// Act
var days = ChristmasCalendar.DaysUntilChristmasEve(today);

// Assert
Assert.Equal(3, days);
```

`days` finns inte förrän **Act** har körts, så `Assert` kan inte stå först. Och `today` måste finnas **innan** vi anropar metoden.

---

## Runda 3: kundens mening → AAA

Kunden säger:

> *"Om vi antar att idag är **1 december 2026**, så vill jag att jag får **23** när jag frågar kalendern hur många dagar det är kvar till julafton."*

**Skrik:** vilken del är **Arrange**, vilken är **Act** och vilken är **Assert**?

<details>
<summary>Svar</summary>

- *"idag är 1 december 2026"* = **Arrange**
- *"när jag frågar kalendern"* = **Act**
- *"jag får 23"* = **Assert**

</details>

---

## Runda 4: rött eller grönt? 🔴🟢

Kalendern från måndagen. Testet:

```csharp
var today = new DateOnly(2026, 12, 25);
var days = ChristmasCalendar.DaysUntilChristmasEve(today);
Assert.Equal(364, days);
```

**Förutsäg innan vi kör:** rött eller grönt? Vad står det efter `Actual:`?

<details>
<summary>Svar</summary>

🔴 **Rött.** `Actual: -1`. Julafton i år har redan varit. Ett **bra** rött: testet berättade om en bugg vi inte tänkt på.

</details>

---

## Runda 5: hitta felet i testet 🔍

```csharp
public void Is_zero_on_Christmas_Eve()
{
    var d = new DateOnly(2026, 12, 24);
    Assert.Equal(
        ChristmasCalendar.DaysUntilChristmasEve(d),
        ChristmasCalendar.DaysUntilChristmasEve(d));
}
```

Det finns **två** fel. **Skrik** dem!

<details>
<summary>Svar</summary>

1. Det saknas `[Fact]`, så testet **körs aldrig**.
2. Det jämför metoden med **sig själv**. `x == x` är alltid sant, så testet kan **aldrig** bli rött. Det väntade värdet ska vara ett **facit** du har bestämt i förväg, här `0`.

</details>

> Ett test som aldrig kan bli rött bevisar ingenting. Det är en ledtråd till senare idag. 🕵️

---

## Dagens ämnen

- **Genomgång:** tisdagens läxa, Tomtens verkstad (`tomtens_verkstad.md`)
- **Föreläsning 21:** Skriv facit först (`21_skriv_facit_forst_marp.md`)
- **Övning:** 🕵️ Gissa metoden, sida 2 (`gissa_metoden_2.md`)
- **Föreläsning 22:** Röd, grön, blå live (`22_rod_gron_bla_live_marp.md`)
- **Föreläsning 23:** `[Theory]` och listor (`23_theory_och_listor_marp.md`)
- **Föreläsning 24:** Kalender-katan (`24_kalender_kata_marp.md`)
- **Övning:** 🔎 Vänd på det: mysteriet (`vand_pa_det.md`)
- **Notes att läsa efteråt:** `tdd_rod_gron_bla.md` och `vad_kan_ga_fel.md` (från måndagen)

> Idag får du **skrika**, **gissa fel**, **sabotera** och **utreda**. Ingen blir bedömd. 🎅

---

## Backspegel (15 min)

**Skriv själv först** (3 minuter), utan att fråga grannen:

1. Vad är **TDD**, med dina egna ord? Rita gärna 🔴🟢🔵.
2. Varför ska ett test vara **rött** innan det blir grönt?
3. Vilken sorts värden gömmer buggar? Ge tre exempel.
4. Vad var roligast idag, och vad var svårast?

Sedan tar vi några snabba frågor tillsammans.

---

## Det här gjorde vi

- Vi repeterade tester och **AAA** och gick igenom tisdagens läxa
- Vi gissade metoder utifrån hur de beter sig
- Vi skrev **facit först** och avslöjade en lönemaskin som hade fel
- Vi körde **🔴 → 🟢 → 🔵** och såg testerna fånga en sabotör
- Vi utredde ett mysterium och bevisade vem som var skyldig

---

## Härnäst

**Torsdag (läxa, ingen deadline):**

- 🥨 **Pepparkaksbageriet:** hela 🔴🟢🔵 på egen hand (`tdd_pepparkaksbageriet.md`)

**Fredag, handledning online 09–11:**

- 🕵️ **Gissa metoden, sida 3** (ninjanivå, `gissa_metoden_3.md`). Ta med frågorna hit!

**Måndag 14 december:**

- Vi jobbar som ett team: **Scrum** och **user stories**. Inlämning 1 delas ut.

Vi ses på måndag! 🎅
