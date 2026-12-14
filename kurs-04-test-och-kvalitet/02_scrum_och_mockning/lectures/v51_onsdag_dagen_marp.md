---
marp: true
theme: nion-dark
paginate: true
footer: "© 2025–2026 Nion Education. Får inte användas av andra skolor utan tillstånd."
---

<!-- _class: title -->

# Onsdag vecka 51

**Låtsasdelar, interface och att göra koden testbar**

16 december · YRGO · CLO26

![w:520](images/tomte_last_fel.png)

---

## 🎄 8 dagar till julafton

Tomtens chatbox ska prata med en riktig AI. Men vad händer med dina tester när AI:n är nere, dyr eller svarar olika varje gång?

Idag lär du dig **göra koden testbar**, så att testet går på 2 millisekunder och aldrig ringer någon.

---

## Agenda

1. Repetition: måndagen och läxan (15 min)
2. 🧸 Varför mocka? Interface gör koden testbar
3. 🎭 NSubstitute: låtsasdelar på tre rader
4. 💉 Dependency Injection: så att man *kan* byta ut delarna
5. 🧰 Testramverken och att prata med en AI från kod
6. Backspegel (15 min)

---

## Repetition (15 min)

Sex snabba frågor från måndagen och läxan. **Fundera först**, svar på nästa bild.

1. Vilka tre roller finns i Scrum, och vad gör varje roll?
2. Vad är en **sprint**, och vad händer på en **retro**?
3. Hur ser en **user story** ut? Skriv mallen.
4. Vad betyder **Given, When, Then** i Gherkin?
5. Varför mäter vi i **poäng** och inte i timmar?
6. I läxan *Scrum i vardagen*: vilken vardagssak hittade du Scrum i?

---

## Svar

1. **Product Owner** (vad är viktigast), **Scrum Master** (hjälper teamet, röjer hinder), **teamet** (bygger). Tomten är Product Owner, nissarna är teamet.
2. En sprint är en kort period (ofta 1 till 4 veckor) med ett mål. På retron pratar teamet om vad som gick bra, vad som gick dåligt och vad vi ändrar.
3. *Som* [roll] *vill jag* [önskan] *så att* [nytta].
4. **Given** (utgångsläget), **When** (det som händer), **Then** (det som ska hända). Det är AAA fast på vanlig svenska.
5. Poäng mäter hur **svårt** något är jämfört med annat. Timmar blir fel för att olika personer jobbar olika snabbt.
6. Det finns inget fel svar. Berätta vad du hittade, till exempel packlistan inför en resa eller en matlagning med uppdelade roller.

---

## Dagens ämnen

Idag blir koden **testbar**. Det är bron mellan måndagens team och inlämningens chatbox.

- **21:** [🧸 Varför mocka? Interface gör koden testbar](21_varfor_mocka_och_interface_marp.md)
- **22:** [🎭 NSubstitute: låtsasdelar på tre rader](22_nsubstitute_marp.md)
- **23:** [💉 Dependency Injection](23_dependency_injection_marp.md)
- **24:** [🧰 Testramverken och att prata med en AI från kod](24_testramverk_och_ai_fran_kod_marp.md)

> Målet idag är inte att kunna orden. Det är att kunna **byta ut en del** i din kod utan att något går sönder.

---

## Så hänger det ihop med inlämningen

Inlämning 1, Tomtens automagiska chatbox, har en chatt som ringer en riktig AI. Det ni lär er idag är det som gör att ni kan **testa** den chatten:

- ett **interface** (`IChatClient`) mellan chatten och AI:n
- en **mock** (NSubstitute) som låtsas vara AI:n i testerna
- **Dependency Injection** så att rätt del hamnar på rätt plats

Utan det här blir inlämningens tester långsamma, dyra och slumpmässiga.

---

## Övningar idag

Alla börjar med 🟢. Börja där.

- 🟢 **Tomtens postbud:** interface och en handskriven fake (`tomtens_postbud_interface.md`)
- 🟢 **Mocka chatten:** NSubstitute på tre rader (`mocka_chatten_nsubstitute.md`)
- 🟢 **Testa felsvaret:** chatten när AI:n svarar FAILURE (`testa_felsvaret.md`)

Övningarnas filer ligger i `exercises/`, se veckans lista i portalen.

---

## Backspegel (15 min)

**Skriv själv först** (3 minuter), utan att fråga grannen:

1. Varför kan man inte enhetstesta en klass som gör `new HttpClient()` inuti sig själv?
2. Vad är ett **interface**, och vad vinner man på ett?
3. Vad gör `Substitute.For<IChatClient>()` och vad gör `.Returns(...)`?
4. Vad är **Dependency Injection**, med egna ord?
5. Vad var roligast, och vad var svårast?

Sedan tar vi några snabba frågor tillsammans.

---

## Det här gjorde vi

- Vi såg varför en klass som ringer en riktig AI **inte går att testa**
- Vi la ett **interface** mellan chatten och AI:n
- Vi skrev en **mock** med NSubstitute och testade även ett **felsvar**
- Vi skickade in delarna utifrån med **Dependency Injection**
- Vi jämförde **testramverken** och pratade om att hålla nyckeln utanför koden

---

## Härnäst

**Fredag 18 december (distans):** handledning för inlämningen.

**Måndag 21 december (online):** integrationstester och testpyramiden, så att delarna också får testas **tillsammans**.

**Onsdag 23 december:** tentan, 09 till 11.

**Läxan:** *Mocka Tomtens lista* (`laxa_mocka_tomtens_lista.md`). Börja med de gröna varven. Ingen deadline.

Vi ses! 🎅
