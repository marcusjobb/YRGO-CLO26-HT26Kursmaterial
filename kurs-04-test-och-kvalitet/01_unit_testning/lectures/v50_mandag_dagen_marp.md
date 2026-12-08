---
marp: true
theme: nion-dark
paginate: true
footer: "© 2025–2026 Nion Education. Får inte användas av andra skolor utan tillstånd."
---

<!-- _class: title -->

# Måndag vecka 50

**Välkommen till Kurs 4: Test och kvalitetssäkring**

7 december · YRGO · CLO26

![w:520](images/spindel_klattrar_ner.png)

---

## Agenda

1. Välkommen och kursen (vecka för vecka)
2. Repetition: det vi behöver idag
3. Vad är ett unit test, och varför?
4. Koppla in xUnit och se första testet bli 🟢
5. 🕵️ Gissa metoden
6. Backspegel

---

## Repetition (15 min)

Fyra snabba frågor. **Fundera först**, svar på nästa bild.

1. `string[] gifts = ["Docka", "Bil", "Pussel"];` Vad skriver `Console.WriteLine(gifts[1]);` ut? Och vad är sista platsen?
2. Vad är skillnaden mellan ett **fält** och en **property** (`public string Name { get; set; }`)?
3. Vad betyder `private set;` på en property?
4. Vad gör en **konstruktor**, och när körs den?

---

## Svar

1. `"Bil"`. Arrayer börjar på plats **0**, så den sista platsen är `gifts.Length - 1`, alltså `2`.
2. En property ser ut som ett fält utifrån, men har `get` och `set` som kan **styra** vad som får hända.
3. Bara klassen **själv** kan ändra värdet. Utifrån går det bara att läsa.
4. Den körs när du skriver `new` och ger objektet sina **startvärden**.

---

## En bonusfråga: indexer

```csharp
var bag = new GiftBag(["Docka", "Bil", "Pussel"]);
Console.WriteLine(bag[1]);
```

Hur kan man använda `[ ]` på ett **objekt**, inte bara på en array?

---

## Svar: indexer

Klassen har en **indexer**:

```csharp
public string this[int position]
{
    get { return _gifts[position]; }
}
```

`this[int position]` gör att objektet kan läsas med hakparenteser, som en array. Du får se den igen på onsdag. 🎁

---

## Dagens ämnen

- **Kursen:** vad vi ska göra, vecka för vecka
- **Lektion:** Vad är ett unit test? (`11_unit_test_och_aaa_marp.md`)
- **Live:** koppla in xUnit, första gröna testet (`koppla_in_xunit.md`)
- **Övning:** 🕵️ Gissa metoden, sida 1 (`gissa_metoden_1.md`)

> Idag handlar det inte om att kunna allt. Det handlar om att se **ett enda test bli grönt**. 🟢

---

## Backspegel (15 min)

**Skriv själv först** (3 minuter), utan att fråga grannen:

1. Vad är ett unit test?
2. Vad betyder AAA?
3. Vad var roligast, och vad var svårast?

Sedan tar vi några snabba frågor tillsammans.

---

## Det här gjorde vi

- Vi träffades och gick igenom kursen
- Vi repeterade arrayer, properties, konstruktorer och indexer
- Vi lärde oss vad ett **unit test** är, och **AAA**
- Vi kopplade in **xUnit** och såg ett test bli 🟢
- Vi gissade metoder från **kundens meningar**

---

## Härnäst

**Onsdag 9 december:**

- 🔁 **Repetition:** tester och AAA
- 🕵️ **Gissa metoden, sida 2**
- 📼 **TDD:** testet först, kod sen (röd, grön, blå)
- 🔎 **Vänd på det:** ett mysterium att utreda

**Till tisdag eller torsdag (ingen deadline):**

- Koppla in xUnit i ett eget projekt från Kurs 3, och skriv ett första test som går 🟢
- Gissa metoden, sida 1, om du inte hann klart

Vi ses på onsdag! 🎅
