# 🟢 Planning poker hos Tomten

Det är dags för sprintplanering i verkstaden. Tomten har en lång lista med stories och frågar: *"Hur stora är de här? Hur mycket hinner ni?"* Alla nissar tittar ner i golvet. Ingen vill säga ett tal först, för då sätter sig alla andra på samma tal. Då dyker Scrum Masters trick upp: **alla lägger sitt kort samtidigt**. 🃏

Det här passet handlar om att **estimera tillsammans**, utan att gissa timmar, och utan att någon blir styrd av den som pratar först.

Bakgrund: [Estimering och planning poker: gissa tillsammans, bli klokare](../notes/estimering_planning_poker.md) och [🃏 Estimering och planning poker](../lectures/13_estimering_planning_poker_marp.md).

---

## Mål

- Du har provat planning poker med riktiga kort.
- Du kan förklara varför 1:an och 13:an skiljer sig, och vad de betyder.
- Du kan välja en **referensstory** och mäta mot den.
- Du kan räkna ut en enkel **velocity**.
- Du kan stå emot en "det borde ta en dag, eller hur?".

**Tid:** 50 till 60 minuter. Grupper om 3 till 5.

---

## Kortleken

Klipp ut åtta kort per person (eller rita själv på papper):

```
+-------+  +-------+  +-------+  +-------+
|       |  |       |  |       |  |       |
|   1   |  |   2   |  |   3   |  |   5   |
|       |  |       |  |       |  |       |
+-------+  +-------+  +-------+  +-------+

+-------+  +-------+  +-------+  +-------+
|       |  |       |  |       |  |       |
|   8   |  |  13   |  |   ?   |  |  ☕   |
|       |  |       |  |       |  |       |
+-------+  +-------+  +-------+  +-------+
```

- **1, 2, 3, 5, 8, 13**: storlek i *poäng*, inte timmar. Poäng är **relativa**.
- **?**: "Jag förstår inte storyn" eller "Jag vet för lite".
- **☕**: "Jag behöver en paus."

Siffrorna ökar ungefär som Fibonacci. Varför? Skillnaden mellan 8 och 9 spelar ingen roll, men mellan 8 och 13 spelar den det. Ju större något är, desto mer osäker är gissningen, och kortleken visar det.

---

## Så kör man planning poker

1. **Läs storyn.** Tomten (eller Product Owner) läser högt och svarar på frågor.
2. **Tänk själv.** Välj ett kort. Visa det inte.
3. **Visa samtidigt.** På tre: alla vänder sina kort.
4. **Är alla lika?** Då är det estimatet. Klart!
5. **Skiljer sig något?** Den som har lägst och den som har högst **förklarar sina tankar** (en minut var). Ingen får skuldbeläggas.
6. **Rösta om.** Oftast landar ni nära varandra andra gången.

Max **tre omgångar** per story. Landar ni inte då: spara storyn till senare, eller dela upp den.

---

## 🟢 Övning 1: Referensstory

Innan ni estimerar något måste ni ha ett **ankare**. Alla estimat är *relativa*, så ni behöver något att mäta mot.

Gör så här:

1. Välj den **minsta** story i listan nedan som alla tycker är lätt. Ge den **2 poäng** (eller 1, bestäm tillsammans).
2. Skriv upp den på tavlan som **referensstory**.
3. Mät allt annat mot den: *"Är den här dubbelt så stor? Fyra gånger?"*

Här är åtta stories som Tomtens team har på sin lista:

```
1.  Som barn vill jag skriva ett brev till Tomten.
2.  Som Tomten vill jag se en lista över alla brev.
3.  Som nisse vill jag markera ett brev som läst.
4.  Som Tomten vill jag söka på ett barns namn.
5.  Som renskötare vill jag att systemet räknar ut totalvikten.
6.  Som Tomten vill jag att dubbletter hittas automatiskt.
7.  Som Tomten vill jag få en inköpslista skapad av alla önskemål.
8.  Som barn vill jag kunna ändra mitt brev efter att jag skickat det.
```

<details>
<summary>Tips</summary>

- Referensstorys brukar vara sådana som *alla* i teamet känner igen och har gjort liknande förut.
- Det spelar ingen roll om ni väljer 1, 2 eller 3. Bara ni håller fast vid det.
- Ett bra ankare har inga stora osäkerheter.

</details>

<details>
<summary>Lösningsförslag</summary>

Många grupper väljer story 3 ("markera ett brev som läst") som referens, eftersom det är lätt, litet och välkänt. Ge den 2 poäng.

Det är *helt okej* om er grupp väljer något annat. Det viktigaste är att alla är överens, och att alla förstår *varför*.

</details>

---

## 🟢 Övning 2: Estimera åtta stories

Gå igenom storylistan ovan, en i taget, med riktiga kort. Använd processen i "Så kör man planning poker". Skriv resultatet i tabellen:

```
Nr | Story (kort)              | Första kortvisning | Slutligt estimat
---|---------------------------|--------------------|-----------------
1  | Skriva brev               |                    |
2  | Lista brev                |                    |
3  | Markera läst (referens)   |                    |
4  | Söka namn                 |                    |
5  | Räkna vikt                |                    |
6  | Hitta dubbletter          |                    |
7  | Inköpslista               |                    |
8  | Ändra efter skickat       |                    |
```

Anteckna också: **vilka stories skiljde sig mest** i första kortvisningen? Det är ofta där det intressantaste samtalet finns.

<details>
<summary>Tips</summary>

- Hamnar ni på 13 eller `?`, fråga: *"Går det att dela upp?"*
- Stäm av mot referensstoryn hela tiden: *"Är den här större eller mindre än 'markera som läst'?"*

</details>

<details>
<summary>Lösningsförslag</summary>

Ett möjligt utfall (era egna blir annorlunda, och det är helt okej):

| Nr | Story | Estimat |
|---|---|---|
| 1 | Skriva brev | 3 |
| 2 | Lista brev | 2 |
| 3 | Markera läst | 2 (referens) |
| 4 | Söka namn | 3 |
| 5 | Räkna vikt | 3 |
| 6 | Hitta dubbletter | 8 |
| 7 | Inköpslista | 8 |
| 8 | Ändra efter skickat | 5 |

Dubbletter och inköpslista hamnar ofta högt, eftersom det finns många frågor ("vad är en dubblett?", "hur grupperas önskemål?"). Det är ett tecken på att de behöver delas upp, eller att Tomten måste svara på frågor.

</details>

---

## 🟢 Övning 3: Varför skiljer sig 1:an och 13:an?

Diskussionsövning. Format: **tänk själv 1 minut, prata två och två 3 minuter, dela i klassen.**

Fråga: *"Titta på er story med lägst estimat och er story med högst. Vad är det som gör att de skiljer sig? Är det mängden arbete, osäkerheten, eller att fler måste vara med?"*

Skriv en mening om vad en **13:a** egentligen betyder för teamet.

<details>
<summary>Lösningsförslag</summary>

En liten story är oftast liten för att den är **känd, tydlig och isolerad**. En stor är stor för att den har **mycket arbete, mycket osäkerhet, eller många beroenden**.

**Det här brukar komma upp:**
- *"13 betyder att det tar 13 timmar eller dagar?"* Nej, poäng är inte timmar. 13 betyder "stor och osäker, kanske för stor för en sprint".
- *"Måste vi dela upp alla 13:or?"* Oftast ja. En 13:a är ofta ett tecken på att storyn är för stor, men det är teamets beslut.
- *"Är 8 alltid fyra gånger 2?"* Inte exakt. Poäng är relativa och grova. Det är inte matte, det är en känsla delad av ett team.

En 13:a säger: *"Vi förstår inte det här tillräckligt bra än. Prata mer eller dela upp."*

</details>

---

## 🟢 Övning 4: Räkna ut velocity

**Velocity** är hur många poäng teamet *faktiskt* blev klara med i en sprint. Inte vad de planerade, utan vad som blev **Done**.

Tomtens team har kört tre sprintar:

```
Sprint 1: planerade 20 poäng. Klara: 12.
Sprint 2: planerade 16 poäng. Klara: 14.
Sprint 3: planerade 15 poäng. Klara: 15.
```

Fyll i:

1. Vad är velocity för varje sprint?
2. Vad är **genomsnittet**?
3. Hur många poäng bör teamet planera i sprint 4?
4. Tomtens önskelista har 60 poäng kvar. Hur många sprintar tar det ungefär?

<details>
<summary>Tips</summary>

- Velocity är det som blev **klart**, inte det man planerade.
- Genomsnittet = summan delat med antal sprintar.
- Planera *ungefär* så mycket som genomsnittet. Det är en gissning, inte ett löfte.

</details>

<details>
<summary>Lösningsförslag</summary>

1. Sprint 1: 12, sprint 2: 14, sprint 3: 15.
2. (12 + 14 + 15) / 3 = 41 / 3 ≈ **13,7 poäng**.
3. Ungefär **14 poäng**. Troligen planerar man lite försiktigt, 13 eller 14.
4. 60 / 13,7 ≈ 4,4, alltså **ungefär 4 till 5 sprintar**.

Märk hur teamet blev mer träffsäkert. I sprint 1 planerade de 20 och klarade 12. I sprint 3 planerade de 15 och klarade 15. Det är ett tecken på att teamet *lär sig sin egen takt*. Det är precis vad velocity är bra för.

**Det här brukar komma upp:** *"Kan vi jämföra velocity mellan två team?"* Nej, det går inte. Poängen är relativa, och varje team har sin egen skala. En 5:a hos nissarna är kanske en 3:a hos renarna.

</details>

---

## 🟢 Övning 5: Estimerings-fällan

Tomten kommer in i rummet. Han ser hur ni håller på med korten och säger glatt:

> *"Åh, det där med brevlistan? Det borde ta en dag, eller hur? Det är ju bara en lista!"*

Vad händer nu? Det är dags att känna igen **fällan**.

Svara på följande, helst två och två:

1. Vad är det som sker här? (Pröva att kalla det vid namn.)
2. Vad kan hända om teamet bara nickar?
3. Vad kan teamet säga i stället, vänligt men tydligt? Skriv **tre alternativ**.
4. Vad är det *Tomten egentligen* vill veta?

<details>
<summary>Tips</summary>

Det här kallas **ankring**: den första siffran som sägs fastnar i huvudet och styr alla andra. Planning poker finns delvis för att undvika just det.

</details>

<details>
<summary>Lösningsförslag</summary>

1. **Ankring.** Tomten har redan sagt en siffra ("en dag"), och den påverkar alla.
2. Teamet lovar något de inte har estimerat. Det blir ett *tryck* på dem. När det inte håller blir alla besvikna, och ingen vet varför.
3. Några vänliga svar:
   - *"Vi ska poängsätta det tillsammans. Kan du berätta vad du tänker dig att den ska göra?"*
   - *"En dag kan funka om vi bara gör en enkel lista. Men om vi också vill ha sökning och sortering är det mer. Vad är viktigast för dig?"*
   - *"Vi vet ännu inte. Vi tar det med kortleken, och sedan berättar vi."*
4. Tomten vill nog veta **när det blir klart**, eller **om det är värt jobbet**. Det är bra frågor, och de kan besvaras utan att teamet lovar en siffra i förväg.

**Det här brukar komma upp:**
- *"Men om chefen är chef?"* Det är hens roll att prioritera. Det är teamets roll att estimera. Båda är viktiga och ska hållas isär.
- *"Kan man skämta bort det?"* Ibland. Men en sanning med ett leende funkar bättre: *"Haha, det vore trevligt! Låt oss ta kortleken ändå."*

</details>

---

## 🟡 Övning 6: Estimera sprinten från början till slut

Ta de åtta stories från Övning 2 och sätt ihop en **sprint på 14 poäng** (Tomtens genomsnitt från Övning 4). Du får inte överskrida. Vilka plockar du, och i vilken ordning? Motivera första valet i en mening.

Tänk på:
- Product Owner (Tomten) vill ha det mest värdefulla först.
- Vissa stories hänger ihop (du kan inte söka brev som inte finns).

<details>
<summary>Lösningsförslag</summary>

Med estimaten från Övning 2 (era egna kan skilja sig):

| Story | Poäng | Total |
|---|---|---|
| 1. Skriva brev | 3 | 3 |
| 2. Lista brev | 2 | 5 |
| 3. Markera läst | 2 | 7 |
| 4. Söka namn | 3 | 10 |
| 5. Räkna vikt | 3 | 13 |

Totalt **13 poäng**, under 14. Dubbletter, inköpslista och ändra-efter-skickat får vänta till nästa sprint.

Varför i den ordningen? *"Man måste kunna skriva brev innan man kan läsa dem."* Det är ett beroende. Brevlistan, läst-markering och sökning bygger på att breven finns.

**Det här brukar komma upp:** *"Kan vi inte ta en 8:a i stället för tre små?"* Ja, men då riskerar sprinten att inte bli klar. Många små är ofta mindre risk än en stor.

</details>

---

## 🔴 Övning 7: När estimatet var fel

Tomtens team estimerade "Hitta dubbletter" till 8 poäng. Efter två dagar märker de att det är minst 20. Vad gör de? Diskutera:

1. Ska man ändra estimatet?
2. Ska man ändra planen?
3. Vad lär man sig, och hur kommer det in i nästa Planning?

Skriv ett kort svar (3 till 5 rader) som teamet kunde ha skrivit på sin retro.

<details>
<summary>Lösningsförslag</summary>

Ett möjligt svar:

*"Vi estimerade dubbletter till 8, men det blev 20. Vi hade inte pratat med Tomten om vad som räknas som en dubblett. Nästa gång: om något har många frågor, kör en 'spike' (en liten undersökning) innan vi estimerar. Och vi kan dela upp storyn i 'hitta exakta dubbletter' och 'hitta liknande'."*

Poängen är att estimat är **gissningar**, och gissningar blir bättre av att man tittar tillbaka. Man ändrar inte i efterhand för att vinna något, man lär sig inför nästa gång.

**Det här brukar komma upp:** *"Ska man skämmas när man missar?"* Nej. Ett team som aldrig missar är antingen väldigt vant eller väldigt försiktigt. Det är *skillnaden* mellan estimat och verklighet som lär oss.

</details>

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
