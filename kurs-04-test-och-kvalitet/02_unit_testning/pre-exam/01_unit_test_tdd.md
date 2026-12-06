# Övningsfrågor: vecka 50, unit tests och TDD

Tolv frågor på det vi gör i vecka 50: unit test, AAA, `[Fact]`, gränsfall, rött och grönt, och TDD. Fundera först, klicka sedan på **Visa svar och förklaring**. Inget betyg, bara träning inför tentan 23 dec. 🎅

Fel svar är också bra: förklaringarna visar varför de andra alternativen lockar.

---

## Fråga 1 — Edge case

Metoden `Shout(int times)` ska ropa "Ho" så många gånger som talet säger, men kräva minst 1. Vilket test är ett gränsfall?

A) Att ge 5 och kontrollera att det blir fem stycken Ho i rad

B) Att ge 0, som ligger precis vid gränsen för vad som är tillåtet

C) Att ge tomtens skostorlek som tal och hoppas på det bästa 👞

D) Att ge 3 och kontrollera att det blir tre stycken Ho i rad


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: B**

**A)** Samma sak som 3: ett vanligt fall. Det tillför inget som 3 inte redan visat.

**B)** Rätt. Ett gränsfall ligger där regeln slår på. 0 är första talet som ska avvisas.

**C)** Ha ha, nej. Ett gränsfall väljs med avsikt, där koden byter beteende.

**D)** Det är ett vanligt fall mitt i det tillåtna. Det visar att metoden fungerar, men inte var den kan gå sönder.

</details>

---

## Fråga 2 — Röd, grön, blå

Alla tester är gröna. Vad gör du i den blå fasen?

A) Målar testfönstret blått för att det är lugnare för ögonen 🎨

B) Skriver ett nytt test som medvetet ska misslyckas

C) Lägger till en ny funktion som kunden precis önskat sig

D) Städar koden utan att ändra vad den gör, med testerna som skydd


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: D**

**A)** Ha ha, nej. Blått är namnet på fasen, inte ett färgtema.

**B)** Det är den röda fasen. Den blå fasen kommer när allt redan är grönt.

**C)** Ny funktion börjar med ett nytt rött test. Blå fasen förändrar inte vad koden gör.

**D)** Rätt. Blå fasen är refaktorering. Gröna tester visar direkt om du råkade förstöra något.

</details>

---

## Fråga 3 — Refaktorera

Du döper om variabler och delar upp en lång metod. Alla tester är fortfarande gröna. Vad har du gjort?

A) Refaktorerat: koden är bättre men gör samma sak som förut

B) Packat in koden i julpapper så att den ser festlig ut 🎁

C) Skrivit ett nytt test, eftersom filen har ändrats

D) Lagt till en ny funktion, eftersom koden ser annorlunda ut


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: A**

**A)** Rätt. Refaktorering ändrar hur koden ser ut, inte vad den gör. Testerna visar att beteendet är oförändrat.

**B)** Ha ha, nej. Refaktorering handlar om läsbarhet och struktur, inte om paketering.

**C)** Ett test skrivs för ett nytt beteende. Här är beteendet detsamma, så de gamla testerna räcker.

**D)** En ny funktion ändrar vad koden gör. Det är motsatsen till refaktorering.

</details>

---

## Fråga 4 — AAA

I ett test står raden `var days = ChristmasCalendar.DaysUntilChristmasEve(today);`. Vilket AAA-steg är den?

A) Arrange, eftersom här skapas värden som testet behöver

B) Assert, eftersom här sparas svaret som ska kontrolleras

C) Act, eftersom här körs just den kod som ska testas

D) Annoy, eftersom här retas man lite med servern 😈


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: C**

**A)** Arrange är förberedelsen, till exempel att skapa `today`. Här anropas redan metoden.

**B)** Assert är jämförelsen med det förväntade svaret, till exempel `Assert.Equal`. Att spara svaret är inte det.

**C)** Rätt. Act är steget där metoden anropas. Att resultatet sparas i en variabel hör till samma steg.

**D)** Ha ha, nej. Det finns inget steg som heter Annoy, bara Arrange, Act och Assert.

</details>

---

## Fråga 5 — Testet måste kunna fallera

Ett test lyder `Assert.Equal(Cost(2), Cost(2))`. Vad är problemet?

A) Det är för långsamt eftersom metoden körs två gånger

B) Det jämför metoden med sig själv, så det kan aldrig bli rött

C) Siffran 2 är ett otursamt tal att testa mitt i december 🎅

D) `Assert.Equal` kan inte ta emot anrop av en metod


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: B**

**A)** Hastigheten är inte problemet. Det är att båda sidorna alltid blir samma värde.

**B)** Rätt. Ett test som alltid är grönt bevisar ingenting. Skriv det förväntade svaret som ett eget tal.

**C)** Ha ha, nej. Vilket tal du väljer spelar ingen roll för det här problemet.

**D)** Det går bra att skicka in resultatet av ett anrop. Problemet är vad som jämförs med vad.

</details>

---

## Fråga 6 — Tre exempel är inte ett bevis

En metod klarar alla tre testerna du skrivit. Varför är det ändå inte ett bevis för att metoden är rätt?

A) Fler än tre tester gör att sviten blir för långsam för att vara användbar

B) Tre exempel räcker alltid för att bevisa att en metod är rätt

C) Trianglar är de enda former som får testas med tre exempel 🔺

D) En fel metod kan klara just de tre exemplen och ändå ha fel för andra värden


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: D**

**A)** Fler tester är inte problemet. Små unit tests körs på några millisekunder.

**B)** Nej, tre exempel kan missa fel som bara visar sig för andra värden.

**C)** Ha ha, nej. Hur många exempel som behövs beror på metoden, inte på formen.

**D)** Rätt. Därför väljer man exempel med omsorg, särskilt gränsfall, och prövar om testerna kan upptäcka fel.

</details>

---

## Fråga 7 — [Fact]

En metod i testklassen saknar `[Fact]` ovanför sig. Vad händer när du kör alla tester?

A) Metoden körs ändå, men testfönstret visar en gul varning

B) xUnit hoppar över metoden, så den körs aldrig som ett test

C) Metoden åker på semester till Mallorca och kommer tillbaka 🌴

D) Projektet går inte att bygga förrän etiketten läggs till


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: B**

**A)** xUnit varnar inte. Metoden räknas inte som ett test och syns därför inte alls.

**B)** Rätt. `[Fact]` är etiketten som säger att något är ett test. Utan den ser xUnit bara en vanlig metod.

**C)** Ha ha, nej. Metoden ligger kvar i filen, den körs bara inte.

**D)** Koden bygger fint. Det är först när du kör som du märker att testet saknas.

</details>

---

## Fråga 8 — Unit test

Vad är det ett unit test kollar?

A) Hela programmet från start till slut, som en användare

B) Att alla filer i projektet går att bygga utan fel

C) Om tomten har vaknat i tid för att dela ut paketen 🎅

D) En liten bit kod, till exempel en enda metod, för sig själv


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: D**

**A)** Det är ett end-to-end-test. Ett unit test kollar bara en liten bit i taget.

**B)** Det är bygget, inte ett test. Ett unit test kör koden och kontrollerar ett resultat.

**C)** Ha ha, nej. Det är ingen teknisk beskrivning av ett unit test.

**D)** Rätt. Ett unit test ställer en liten fråga till en liten bit kod, och svaret är grönt eller rött.

</details>

---

## Fråga 9 — Röd, grön, blå

Du skriver ett nytt test för en metod som inte är klar. Testet blir rött. Vad betyder det oftast i TDD?

A) Testet beskriver något som koden ännu inte klarar av

B) Julgranen står för nära elementet och måste flyttas 🎄

C) Koden är färdig och kan skickas till kunden direkt

D) Datorn är trasig och testet bör raderas innan man fortsätter


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: A**

**A)** Rätt. Rött är ett tips om vad som ska lagas, och det är precis hur TDD ska börja.

**B)** Ha ha, nej. Färgen kommer från testverktyget, inte från granen.

**C)** Det är grönt som visar att koden klarar testet. Rött betyder motsatsen.

**D)** Rött är inte ett fel hos datorn. Det är en del av arbetssättet.

</details>

---

## Fråga 10 — Exception

Varför är ett tydligt `ArgumentOutOfRangeException` bättre än att metoden bara kraschar på fel indata?

A) Testet blir då grönt oavsett vilken indata som skickas in

B) Felmeddelandet blir snyggare i terminalen, med glitter ✨

C) Felet säger vad som var fel och var, så det går att rätta

D) Programmet kan då fortsätta köra som om inget hade hänt


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: C**

**A)** Ett test blir grönt när det förväntade händer. Om undantaget är det förväntade kontrolleras det med `Assert.Throws`.

**B)** Ha ha, nej. Det handlar om att kunna förstå och rätta felet, inte om utseendet.

**C)** Rätt. Ett tydligt fel är ett tips om vad som ska lagas. En krasch längre fram säger inte var problemet började.

**D)** Tvärtom. Ett undantag stoppar det som är fel, så att dåligt data inte sprids vidare.

</details>

---

## Fråga 11 — Rött av rätt skäl

Ett nytt test blir rött för att det kraschar med `NullReferenceException` i testkoden. Är det ett bra rött test?

A) Nej, ett bra rött säger att svaret blev fel, inte att något kraschade

B) Ja, en krasch syns tydligare än ett fel svar och är bättre

C) Bara om färgen är riktigt röd och inte lite grann rosa 🌸

D) Ja, allt rött är lika bra, för det visar ju att något är fel


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: A**

**A)** Rätt. Testet ska vara rött av rätt skäl: "förväntade 950, fick 1350" visar att det mäter rätt sak.

**B)** Tvärtom. Ett fel svar visar exakt vad som är fel. En krasch gömmer det.

**C)** Ha ha, nej. Det handlar om varför testet blev rött, inte hur det ser ut.

**D)** Nej. En krasch i testet visar bara att testet är trasigt, inte att koden saknar något.

</details>

---

## Fråga 12 — TDD

Vad är det som skiljer TDD från att skriva testerna efter att koden redan finns?

A) Du slipper köra testerna eftersom koden är så enkel

B) Du skriver all kod först och bevisar sedan att den fungerar

C) Du måste bestämma vad som är rätt svar innan du skrivit koden

D) Du får bara skriva tester under julafton, för det ger tur 🎁


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: C**

**A)** I TDD körs testerna hela tiden: rött, grönt, blått.

**B)** Det är att testa i efterhand, alltså motsatsen till TDD.

**C)** Rätt. När testet kommer först kan koden inte själv avgöra vad rätt är, och du tänker igenom beteendet i förväg.

**D)** Ha ha, nej. Tur har inget med TDD att göra.

</details>

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
