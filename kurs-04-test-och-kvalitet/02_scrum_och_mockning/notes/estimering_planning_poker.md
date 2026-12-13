# Estimering och planning poker: gissa tillsammans, bli klokare

> Den här texten hör ihop med föreläsningen *Estimering och planning poker* ([🃏 Estimering och planning poker](../lectures/13_estimering_planning_poker_marp.md)) och övningarna [🟢 Planning poker hos Tomten](../exercises/planning_poker_tomten.md) och [🟡 Vad är fel med sprinten?](../exercises/vad_ar_fel_med_sprinten.md).

Tomten har fem uppgifter på tavlan och en vecka på sig. Frågan är enkel: **hur mycket hinner vi?**

Och det är här det blir knepigt. Ingen vet exakt hur lång tid något tar. Inte du, inte jag, inte tomten. Alla som har sagt "det tar två timmar" och sedan suttit där en hel dag känner igen sig.

Den goda nyheten är att du inte behöver veta exakt. Du behöver bara en **rimlig uppfattning**, och ett sätt att jämföra uppgifter med varandra.

---

## Relativ estimering: jämför i stället för att mäta

**Estimering** betyder att uppskatta hur stort något är innan du gör det.

Tänk dig att du ska gissa vikten på tre paket. Är det lätt att säga "paket A väger exakt 3,2 kilo"? Nej. Men att säga "paket B är ungefär dubbelt så tungt som paket A" går bra. Du jämför.

Det är **relativ estimering**: du frågar inte *hur lång tid*, utan *hur stort är det här jämfört med det där?*

Människor är mycket bättre på att jämföra än på att gissa absoluta tal.

Exempel i verkstaden:

| Uppgift | Jämfört med |
|---|---|
| Slå in ett paket | Det minsta vi gör: vår referens |
| Måla en leksakssoldat | Ungefär tre gånger så stort |
| Bygga ett dockhus | Mycket större, kanske tjugo gånger |

---

## Story points: poäng, inte timmar

Storleken anges i **story points** (poäng). Det är ett tal som blandar tre saker: hur mycket arbete det är, hur krångligt det är, och hur osäkert det är.

> **Poäng är inte timmar.**

Det här är det viktigaste i hela texten, och det som flest missar. 5 poäng betyder inte "fem timmar" och inte "en dag". Det betyder "ungefär så här stort jämfört med de andra uppgifterna".

Varför inte bara använda timmar? För att en erfaren nisse bygger ett dockhus på tre timmar och en ny nisse på tio. Timmarna beror på **vem** som gör det. Storleken på uppgiften är samma. Poängen handlar om uppgiften, inte om personen.

### Fibonacci: skalan med luckor

De flesta team använder en skala som liknar **Fibonacci-talen**:

> 1, 2, 3, 5, 8, 13, 21 ...

(Varje tal är summan av de två före, med lite avrundning i toppen.)

Varför just den? För att **luckorna blir större ju större uppgiften är**. Skillnaden mellan 1 och 2 går att avgöra. Men är en stor uppgift 14 eller 15 poäng? Det vet ingen, och det spelar ingen roll. Skalan tvingar dig att välja 13 eller 21, och det är lagom träffsäkert. Du slipper låtsas veta mer än du vet.

| Poäng | Ungefär | Tomteexempel |
|---|---|---|
| 1 | Pytteliten, uppenbar | Fästa en namnlapp |
| 2 | Liten | Slå in ett paket |
| 3 | Medel | Måla en leksakssoldat |
| 5 | Lite krångligare | Laga en medare på släden |
| 8 | Stor | Bygga ett dockhus |
| 13 | Mycket stor | Bygga en hel tågbana |
| 21 | För stor | Dela upp den! |

Ett vanligt tips: är något **13 eller mer**, är storyn ofta för stor för en sprint. Då delar teamet upp den (kom ihåg **S** i INVEST).

---

## Planning poker: så går det till

**Planning poker** är en lek där hela teamet uppskattar tillsammans, utan att låta den mest högljudda bestämma. Du behöver en uppsättning kort med talen ovan (eller en app, eller fingrarna).

**Steg för steg:**

1. **Product Owner läser upp storyn** och förklarar vad som önskas.
2. **Teamet ställer frågor.** "Gäller det alla färger?" "Ska det finnas en ritning?"
3. **Alla väljer ett kort i hemlighet.** Ingen visar än.
4. **Alla visar sina kort samtidigt.**
5. **Är alla ungefär överens?** Skriv ner talet. Klart.
6. **Är ni långt ifrån varandra?** Den som valde *lägst* och den som valde *högst* förklarar varför. Alla andra lyssnar.
7. **Rösta igen.** Oftast närmar ni er varandra. Fortsätt tills ni är överens, eller välj ett tal i mitten.

Kortet läggs ner i hemlighet för att ingen ska hänga på den som pratar först. Annars blir det inte nisseteamets gissning, utan tomtens.

### Ett exempel

Storyn: *"Som barn vill jag ha ett paket med rätt namnlapp."*

Fyra nissar röstar: **2, 2, 3 och 13**.

Det är **13:an** som är intressant. Den som la den sa: "Namnlapparna skrivs för hand, och vi har tre sorters handstil på listan, det måste ritas om!" De andra hade inte tänkt på det. Nu vet alla mer. Efter diskussionen röstar de igen: **5, 5, 5, 8**. Ni väljer **5**.

Vad var det som hände här? Det viktigaste kom *inte* från talet 5. Det kom från att någon upptäckte ett dolt problem.

---

## Varför diskussionen är poängen

Det här är hemligheten med planning poker: **talet är nästan oviktigt, samtalet är det som räknas.**

När två personer har valt 3 och 13 har de **förstått uppgiften olika**. Det är en upptäckt som du helst gör *innan* ni börjar bygga, inte tre dagar in i sprinten.

Därför gäller:

- Hoppa inte över diskussionen om alla är överens "för snabbt". Fråga ändå om något har glömts.
- Skriv ner antaganden som kommer fram. De är guld.
- Den som är mest osäker ska få prata. Inte bli övertalad.

---

## Velocity: hur mycket hinner vi?

Efter en sprint räknar teamet ihop poängen på allt som blev **helt klart** (enligt Definition of Done). Det talet kallas **velocity** (hastighet).

| Sprint | Klara poäng |
|---|---|
| 1 | 18 |
| 2 | 22 |
| 3 | 20 |

Genomsnittet, ungefär **20 poäng**, är teamets velocity. I nästa Sprint Planning ser teamet: "Vi brukar hinna runt 20, så vi plockar uppgifter för ungefär 20."

Notera tre saker:

1. **Bara klara uppgifter räknas.** En halvfärdig uppgift ger noll poäng, inte hälften.
2. **Velocity är teamets verktyg för planering**, inte en måttstock att jämföra team med. Ett team som hinner 20 är inte sämre än ett som hinner 40. Poängen är olika skalor.
3. **Det tar några sprintar att få ett bra tal.** Första sprinten är en gissning.

---

## Vanliga fällor

| Fälla | Vad händer | Gör så här i stället |
|---|---|---|
| **Poäng blir timmar** | "3 poäng är väl en halv dag" | Jämför uppgifter med varandra, räkna inte om |
| **Ankring** | Första som talar styr alla andra | Visa korten samtidigt |
| **Chefen bestämmer** | Teamet gissar efter vad chefen vill höra | Estimeringen är teamets, inte chefens |
| **Pressa upp velocity** | "Ni måste hinna 30!" | Då blåser teamet upp poängen och inget blir bättre |
| **Allt blir 5** | Alla väljer mitten för att slippa diskutera | Be om den lägsta och högsta rösten |
| **Estimera något som inte är förstått** | Alla gissar blint | Ställ frågor först, eller gör en liten undersökning |
| **Glömma testningen** | Poängen räknar bara bygget | Tester ingår i Definition of Done, alltså i poängen |
| **Jämföra personer** | "Din poäng var högre än min" | Poäng tillhör teamet och uppgiften |

Den sista raden är värd att stanna vid: poäng säger aldrig något om hur duktig en person är.

## Sammanfattning på en minut

- **Relativ estimering:** jämför uppgifter med varandra.
- **Story points** är storlek, **inte timmar**.
- **Fibonacci** (1, 2, 3, 5, 8, 13 ...) har växande luckor som ärligt visar osäkerhet.
- **Planning poker:** välj i hemlighet, visa samtidigt, diskutera skillnaderna, rösta igen.
- **Diskussionen är poängen.**
- **Velocity** är summan av klara poäng per sprint, och används för att planera nästa.

## Prata om det

1. Varför är det klokt att alla visar sina kort samtidigt?
2. Fyra nissar röstar 3, 3, 3 och 21. Vad gör ni?
3. Varför blir "poäng är timmar" en fälla, även om det känns enklare?
4. Varför räknas bara helt klara uppgifter i velocity?
5. Hur påverkar Definition of Done (med tester) storleken på en uppgift?

## Läs mer

[Scrum Guide](https://scrumguides.org/scrum-guide.html)

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
