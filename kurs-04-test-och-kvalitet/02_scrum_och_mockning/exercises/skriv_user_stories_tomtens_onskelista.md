# 🟢 Skriv user stories: Tomtens önskelista

Det kommer ett mejl från Tomten. Han har skrivit det själv, på kvällen, med pepparkaka i handen, och det är... lite rörigt:

> *"Hej! Jag vill ha ett system där barnens brev kommer in och jag kan läsa dem. Det måste vara snabbt, för det kommer jättemånga i december. Och jag vill kunna se vad de önskar sig, och om de varit snälla. Nissarna ska kunna hjälpa till att sortera, men inte ändra på önskningarna. Ibland skriver barnen samma sak två gånger, det är jobbigt. Och så vill jag ha en lista på vad vi ska köpa, så att renarna inte behöver bära för mycket. Det ska vara enkelt!"*

Det där är **en rörig kundmening**, och det är precis så riktiga kunder pratar. Din uppgift är att göra den till något ett team kan bygga: **user stories** med **acceptanskriterier**.

Det här görs i flera små steg, och du behöver inte ha rätt på första försöket. 🎅

Bakgrund: [User stories, use cases och Gherkin: från önskan till test](../notes/user_stories_use_cases_gherkin.md) och föreläsningen [📝 User stories, use cases och Gherkin](../lectures/12_user_stories_use_cases_gherkin_marp.md).

---

## Mål

- Du kan dela upp en rörig mening i flera tydliga önskemål.
- Du kan skriva en user story i formen *Som [roll] vill jag [göra något] så att [nytta]*.
- Du kan lägga till **acceptanskriterier**: tydliga ja/nej-saker som visar när storyn är klar.
- Du kan kontrollera en story med **INVEST**.

**Tid:** 45 till 60 minuter, ensam eller två och två.

---

## Kort om formen

En user story ser ut så här:

```
Som <roll>
vill jag <göra något>
så att <jag får någon nytta>.
```

Exempel (ur ett helt annat projekt, så ni inte kopierar rakt av):

```
Som renskötare
vill jag se hur mycket hö varje ren har ätit
så att jag inte ger någon för lite eller för mycket.
```

Och **INVEST** är sex frågor man kan ställa till en story:

| Bokstav | Betyder | Frågan |
|---|---|---|
| **I** | Independent (oberoende) | Går den att göra utan att vänta på en annan story? |
| **N** | Negotiable (förhandlingsbar) | Är detaljerna öppna för samtal, eller är det en färdig lösning? |
| **V** | Valuable (värdefull) | Får någon verklig nytta av den? |
| **E** | Estimable (går att uppskatta) | Kan teamet gissa hur stor den är? |
| **S** | Small (liten) | Ryms den i en sprint, helst på några dagar? |
| **T** | Testable (testbar) | Kan vi säga ja eller nej när den är klar? |

Inga regler att vara rädd för. Det är **frågor att ställa**, inte lagar. 🙂

---

## 🟢 Övning 1: Plocka isär Tomtens mejl

Läs mejlet igen. Skriv en lista över **alla separata önskemål** du hittar. Ett per rad, med dina egna ord. Du ska hitta minst sex.

Tips: Börja med att stryka under varje mening som innehåller "jag vill", "ska kunna" eller "det måste".

<details>
<summary>Tips</summary>

- "Barnens brev kommer in" är ett önskemål.
- "Snabbt i december" är ett *kvalitetskrav*, inte en funktion. Skriv upp det ändå, men märk det med (K).
- Hitta de som handlar om *roller*: vem gör vad (Tomten, nissarna, systemet)?
- Hitta det som är en **regel** ("nissarna ska inte kunna ändra").

</details>

<details>
<summary>Lösningsförslag</summary>

En möjlig lista:

1. Barnens brev ska tas emot (in i systemet).
2. Tomten ska kunna läsa breven.
3. Tomten ska se vad barnet önskar sig.
4. Tomten ska se om barnet varit snällt.
5. Nissarna ska kunna sortera breven.
6. Nissarna ska *inte* kunna ändra önskningarna (regel).
7. Dubbletter, samma barn och samma önskning, ska hanteras.
8. En inköpslista ska skapas så att renarna inte behöver bära för mycket.
9. (K) Det ska vara snabbt i december.
10. (K) Det ska vara enkelt att använda.

Fler eller färre är okej. Viktigast att du hittat de *olika* sakerna.

</details>

---

## 🟢 Övning 2: Skriv de första stories

Välj **fem** av önskemålen och skriv en user story för varje. Använd formen *Som ... vill jag ... så att ...*.

Exempelstart (skriv klart den själv):

```
Som Tomten
vill jag ...
så att ...
```

Tänk på *vem* som egentligen vill ha det. Det är inte alltid Tomten.

<details>
<summary>Lösningsförslag</summary>

```
Som Tomten
vill jag läsa ett brev från ett barn
så att jag vet vad barnet önskar sig.

Som Tomten
vill jag se om barnet varit snällt i år
så att jag kan välja vilka presenter som ska vara med på släden.

Som tomtenisse
vill jag sortera breven efter önskad sak
så att jag kan hjälpa Tomten att se mönster.

Som tomtenisse
vill jag markera ett brev som dubblett
så att samma önskan inte beställs två gånger.

Som renskötare
vill jag se hur mycket presenterna väger tillsammans
så att släden inte blir för tung.
```

Har du skrivit annorlunda? Bra! Det finns många sätt, och huvudsaken är att *roll*, *önskan* och *nytta* alla finns med.

</details>

---

## 🟢 Övning 3: Lägg till acceptanskriterier

Välj tre av dina stories. Under varje, skriv **3 acceptanskriterier**. Det är ja/nej-saker som visar när storyn är klar. Skriv dem som påståenden, ofta med "när ... då ...".

Exempel:

```
Story: Som Tomten vill jag läsa ett brev från ett barn.

Acceptanskriterier:
- När jag öppnar ett brev visas barnets namn och hela texten.
- Ett brev utan text visar "Inget skrivet" i stället för att krascha.
- Ett brev som är längre än 2000 tecken går fortfarande att läsa i sin helhet.
```

Lägg märke till att kriterierna **kan testas**. Vem som helst kan titta och säga ja eller nej.

<details>
<summary>Tips</summary>

Fråga dig själv: *"Vad är det värsta som kan hända?"* Det blir ofta ett kriterium. Tänk på det vi gjorde förra veckan: **tomt, null, noll och gränsvärden**. 🧪

</details>

<details>
<summary>Lösningsförslag</summary>

```
Story: Som tomtenisse vill jag markera ett brev som dubblett.

- När jag markerar ett brev som dubblett försvinner det från "att läsa"-listan.
- Det markerade brevet finns kvar och kan hittas under "dubbletter".
- Jag kan ångra markeringen, och brevet kommer tillbaka.
- Jag kan inte markera ett brev som dubblett av sig självt.
```

```
Story: Som renskötare vill jag se vikten på alla presenter.

- Totalvikten visas i kilo med en decimal.
- Utan några presenter visas 0,0 kg.
- Presenter utan angiven vikt räknas inte med, och jag får en varning.
- Vikten uppdateras direkt när en present läggs till eller tas bort.
```

Flera varianter funkar. Ett bra kriterium är *konkret* och kan avgöras utan att man behöver tycka något.

</details>

---

## 🟢 Övning 4: INVEST-koll på dina egna

Ta dina fem stories. Gå igenom dem med INVEST-tabellen ovan, en bokstav i taget. Gör en liten tabell:

```
Story       I   N   V   E   S   T
1. Läsa brev  ✓   ✓   ✓   ✓   ✓   ✓
2. ...
```

Skriv `✓` om den klarar frågan, `?` om du är osäker, `✗` om den inte gör det. Om du ser `✗` eller `?`: förbättra storyn en gång.

<details>
<summary>Lösningsförslag</summary>

Typiskt som man hittar:

- **S**, för stor: *"Som Tomten vill jag hantera alla brev"*. Dela upp den i läsa, sortera, markera, hitta.
- **T**, inte testbar: *"så att det blir enkelt"*. Vad betyder enkelt? Skriv om till något mätbart, till exempel "man behöver högst tre klick".
- **I**, beroende: *"Som tomtenisse vill jag markera dubbletter"* kan inte göras förrän det finns en lista med brev. Det är OK, men notera det.
- **V**, tveksam nytta: *"så att jag kan använda systemet"* säger ingenting. Fråga: *varför* vill du det?

Det viktiga är *frågan*, inte stämpeln. Du behöver inte hitta fel i alla.

</details>

---

## 🟢 Övning 5: Granska en dålig story

Här är fem stories som en trött nisse skrev. Alla har minst ett fel enligt INVEST. Hitta felet och skriv om storyn.

```
A. Som användare vill jag ha en bra databas.

B. Som Tomten vill jag ha ett system med inloggning, sökning, statistik,
   rapporter, export till Excel och en mobilapp.

C. Som tomtenisse vill jag klicka på en röd knapp i övre högra hörnet
   som är 40 pixlar bred så att brevet arkiveras.

D. Som systemet vill jag spara brev i en tabell som heter Letters.

E. Som renskötare vill jag att det ska vara snabbt.
```

<details>
<summary>Tips</summary>

- A: Vem är "användare"? Vad får hen för *nytta* av en databas?
- B: Hur lång tid tar det att bygga *allt* det där?
- C: Är det kunden som bestämmer färg och pixlar, eller bör det vara en öppen fråga?
- D: Vem är nöjd med att det finns en tabell?
- E: Hur vet vi att det blev tillräckligt snabbt?

</details>

<details>
<summary>Lösningsförslag</summary>

**A. Fel: V (värde) och T (testbar).** Databasen är en teknisk lösning, inte en nytta. Skriv om: *"Som Tomten vill jag att breven finns kvar när jag kommer tillbaka imorgon så att inget försvinner."*

**B. Fel: S (small) och E (estimable).** Det är en hel produkt, inte en story. Dela upp i flera: logga in, söka efter ett barn, se statistik över önskemål. Och låt Tomten välja ordning.

**C. Fel: N (negotiable).** Storyn bestämmer lösningen i stället för behovet. Skriv om: *"Som tomtenisse vill jag arkivera ett brev så att det inte längre syns i att-läsa-listan."* Hur knappen ser ut får teamet och Tomten prata om.

**D. Fel: V (värde).** "Systemet" är ingen riktig roll, och det handlar om *hur* det byggs. Det är en teknisk uppgift (task), inte en story. Den hör hemma under en riktig story.

**E. Fel: T (testbar) och E.** "Snabbt" kan inte testas. Skriv om: *"Som renskötare vill jag se totalvikten inom 2 sekunder efter att jag öppnar sidan, även med 10 000 presenter."* Nu kan någon mäta.

</details>

---

## 🟡 Övning 6: Dela den som är för stor

Ta storyn från B ovan ("ett system med inloggning, sökning, statistik...") och dela upp den i **minst fem mindre stories** som var och en kan göras på några dagar. Ordna dem i den ordning du skulle bygga dem. Motivera första och sista.

<details>
<summary>Lösningsförslag</summary>

Ett förslag:

1. Som Tomten vill jag logga in så att bara jag och nissarna ser breven.
2. Som Tomten vill jag se en lista över alla brev så att jag vet vad som finns.
3. Som Tomten vill jag söka efter ett barn så att jag snabbt hittar rätt brev.
4. Som Tomten vill jag se vilka presenter som önskas mest så att jag vet vad vi ska köpa.
5. Som Tomten vill jag exportera listan till Excel så att jag kan skicka den till inköp.
6. Som Tomten vill jag öppna samma system i mobilen så att jag kan läsa breven även när jag är ute vid släden.

Första: *inloggning*, eftersom allt annat bygger på att veta vem som är där. Sista: *mobilappen*, eftersom den kräver att allt annat redan fungerar. Du kan ha en annan ordning om du motiverar.

</details>

## 🔴 Övning 7: Prata med kunden

Gör en fråga-lista till Tomten, **fem frågor** du skulle vilja ställa innan teamet börjar bygga. Frågor som gör att stories blir mer exakta. Sedan: skriv en tänkt kort dialog där Tomten svarar.

<details>
<summary>Lösningsförslag</summary>

Exempel på bra frågor:

- "Hur många brev förväntar du dig en vanlig dag i december?"
- "Vad menar du med 'snäll'? Är det ja/nej eller en skala?"
- "Ska barnen kunna se vad som står i deras brev efteråt?"
- "Vad ska hända med ett brev som kommer in på fel språk?"
- "Vem ska få ändra en önskan, och vem ska bara få läsa?"

Det viktiga: frågorna ska vara **öppna** och peka mot ett beslut. Inte "är det okej?" utan "hur vill du ha det?".

</details>

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
