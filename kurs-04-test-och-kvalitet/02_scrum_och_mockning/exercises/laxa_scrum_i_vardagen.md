# 🟢 Läxa: Scrum i vardagen

I dag har vi provat Scrum med papper och pepparkakor. Nu är det dags att se att det inte bara är något som finns i verkstaden hos Tomten. Scrum finns **överallt**, ofta utan att någon kallar det så: i köket, i städningen, på resan. Det här är din chans att upptäcka det.

Det här är en **läxa**. Du gör den själv, när du har tid mellan lektionerna (tisdag eller torsdag funkar bra). Det finns **ingen deadline**. Gör de **gröna** övningarna först, de är det viktigaste. Gult och rött är extra om du vill ha mer. 🎅

Du behöver ingen dator för det mesta. Papper och en kopp kaffe räcker.

Bakgrund om du vill kika: [Scrum: roller, ritualer och varför testning trivs där](../notes/scrum_roller_och_ritualer.md), [User stories, use cases och Gherkin: från önskan till test](../notes/user_stories_use_cases_gherkin.md) och [Estimering och planning poker: gissa tillsammans, bli klokare](../notes/estimering_planning_poker.md). Föreläsningarna finns i [🗂️ Scrum: roller och ritualer](../lectures/11_scrum_roller_och_ritualer_marp.md), [📝 User stories, use cases och Gherkin](../lectures/12_user_stories_use_cases_gherkin_marp.md) och [🃏 Estimering och planning poker](../lectures/13_estimering_planning_poker_marp.md).

---

## Mål

- Du kan skriva user stories med acceptanskriterier för din egen idé.
- Du ser Scrum-roller och ritualer i något helt vardagligt.
- Du har skrivit ett Gherkin-scenario för något du själv byggt.
- Du har gjort en egen retro.

**Tid:** 20 till 30 minuter per grön övning. Gör en i taget, ta en paus mellan.

---

## 🟢 Övning 1: Fem user stories till din egen appidé

Tänk på en app du skulle vilja ha. Den får vara liten, till exempel:

- en app som kommer ihåg när du ska vattna blommorna
- en app som håller koll på vad som finns i kylen
- en app som planerar träning
- en app för en bokklubb

Skriv **fem user stories** i formen *Som ... vill jag ... så att ...*. Till varje story: **två acceptanskriterier** som visar när den är klar.

```
Story 1:
Som <roll> vill jag <göra något> så att <nytta>.
Acceptanskriterier:
- ...
- ...
```

<details>
<summary>Tips</summary>

- Börja med att skriva **vem** som använder appen. Kanske finns det fler än en roll.
- Skriv *nyttan* ordentligt. "Så att jag kan använda appen" säger ingenting.
- Acceptanskriterier ska gå att svara ja eller nej på.
- Tänk på gränsfall: vad händer om listan är tom?

</details>

<details>
<summary>Lösningsförslag</summary>

Ett exempel på en vattna-blommor-app:

```
Story 1:
Som blomvän vill jag lägga till en växt med ett namn
så att appen kan påminna mig om just den.
Acceptanskriterier:
- När jag lägger till en växt med namn visas den i listan.
- Om jag försöker lägga till en växt utan namn får jag ett felmeddelande.

Story 2:
Som blomvän vill jag ange hur ofta en växt ska vattnas
så att jag får en påminnelse i rätt tid.
Acceptanskriterier:
- Jag kan välja antal dagar mellan 1 och 60.
- Anger jag 0 eller ett negativt tal avvisas det.

Story 3:
Som blomvän vill jag markera att jag vattnat
så att nästa påminnelse räknas från idag.
Acceptanskriterier:
- Efter markeringen visas "Nästa vattning: [datum]".
- Jag kan ångra markeringen inom en minut.
```

Dina egna blir annorlunda, och det är poängen. Kolla att du har *roll*, *önskan* och *nytta* i varje story.

</details>

---

## 🟢 Övning 2: Hitta Scrum i vardagen

Välj **en** vardagssituation där flera personer jobbar mot ett gemensamt mål. Förslag:

- en familjemiddag (flera rätter, flera personer)
- att städa hemma inför besök
- planera en resa
- ett flyttlass

Beskriv med dina egna ord, i fem till tio meningar:

1. **Vem är Product Owner?** (Vem bestämmer vad som är viktigast?)
2. **Vem är Scrum Master?** (Vem hjälper till att få saker att flyta?)
3. **Vem är teamet?**
4. **Hur ser sprinten ut?** (Hur lång tid? Vad är målet?)
5. **Finns det något som liknar en daily, en review eller en retro?**

<details>
<summary>Tips</summary>

- Ingen behöver heta något av det i verkligheten. Du letar efter **funktionerna**, inte titlarna.
- Om ingen alls är Product Owner, vad händer då? Det är intressant.
- Fundera: vad är "Done" i din situation? När är middagen *klar*?

</details>

<details>
<summary>Lösningsförslag</summary>

Ett exempel, familjemiddag:

*"Min moster är Product Owner. Hon bestämmer menyn och vad som är viktigast (att efterrätten blir klar). Min bror är Scrum Master. Han ser till att vi inte alla står i vägen vid spisen och påminner om tiden. Vi andra är teamet. Sprinten är två timmar innan gästerna kommer. Vi har en liten 'daily' när vi står i köket klockan fem och säger 'vad gör du, vad gör jag, vad saknas?'. Efteråt, när alla ätit, pratar vi om vad som gick bra (sås) och sämre (vi glömde gräddfilen). Det är vår retro."*

Din situation blir något helt eget.

</details>

---

## 🟢 Övning 3: Ett Gherkin-scenario ur ett tidigare projekt

Tänk på ett projekt du gjort tidigare, i skolan eller på fritiden. Det kan vara Hotel Grandioso, en konsolapp, ett spel, eller något annat. Välj **en funktion** i det.

Skriv **ett Gherkin-scenario** (Given, When, Then) för den. Skriv sedan ett **andra scenario** för ett gränsfall: tom lista, noll, null eller något som saknas.

```gherkin
Scenario: ...
  Given ...
  When ...
  Then ...

Scenario: ... (gränsfall)
  Given ...
  When ...
  Then ...
```

<details>
<summary>Tips</summary>

- Ett scenario ska testa **en sak**.
- Given är *läget innan*, inte en handling.
- Then ska gå att kontrollera. "Det funkar" duger inte.
- Tänk på det du gjorde förra veckan: tom, null, noll, gräns.

</details>

<details>
<summary>Lösningsförslag</summary>

Ett exempel från ett bokningssystem:

```gherkin
Scenario: Boka ett ledigt rum
  Given rum 12 är ledigt 24 till 26 december
  When gästen bokar rum 12 för de datumen
  Then bekräftas bokningen
  And rum 12 visas som upptaget de datumen

Scenario: Försök boka ett redan upptaget rum
  Given rum 12 är bokat 24 till 26 december
  When en annan gäst försöker boka rum 12 för 25 december
  Then visas "Rummet är inte ledigt"
  And ingen ny bokning skapas
```

Har du skrivit något annat? Bra! Fråga dig bara om en kollega kan läsa scenariot och förstå exakt vad som ska hända.

</details>

---

## 🟢 Övning 4: En egen retrospektiv av veckan

Gör en minipause och titta tillbaka på din vecka. Skriv tre rubriker och en punkt under varje:

```
Bra (det här vill jag behålla):
- ...

Sämre (det här var jobbigt eller gick fel):
- ...

Ändra (en sak jag provar nästa vecka):
- ...
```

Bara **en** sak under *Ändra*. Gör den liten och konkret ("sätta mobilen i ett annat rum när jag pluggar", inte "bli bättre på att fokusera").

<details>
<summary>Tips</summary>

- Det får vara privat, du behöver inte visa det för någon.
- Var snäll mot dig själv. Retro handlar om att lära, inte om att skuldbelägga.
- Är det svårt att hitta något *Bra*? Börja med något litet: "Jag kom hit idag."

</details>

<details>
<summary>Lösningsförslag</summary>

Ett exempel:

```
Bra:
- Jag provade rollspelet och förstod plötsligt vad en Product Owner gör.

Sämre:
- Jag slösade bort en kväll på att scrolla.

Ändra:
- Jag lägger mobilen i hallen när jag börjar plugga.
```

Poängen: *en* förändring, tydlig nog att du vet om du gjorde den eller inte.

</details>

---

## 🟡 Övning 5: Estimera dina egna stories

Ta dina fem stories från Övning 1. Sätt **poäng** (1, 2, 3, 5, 8, 13) på var och en. Välj först en **referensstory**, den du tycker är minst och enklast, och ge den 2 poäng. Mät sedan de andra mot den.

Skriv en mening per story om **varför** du valde just det talet.

```
Story 1: 2 poäng (referens), för att ...
Story 2: ... poäng, för att den är ... jämfört med referensen
...
```

Räkna ihop alla poäng. Om du hade **10 poäng** per vecka som din "velocity", hur många veckor skulle appen ta?

<details>
<summary>Lösningsförslag</summary>

Exempel på vattna-blommor-appen:

| Story | Poäng | Motivering |
|---|---|---|
| 1. Lägga till växt | 2 | Referens, enkelt: ett fält och en lista. |
| 2. Ange hur ofta | 3 | Lite mer: validering och lagring. |
| 3. Markera vattnat | 3 | Datumräkning och en ångra-knapp. |
| 4. Se vad som ska vattnas idag | 5 | Kräver sortering och datumlogik. |
| 5. Påminnelser | 8 | Notiser på telefon, osäkert. |

Summa: **21 poäng**. Med 10 poäng per vecka tar det ungefär **2 till 3 veckor**.

Den med 8 poäng är en varning om att den kanske ska delas upp.

</details>

---

## 🔴 Övning 6: Din egen Definition of Done

Välj ett eget projekt (ett du jobbar med eller ett du hittar på). Skriv en **Definition of Done** med **minst fem punkter**. Minst **två** ska handla om **tester**.

Tänk på att varje punkt ska gå att svara ja eller nej på.

```
Definition of Done för mitt projekt:
1. ...
2. ...
3. ...
4. ...
5. ...
```

<details>
<summary>Tips</summary>

Tänk på vad du lärde dig förra veckan: xUnit, AAA, tester som kan gå rött och grönt. Vad vill du alltid ha på plats innan du säger att något är klart?

</details>

<details>
<summary>Lösningsförslag</summary>

Ett exempel:

```
Definition of Done:
1. Koden bygger utan varningar.
2. Det finns minst ett enhetstest per ny metod.
3. Alla tester är gröna (jag har sett dem bli röda först).
4. Gränsfall (null, tom, 0, gräns) är testade för varje ny metod med indata.
5. Någon annan har läst koden (eller jag har lagt den i en pull request).
6. README är uppdaterad om något har ändrats.
```

En bra Definition of Done är **kort nog att man faktiskt följer den**. Fem till sex punkter räcker.

</details>

---

## 🎬 Titta (valfritt): Agile Cartoons

Vill du se Scrum som tecknad film? Mark Sheads *Agile Cartoons* ligger i [Scrum enkelt: förklaringar och tecknade filmer](../notes/scrum_enkelt_med_videos.md), med korta förklaringar före varje film. **Steg 1 till 3 räcker.** Skriv tre rader efter varje film: ett ord du känner igen, en sak som förvånade dig och en fråga.

---

## Tre frågor att ta med till onsdag

Läs igenom frågorna, tänk på dem, skriv gärna en rad vid varje. På onsdag tar vi upp dem i klassen.

1. **Vilken Scrum-roll skulle du själv helst ha i ett team, och vilken skulle du helst undvika? Varför?**
2. **Om du fick ändra *en* sak med hur ni jobbade i era senaste grupparbeten, vad skulle det vara?**
3. **Vad är skillnaden mellan att *vara klar* och att *vara färdig*, och hur märker man den?**

Det finns inga rätta svar. Kom som du är. 🎅

<details>
<summary>Lösningsförslag</summary>

Frågorna är till för diskussion, och därför finns ingen rätt eller fel. Lärarens stöd inför onsdag:

**Fråga 1.** Många vill vara Scrum Master (för att hjälpa) eller i teamet (för att bygga). Få vill vara Product Owner, för det är ett stort ansvar. Bra poäng: *alla rollerna behövs*.

**Fråga 2.** Vanliga svar: tydligare uppgiftsfördelning, tidigare testning, bättre kommunikation. Peka på vilken Scrum-ritual som kunde ha hjälpt (daily? retro? Definition of Done?).

**Fråga 3.** "Klar" är att kriterierna är uppfyllda (Definition of Done). "Färdig" kan upplevas som att man själv är nöjd. Skillnaden är *vem som avgör*: teamet eller jag själv.

**Det här brukar komma upp:** Studerande som varit i grupparbeten har ofta starka åsikter om *vem som inte gjorde något*. Styr mot **strukturer** ("vad hade hjälpt?") snarare än personer.

</details>

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
