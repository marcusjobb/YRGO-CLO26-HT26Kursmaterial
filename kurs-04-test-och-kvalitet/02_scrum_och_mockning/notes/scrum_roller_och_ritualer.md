# Scrum: roller, ritualer och varför testning trivs där

> Den här texten hör ihop med föreläsningen *Scrum: roller och ritualer* ([🗂️ Scrum: roller och ritualer](../lectures/11_scrum_roller_och_ritualer_marp.md)) och övningarna [🟢 Diskussionsämnen: Scrum, stories, Gherkin och estimering](../exercises/diskussionsamnen_scrum.md), [🟢 Tomtens Scrum-rollspel: tre sprintar på papper](../exercises/tomtens_scrum_rollspel.md), [🟡 Vad är fel med sprinten?](../exercises/vad_ar_fel_med_sprinten.md) och [🟢 Läxa: Scrum i vardagen](../exercises/laxa_scrum_i_vardagen.md).

Det är den 1 december. Tomtens verkstad ska ha 4 000 paket klara till julafton, och i år har tomten bestämt sig för att göra det på ett nytt sätt. Förra året hade han en jättelång lista, en enda deadline och en nissehär som arbetade i varsin ände av verkstaden. På julaftons morgon visade det sig att alla hade byggt tågbanor och ingen hade byggt dockhus. Alla önskade sig dockhus.

Det här är problemet som **Scrum** löser: inte att man arbetar för lite, utan att man arbetar länge åt fel håll utan att någon märker det.

**Scrum** är ett sätt att arbeta i team där du levererar i små bitar, får reda på snabbt om du bygger rätt sak, och justerar innan det är för sent. Det är inte en teknik och inte en regelbok. Se det som verkstadens arbetsrutin.

Scrum hör till en större familj som kallas **agil** utveckling. *Agil* betyder ungefär "rörlig, snabb på foten". Tanken är att du hellre planerar lite, bygger lite och lär dig lite, om och om igen, än att planera allt först och hoppas att det blev rätt.

---

## Tre roller, ett lag

I Scrum finns tre roller. Ingen av dem är "chef över de andra".

| Roll | Svarar på frågan | Tomtens verkstad |
|---|---|---|
| **Product Owner** (produktägare) | *Vad* ska vi bygga, och i vilken ordning? | Tomtefar själv. Han vet vad barnen önskar sig. |
| **Scrum Master** | *Hur* arbetar vi, och vad står i vägen? | Pepparkaksnissen Kajsa som städar undan hinder och ser till att rutinerna följs. |
| **Utvecklingsteamet** | *Hur* bygger vi det? | Nissarna som snickrar, målar och testar. |

Tillsammans kallas de **Scrum-teamet**.

### Product Owner

Product Owner äger **listan över det som ska göras** och bestämmer vad som är viktigast. Hen pratar med dem som ska använda produkten (barnen, i vårt fall) och översätter önskemålen till uppgifter.

Vanligt fel: Product Owner säger *hur* uppgiften ska lösas. "Använd tre skruvar." Det hör inte hit. Hen säger *vad* och *varför*, nissarna väljer *hur*.

### Scrum Master

Scrum Master är **inte chef**. Hen är mer som en tränare eller en vaktmästare för arbetssättet. Uppdraget:

- hjälpa teamet att följa Scrum, och förklara varför
- röja hinder ("hammaren är slut", "ingen svarar på mejlet")
- se till att mötena blir av och inte drar över tiden
- skydda teamet mot att nya önskemål ramlar in mitt i arbetet

Vanligt fel: Scrum Master delar ut uppgifter och kollar vem som jobbar hårt. Nej. Teamet tar uppgifterna själva.

### Utvecklingsteamet

Det är de som bygger. Teamet är **självorganiserat**: de bestämmer själva hur de delar upp arbetet. Teamet har också alla färdigheter som behövs för att göra klart något, till exempel kod, design och **test**. Det betyder att testning inte är en sak som "någon annan gör efteråt". Den som bygger leksaken testar den också.

Ett lag är oftast 3 till 9 personer. Färre än tre blir sårbart, fler än nio blir svårt att samordna.

---

## Tre saker som finns i Scrum: artefakterna

En **artefakt** är något du kan peka på, en lista eller en färdig produkt. Scrum har tre.

### Product Backlog: den stora önskelistan

Hela listan över allt som kan behövas. Den ägs av Product Owner, och den är aldrig "färdig": nya önskemål kommer in, gamla stryks, ordningen ändras. Det viktigaste ligger överst.

Tomtens Product Backlog i december:

1. Bygg 500 dockhus
2. Bygg 800 tågbanor
3. Lappa den trasiga släden
4. Skriv ett tackkort till renarna
5. Starta en pepparkaksfabrik

### Sprint Backlog: veckans plan

Det teamet *åtagit sig* att göra under just den här sprinten. De plockar uppgifter från toppen av Product Backlog, delar upp dem i små delar och skriver ner det. Den hör till teamet, och teamet får ändra i den under sprinten.

### Increment: det som faktiskt blev klart

Ett **Increment** är summan av allt som är **klart** i slutet av sprinten och som går att använda. Inte "nästan". Inte "klart men ej testat". Ett halvbyggt dockhus är inget Increment. Ett dockhus som är byggt, målat och testat är det.

---

## Sprinten: ett varv i taget

En **sprint** är en tidsram, oftast 1 till 4 veckor, där teamet bygger ett Increment. Alla sprintar är lika långa. När en slutar börjar nästa direkt.

Tomten kör **veckolånga sprintar**, eftersom det är bråttom.

Under sprinten gäller att målet inte ändras, att kvaliteten inte sänks, och att Product Owner och teamet pratar när något oklart dyker upp. Det finns fem möten, kallade **ritualer** eller **events**:

```mermaid
flowchart LR
    A[Sprint Planning] --> B[Daily Scrum varje dag]
    B --> C[Sprint Review]
    C --> D[Retrospektiv]
    D --> A
```

| Ritual | När | Vad som händer | Tomtens verkstad |
|---|---|---|---|
| **Sprint Planning** | Första dagen | Teamet väljer vad som ryms i sprinten och sätter ett **sprintmål**. | "Den här veckan bygger vi dockhus, och målet är att tio stycken är testade och klara." |
| **Daily Scrum** | Varje dag, högst 15 minuter | Teamet synkar och planerar dagen. | Nissarna står vid kaffebordet och berättar vad som är på gång. |
| **Sprint Review** | Sista dagen | Teamet visar vad som blev klart, och får synpunkter. | Barn och tomte provar dockhusen. "Dörren går inte att stänga." |
| **Retrospektiv** | Efter review | Teamet pratar om *hur* de arbetade och väljer en sak att göra bättre. | "Vi blev avbrutna tre gånger av renarna. Nästa vecka hänger vi upp en skylt." |
| **Sprinten själv** | Hela tiden | Själva arbetet. | Snickra, måla, testa. |

### Daily Scrum

Alla får ordet, men inget annat. Tre frågor brukar hjälpa:

1. Vad gjorde jag igår som hjälpte mot sprintmålet?
2. Vad gör jag idag?
3. Står något i vägen? (En **blocker**.)

Vanligt missförstånd: mötet är en rapport *till chefen*. Nej. Det är en samordning *mellan nissarna*. Om du berättar något så berättar du det för kollegorna, så att de kan hjälpa dig.

### Sprint Review och retrospektiv är inte samma sak

Det här blandas ihop jämt.

- **Review** handlar om **produkten**: vad har vi byggt, och är det rätt?
- **Retrospektiv** handlar om **arbetssättet**: hur gick det för oss, och vad ändrar vi?

Review är för teamet *och* de som använder produkten. Retrospektivet är bara för teamet.

Ett bra retro-upplägg som passar nybörjare: tre rutor på tavlan. **Bra** (behåll), **Sämre** (ändra), **Prova** (nästa vecka testar vi det här). Välj en sak, inte tio.

---

## Definition of Done: när är något klart?

Det här är den viktigaste meningen i hela texten, och den som oftast glöms bort.

**Definition of Done** (förkortas DoD, "definition av klart") är en lista som teamet kommer överens om i förväg. Allt som ska räknas som klart måste uppfylla listan. Ingen "ja, nästan, det är bara testerna kvar".

Tomtens Definition of Done för ett dockhus:

- [ ] Byggt enligt ritning
- [ ] Målat, och färgen har torkat
- [ ] Testat: dörren går att öppna och stänga, inga vassa kanter
- [ ] Granskat av en annan nisse
- [ ] Förpackat

Och för en mjukvaruuppgift ser den ofta ut så här:

- [ ] Koden är skriven och bygger utan fel
- [ ] **Enhetstesterna är skrivna och gröna**
- [ ] Koden är granskad av någon annan i teamet
- [ ] Inga gamla tester har gått sönder
- [ ] Uppgiftens acceptanskriterier är uppfyllda

Titta på den andra raden. Det är här det blir intressant för oss.

---

## Varför Scrum är bra för testning

Förr var testning ett steg i slutet: först byggde alla i flera månader, sedan fick några personer testa allt på en gång, och hittade hundratals fel som var dyra att laga. Det är som att provsmaka kladdkakan när den redan är bakad, glasyren på, och gästerna ringer på dörren.

I Scrum är det annorlunda, och orsakerna går att räkna upp:

| Scrum-delen | Vad den gör för testningen |
|---|---|
| **Definition of Done** innehåller tester | Inget är klart utan tester. Testning kan inte "tas sen". |
| **Korta sprintar** | Fel hittas efter några dagar, inte efter flera månader. |
| **Teamet har testkompetens** | Den som bygger testar. Inga murar mellan "bygga" och "kolla". |
| **Sprint Review** | Du visar något som *fungerar*, inte en powerpoint. |
| **Retrospektiv** | Faller samma sorts fel igen? Då ändrar ni arbetssättet. |

Det här är också varför du lär dig **TDD** (testdriven utveckling, röd-grön-blå från vecka 50). TDD och Scrum passar ihop: du skriver testet först, och när det är grönt vet du att uppgiften uppfyller sitt krav, vilket är precis det Definition of Done frågar efter.

Nu har vi pratat om vem som gör vad. Nästa steg är att beskriva *vad* som ska byggas på ett sätt som går att testa. Det handlar nästa text om ([User stories, use cases och Gherkin: från önskan till test](user_stories_use_cases_gherkin.md)).

---

## Vanliga missförstånd

| Missförstånd | Rätt |
|---|---|
| "Scrum Master är projektledare." | Hen är coach för arbetssättet. Teamet leder sig själva. |
| "Product Owner bestämmer hur det ska byggas." | Hen bestämmer *vad* och i vilken ordning. |
| "Daily är ett statusmöte för chefen." | Det är teamets egen samordning. |
| "Review och retrospektiv är samma möte." | Review: produkten. Retro: arbetssättet. |
| "Vi är klara när koden är skriven." | Klart är det som uppfyller Definition of Done, inklusive tester. |
| "Vi kan lägga till nya saker mitt i sprinten." | Sprintmålet står fast. Nytt hamnar i Product Backlog till nästa gång. |
| "Scrum betyder att vi slipper planera." | Du planerar *oftare* och i mindre bitar. |
| "Scrum är en förkortning." | Nej. Ordet kommer från rugby, där laget håller ihop i en klunga. |

---

## Sammanfattning på en minut

- **Tre roller:** Product Owner (vad), Scrum Master (hur vi arbetar), utvecklingsteamet (bygger och testar).
- **Tre artefakter:** Product Backlog (hela listan), Sprint Backlog (veckans plan), Increment (det som är klart).
- **Fem ritualer:** sprint, planning, daily, review, retrospektiv.
- **Definition of Done** är teamets överenskomna lista över vad "klart" betyder, och där står *tester*.

## Prata om det

1. Tänk på ett grupparbete du gjort. Vilken roll saknades, och vad hände då?
2. Varför är det klokt att Scrum Master *inte* är chef över teamet?
3. Vad skulle hända med tomtens verkstad om Definition of Done saknades?
4. Vad är skillnaden på vad ni pratar om på en review och på ett retrospektiv?
5. Skriv tre rader du själv vill ha i en Definition of Done för en liten programmeringsuppgift.

## Läs mer

[Scrum Guide (den officiella, på svenska finns den också)](https://scrumguides.org/scrum-guide.html)

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
