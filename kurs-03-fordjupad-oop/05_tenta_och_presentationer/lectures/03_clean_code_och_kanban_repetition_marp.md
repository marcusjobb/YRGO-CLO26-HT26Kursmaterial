---
marp: true
theme: nion-dark
paginate: true
footer: "© 2025–2026 Nion Education. Får inte användas av andra skolor utan tillstånd."
---

<!-- _class: title -->

# Clean code, refaktorering, kodgranskning och Kanban

**Repetition: tillbaka till verkstaden Hjulet**

---

## Refaktorering

![bg right:35%](images/koncept_stadad_verkstad.png)

> Refaktorering ändrar hur koden **ser ut**, inte vad den **gör**.

- Kör programmet före och efter. Samma utskrift = du har inte förstört något.
- Små steg. Ett byte i taget.

Varför? Koden läses mycket oftare än den skrivs. Underhållbar kod = kod som nästa person (eller du om ett halvår) förstår och vågar ändra.

---

## Fem code smells

| Smell | Så känner du igen det | Vad du gör |
|---|---|---|
| Lång metod | Du måste scrolla | Extract Method |
| Duplicerad kod | Samma regel på två ställen | Lägg den i en metod |
| Magiskt tal | `0.25m` utan förklaring | `const decimal Vat = 0.25m;` |
| Stor klass | Klassen vet om allt | Dela upp ansvaret |
| Lång parameterlista | Sju parametrar | Skicka ett objekt |

Ett smell är ett **tecken**, inte ett fel.

---

## Extract Method och Rename

Före:

```csharp
decimal t = 0;
foreach (var r in rows) t += r.P * r.Q;
t = t * 1.25m;
```

Efter:

```csharp
const decimal VatFactor = 1.25m;

decimal total = CalculateSubtotal(rows) * VatFactor;
```

Ett bra namn är dokumentation. Det ersätter ofta en kommentar.

---

## Principerna

| Princip | På en rad |
|---|---|
| **DRY** (Don't Repeat Yourself) | Varje kunskap på ett ställe |
| **KISS** (Keep It Simple, Stupid) | Det enklaste som fungerar |
| **SRP** (Single Responsibility Principle) | En klass, ett skäl att ändras |
| **SoC** (Separation of Concerns) | Gränssnitt, logik och data hålls isär |

SRP är S:et i **SOLID**. De andra fyra bokstäverna är bra att ha hört talas om.

---

## Kodgranskning

- Två roller: **förare** kör programmet, **granskare** följer checklistan.
- Checklistan gör granskningen likadan varje gång.
- Skriv **vad** felet är och **vad som händer** om det får vara kvar.

> Granska koden, inte personen. "Den här metoden gör tre saker" i stället för "du skriver rörigt".

---

## Kanban i kaféköket

![h:380](images/koncept_kanban_kok.png)

Fyra kolumner. Den andra har bara två kort. Varför tror du att det är så?

---

## Kanban

| Begrepp | Betyder |
|---|---|
| **Tavla** | Visar allt arbete i kolumner |
| **Kort** | En uppgift |
| **Kolumner** | Backlog → Working → Test → Done |
| **WIP-gräns** (Work In Progress) | Max antal kort i en kolumn samtidigt |
| **Flaskhals** | Där korten fastnar |
| **Backlog** | Det som väntar på att börja |

**Pull, inte push:** du tar ett nytt kort när du har plats. Ingen trycker på dig fler.

---

## Regex, snabbt

| Mönster | Matchar |
|---|---|
| `\d` | En siffra |
| `+` | En eller flera av det före |
| `^` och `$` | Början och slutet av texten |
| `[A-Z]` | En stor bokstav A–Z |
| `\d{3}` | Exakt tre siffror |

`^\d{3} \d{2}$` matchar ett postnummer som `431 37`.

---

## Snabbfrågor (svar på nästa bild)

1. Du byter namn på `x` till `totalPrice`. Har programmet ändrat beteende?
2. Samma momsberäkning finns i tre klasser. Vilken princip bryts?
3. Kolumnen Working har fem kort och WIP-gränsen är tre. Vad gör teamet?

---

## Svar

1. Nej. Det är refaktorering (Rename).
2. DRY.
3. Ingen tar ett nytt kort. Teamet hjälps åt att få klart det som redan är påbörjat.

---

## Summan av kardemumma

- Refaktorering: samma beteende, bättre kod.
- Smells är tecken. Extract Method och Rename är dina första verktyg.
- DRY, KISS, SRP, SoC: en sanning, enkelt, ett ansvar, saker isär.
- Kanban: se arbetet, begränsa det som pågår, dra nytt när det finns plats.

**Proffsens tips:** lämna koden lite snyggare än du hittade den. Ett namn i taget räcker.
