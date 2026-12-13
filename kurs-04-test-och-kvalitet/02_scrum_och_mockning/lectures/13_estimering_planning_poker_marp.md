---
marp: true
theme: nion-dark
paginate: true
footer: "© 2025–2026 Nion Education. Får inte användas av andra skolor utan tillstånd."
---

<!-- _class: title -->

# 🃏 Estimering och planning poker

Hur lång tid tar det att packa en släde? Gissa!

![w:560](images/nisse_planning_poker.png)

Marcus Ackre Medina · YRGO · CLO26

---

## Det här kan du efter idag

1. Säga varför det är **svårt** att gissa tid
2. Förklara **relativ estimering** och **poäng**
3. Spela **planning poker** med Fibonacci-tal
4. Förstå att **poäng inte är timmar**, och vad **velocity** är

Mer i notes: [Estimering och planning poker: gissa tillsammans, bli klokare](../notes/estimering_planning_poker.md).

---

## Problemet

Tomten frågar nissarna:

> "Hur lång tid tar det att bygga en leksakståg?"

- Nisse 1: "Två timmar!"
- Nisse 2: "Två dagar."
- Nisse 3: "Beror på vem som bygger."

Alla har rätt. Och alla gissar **olika**.

---

## Varför är det svårt att gissa?

| Orsak | Exempel |
|---|---|
| Vi är optimister | "Det tar bara en stund" |
| Vi glömmer det oväntade | Sågen går sönder, någon blir sjuk |
| Olika personer, olika tempo | En snabb nisse och en nybörjare |
| Vi har inte gjort det förut | Hur lång tid tar något nytt? |
| Vi glömmer testerna | Skriva, testa och rätta tar tid |

![bg right:30% contain](images/spindel_klattrar_ner.png)

---

## 💬 Prata 2 minuter med grannen

**Tänk på en uppgift i skolan som tog mycket längre tid än du trodde. Varför det?**

---

## Gissa inte i timmar, gissa i storlek

Det är lättare att säga **"den här är större än den andra"** än **"den tar 3 timmar och 20 minuter"**.

**Relativ estimering:** vi jämför uppgifter med varandra.

| Uppgift | Jämfört med pepparkakan |
|---|---|
| Baka en pepparkaka | Referensen: **3 poäng** |
| Baka en bunt pepparkakor | Ungefär dubbelt: **5-8 poäng** |
| Baka en pepparkakshus | Mycket större: **13 poäng** |
| Ta ut ur ugnen | Mindre: **1 poäng** |

---

## Fibonacci: 1, 2, 3, 5, 8, 13

Vi använder inte alla tal. Vi använder **Fibonacci-serien**:

> 1 · 2 · 3 · 5 · 8 · 13 · 21

Varför? För att det inte går att skilja på 14 och 15, men man ser skillnaden på 8 och 13.

Ju **större** uppgiften är, desto **osäkrare** är vi. Därför blir hoppen större.

---

## Poäng är inte timmar ⚠️

Det här är den viktigaste regeln.

| | **Timmar** | **Story points** |
|---|---|---|
| Mäter | Tid för **en** person | **Storlek, osäkerhet och arbete** |
| Samma för alla? | Nej, beror på vem | Ja, för teamet |
| Gissas som | Exakt tid | Relativt till andra |

"5 poäng" betyder inte "5 timmar" och inte "5 dagar". Det betyder: **ungefär så stor som de andra femmorna**.

---

## 🃏 Planning poker: reglerna

1. **Product Owner** läser upp en user story
2. Teamet **frågar** tills alla förstår
3. Alla väljer ett kort **i hemlighet**
4. Alla visar korten **samtidigt**
5. Om alla valde lika: klart. Annars **pratar** de som valde högst och lägst
6. Rösta igen

Varför samtidigt? Annars **påverkar** den första vad alla andra väljer.

---

## 🎬 Live: Planning poker

<!-- WOW-MOMENT: Kör planning poker live. Alla har kort (1,2,3,5,8,13) eller viker pappersbitar. Läs upp storyn: "Som tomte vill jag se vilka barn som varit snälla så att jag vet vilka som ska få present." Alla väljer i hemlighet, alla visar SAMTIDIGT. Förhoppningsvis visar någon en 1:a och någon en 13:a. Fråga dem: "Vad tänkte du?" 1:an: "Det är bara en lista." 13:an: "Men vem avgör vad som är snäll? Och var kommer data ifrån?" Ingen hade förstått storyn på samma sätt. Det är poängen: siffran är oviktig, samtalet är allt. -->

Vi spelar den här:

> **Som** tomte **vill jag** se vilka barn som varit snälla **så att** jag vet vilka som ska få present.

![bg right:30% contain](images/nisse_planning_poker.png)

1. Tänk. Välj kort. **Visa inte.**
2. Tre, två, ett, **visa!**

---

## Vad hände?

Det är **nästan alltid** så här:

| Någon visade | Tänkte |
|---|---|
| **1** | "Det är bara en lista, en SELECT" |
| **13** | "Men vem avgör vad som är snäll? Var kommer datan ifrån? Hur uppdaterar vi?" |
| **5** | "Jag tänkte typ en sorterad lista med ett filter" |

Ingen hade **förstått storyn på samma sätt**.

> Det är inte siffran som är poängen. Det är **samtalet** som siffran startar.

---

## 💬 Prata 2 minuter med grannen

**Du visade 1, grannen visade 13. Vad säger ni till varandra?**

Prova en gång på riktigt. Vem har rätt?

---

## Vad som händer efter en skillnad

1. Den med **lägst** kort berättar vad hen tänker
2. Den med **högst** kort berättar vad hen tänker
3. Teamet inser att de har **missat något** i storyn
4. Product Owner **förtydligar**
5. Alla väljer igen, och nu hamnar de ofta nära varandra

Oftast sparar en minuts diskussion **veckor** av fel bygge.

---

## Några vanliga kort

| Kort | Betydelse |
|---|---|
| **1, 2, 3** | Liten, tydlig, enkel |
| **5, 8** | Medel. Det finns lite att fundera på |
| **13** | Stor. Kan den delas upp? |
| **21 eller ?** | För stor eller oklar. Dela upp eller fråga mer |
| ☕ | "Jag behöver en paus" |

En story på **13 eller mer** är ofta ett tecken på att den är för stor för en sprint.

---

## Dela upp stora stories

![bg right:30% contain](images/scrumtavla_nissar.png)

13 poäng: "Som tomte vill jag hantera alla önskelistor."

Delas upp i:
- 3p: "Se en lista"
- 3p: "Sortera listan"
- 5p: "Lägga till nya önskemål"
- 2p: "Ta bort ett gammalt"

Mindre bitar är lättare att gissa **och** att testa.

---

## 💬 Prata 2 minuter med grannen

**Ta storyn "Som barn vill jag skicka en önskelista till tomten". Vad kan den delas upp i?**

Hur många delar? Vad blir poängen för varje del?

---

## Velocity: hastigheten

Efter några sprintar kan teamet räkna:

| Sprint | Poäng som blev klara |
|---|---|
| 1 | 18 |
| 2 | 22 |
| 3 | 20 |

Genomsnitt: **ungefär 20 poäng per sprint**. Det kallas **velocity**.

Då kan Product Owner säga: *"Vi har 60 poäng i backloggen. Det blir cirka 3 sprintar."*

---

## Velocity är för teamet

- Använd den för att **planera**, inte för att tävla
- Jämför **aldrig** ett team med ett annat. 20 poäng hos ett team är inte samma som 20 hos ett annat
- Går den upp och ned? Helt normalt, särskilt i början
- Mät **hur ni lär er**, inte hur snabbt ni kan jobba

> Marcus tips: om ledningen börjar använda velocity som en prestationsmätare, kommer teamet börja gissa högre poäng. Då är den värdelös.

---

## Det här tar du med dig

- Det är svårt att gissa tid. Alla är optimister
- Gissa **relativt**, med **poäng**, inte timmar
- Fibonacci: 1, 2, 3, 5, 8, 13
- **Planning poker:** alla visar samtidigt
- **Skillnaderna** är poängen. Prata!
- **Velocity** = hur många poäng teamet hinner per sprint

---

## Nu: övningar

- 🃏 [Planning poker: tomten](../exercises/planning_poker_tomten.md)
- 🔎 [Vad är fel med sprinten?](../exercises/vad_ar_fel_med_sprinten.md)

**Läxa:** [Scrum i vardagen](../exercises/laxa_scrum_i_vardagen.md). Ingen deadline.

Vi ses på onsdag: mockning, DI och integrationstester. 🎅
