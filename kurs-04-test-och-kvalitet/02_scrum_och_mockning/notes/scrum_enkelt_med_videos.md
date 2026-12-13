# Scrum enkelt: förklaringar och tecknade filmer

> Den här texten hör ihop med måndagens föreläsningar ([🎅 Varför jobba i team?](../lectures/10_varfor_team_marp.md) och [🗂️ Scrum: roller och ritualer](../lectures/11_scrum_roller_och_ritualer_marp.md)). Vill du ha mer detaljer finns [Scrum: roller, ritualer och varför testning trivs där](scrum_roller_och_ritualer.md) bredvid den här filen.
> **Filmerna är läxa.** Vi tittar inte på dem på lektionstid. Ingen deadline: titta när det passar, till exempel tisdag eller torsdag. 🎅

Scrum låter stort och krångligt, men idén är liten. Det här är hela grejen på en sida.

---

## Idén: lite i taget, och fråga ofta

Tänk dig att Tomten beställer en present av verkstaden. Det gamla sättet (vattenfall) är att nissarna går iväg i sex månader och kommer tillbaka med en present. Tomten tittar och säger: *"Jag ville ha en röd cykel, inte en blå."* 😰

Det nya sättet (agilt) är att nissarna bygger **lite**, visar upp det, frågar *"Är det här rätt väg?"*, och bygger **lite till**. Då upptäcker man blå cykel efter två veckor i stället för efter sex månader.

**Agil** betyder alltså: jobba i små steg och lär dig av varje steg. **Scrum** är ett av sätten att göra det.

---

## Tre roller

| Roll | Tomteversionen | Vad hen gör |
|---|---|---|
| **Product Owner** | Tomten själv | Bestämmer **vad** som ska byggas och i vilken ordning |
| **Scrum Master** | Nissen som håller koll på spelreglerna | Hjälper teamet att jobba bra och röjer hinder. **Inte chef.** |
| **Utvecklingsteamet** | Verkstadens nissar | Bestämmer **hur** det byggs, och bygger det |

Notera att ingen av rollerna är "den som bestämmer över alla". Product Owner äger *vad*, teamet äger *hur*.

---

## Sprinten: en liten omgång

En **sprint** är en tidsbestämd omgång, oftast 1 till 4 veckor. Under den gör teamet klart en liten bit som faktiskt går att visa upp.

```
Planning  ->  jobba (med en kort daily varje dag)  ->  Review  ->  Retrospektiv
```

| Möte | Frågan | Tid |
|---|---|---|
| **Sprint Planning** | Vad hinner vi bygga den här omgången? | I början |
| **Daily Scrum** | Vad gjorde jag, vad gör jag, sitter jag fast? | 15 min, varje dag |
| **Sprint Review** | Titta, det här blev klart! Vad tycker kunden? | I slutet |
| **Retrospektiv** | Hur jobbade vi? Vad gör vi bättre nästa gång? | Efter review |

Review handlar om **produkten**. Retrospektivet handlar om **hur vi jobbar**.

---

## Tre listor

- **Product Backlog:** allt Tomten önskar sig, sorterat med det viktigaste överst.
- **Sprint Backlog:** det teamet lovar att hinna med i den här sprinten.
- **Increment:** det som blev klart och fungerar. Varje sprint ger ett.

Och så en fråga som tar död på många missförstånd: **När är något klart?** Det bestämmer teamet i en **Definition of Done**. Och här kommer testerna in: en vettig Definition of Done innehåller *"testerna är gröna"*. 🟢 Det du lärde dig förra veckan är alltså en del av hur man jobbar i team.

---

## 🎬 Titta: Agile Cartoons av Mark Shead

Mark Shead har gjort en serie korta tecknade filmer om agilt arbete. Marcus har visat dem för andra klasser och de brukar gå hem. **Språket är engelska**, så du behöver inte förstå varje ord. Ta med dig idén.

Vi har ordnat filmerna i den ordning som passar våra föreläsningar. Läs den korta texten före varje film, titta, och gör sedan den lilla uppgiften under den.

> **Ser du ingen filmruta?** Då visar din läsare inte inbäddade filmer (det gäller till exempel GitHub). Klicka på bilden eller på länken "Titta på YouTube" i stället. Det är samma film.
> Du behöver inte se alla. **Steg 1 till 3 räcker som läxa.** Resten är för dig som blev nyfiken.

---

### Steg 1: Vad betyder "agilt"?

Vi började med Tomten som fick en blå cykel i stället för en röd efter sex månader. Mark Shead tar samma fråga från början. Titta efter vilket **problem** agilt arbete försöker lösa.

#### Det här behöver du veta först

**Agilt är en inställning, inte en metod.** År 2001 skrev en grupp programmerare ner fyra värderingar i *Agila manifestet*. Tänk dem som Tomtens fyra tumregler:

| Vi värderar mer … | … än |
|---|---|
| **Människor och samarbete** | processer och verktyg |
| **Fungerande program** | utförlig dokumentation |
| **Samarbete med kunden** | att tjata om kontraktet |
| **Att kunna ändra oss** | att hålla fast vid planen |

Det betyder inte att det till höger är dåligt. Dokumentation och planer behövs. Men när man måste välja, väljer man det till vänster.

**Varför då?** För att ingen vet exakt vad kunden vill ha från början, inte ens kunden. Kunden (Tomten) *ser* först vad han vill ha när han får något att titta på. Därför bygger man lite, visar, lyssnar och justerar. Det kallas en **återkopplingsloop**, och den är hjärtat i allt agilt arbete.

```
Bygg lite  ->  Visa  ->  Lyssna  ->  Justera  ->  Bygg lite ...
```

**Scrum, Kanban och XP** är alla olika sätt att göra just det här. Agilt är *varför*, Scrum är *ett sätt*.

[![What is Agile? av Mark Shead](https://i.ytimg.com/vi/Z9QbYZh1YXY/hqdefault.jpg)](https://www.youtube.com/watch?v=Z9QbYZh1YXY)

**What is Agile?** · [Titta på YouTube](https://www.youtube.com/watch?v=Z9QbYZh1YXY)

<iframe width="560" height="315" src="https://www.youtube.com/embed/Z9QbYZh1YXY" title="What is Agile? av Mark Shead" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

**Skriv ner:** ett ord du känner igen från vår genomgång.

Vill du ha en andra vinkel? Titeln på nästa film frågar vad "agil metodik" är. Det är en fråga som dyker upp på jobbintervjuer, och svaret är: *agilt är värderingar, inte en färdig manual*. Om någon frågar "kör ni agilt?" ska du fråga tillbaka: "på vilket sätt?". Det är där de verkliga skillnaderna finns.

[![What is Agile Methodology? av Mark Shead](https://i.ytimg.com/vi/ZZ_vnqvW4DQ/hqdefault.jpg)](https://www.youtube.com/watch?v=ZZ_vnqvW4DQ)

**What is Agile Methodology?** · [Titta på YouTube](https://www.youtube.com/watch?v=ZZ_vnqvW4DQ)

<iframe width="560" height="315" src="https://www.youtube.com/embed/ZZ_vnqvW4DQ" title="What is Agile Methodology? av Mark Shead" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

---

### Steg 2: Vad är Scrum?

Nu kommer vi till själva Scrum: roller, sprint och möten. Det du läste ovan (Product Owner, Scrum Master, utvecklingsteamet) ska du kunna hitta igen i filmen.

#### Det här behöver du veta först

**Scrum är ett ramverk, inte en färdig lösning.** Det ger dig några få regler och lämnar resten åt teamet. Tänk Tomtens verkstad med ett fåtal husregler: *vi bygger i omgångar, vi visar upp, vi pratar om hur det gick*.

Scrum bygger på tre ord som är värda att komma ihåg:

| Ord | Betyder | Tomteversionen |
|---|---|---|
| **Transparens** | Alla kan se hur det går | Scrumtavlan hänger på väggen, inte i någons huvud |
| **Inspektion** | Vi tittar ofta på vad vi gjort | Review och retro |
| **Anpassning** | Vi ändrar oss om det behövs | *"Barnen vill ha röda cyklar, ändra planen."* |

**Det som alltid kommer tillbaka:**

- **En sprint har fast längd** (en *timebox*). Slutar tiden är sprinten slut, även om inte allt hann bli klart. Det som inte blev klart går tillbaka till backloggen. Det är *meningen*: man lär sig hur mycket man verkligen hinner.
- **Teamet lovar inte mer än det tror sig hinna.** Dessutom ändrar man inte sprintens mål mitt i, annars blir det kaos i verkstaden.
- **Varje sprint ger något som fungerar** (ett *increment*). Inte "80 procent av allt", utan **en liten sak som är helt klar** och går att visa.
- **Scrum Master är inte chef.** Hen är en tränare som tar bort hinder: *"Nissarna får inte tillgång till servern? Jag fixar det."*

Fråga dig medan du tittar: *vem bestämmer vad som ska göras, och vem bestämmer hur det görs?* Det är nyckeln till rollerna.

[![What Is Scrum? (An Agile Cartoon) av Mark Shead](https://i.ytimg.com/vi/m5u0P1WPfvs/hqdefault.jpg)](https://www.youtube.com/watch?v=m5u0P1WPfvs)

**What Is Scrum? (An Agile Cartoon)** · [Titta på YouTube](https://www.youtube.com/watch?v=m5u0P1WPfvs)

<iframe width="560" height="315" src="https://www.youtube.com/embed/m5u0P1WPfvs" title="What Is Scrum? (An Agile Cartoon) av Mark Shead" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

**Skriv ner:** vilka roller nämns, och vilken liknar Tomten mest?

---

### Steg 3: Möten som faktiskt hjälper

Daily Scrum är 15 minuter varje dag. Varför ska man ha det över huvud taget? Och vad är en review till för? Titta efter **syftet** med mötena, inte reglerna.

#### Det här behöver du veta först

**Daily Scrum (daily standup)** är ett kort möte där *teamet* synkar sig med varandra. Det kallas *standup* för att man står upp, vilket gör att det blir kort. Klassiska frågor:

1. Vad gjorde jag sedan sist?
2. Vad gör jag nu?
3. Sitter jag fast? (en **blocker**)

Det vanligaste misstaget är att göra det till en **statusrapport till chefen**. Då pratar alla *uppåt* i stället för *med varandra*, och mötet blir tråkigt. Tänk så här: *dailyn är till för teamet, inte för någon annan.* Och det är inte dags att lösa problemen där. Hör du "vi tar det efter mötet", då gör ni rätt.

**Sprint Review (demo)** är där teamet **visar det som faktiskt är klart** för Product Owner och kunden. Inte bilder, inte "snart klart", utan fungerande program. Kunden säger sedan *"ja, precis så!"* eller *"nja, kan vi ändra det här?"*, och backloggen justeras efter det. Det är feedback-loopen från steg 1, uppskruvad.

**Skillnaden som alla blandar ihop:**

| | Sprint Review | Retrospektiv |
|---|---|---|
| **Handlar om** | Produkten | Hur vi jobbar |
| **Vem är med** | Teamet och kunden | Bara teamet |
| **Fråga** | *Blev det rätt sak?* | *Jobbade vi på rätt sätt?* |
| **Resultat** | Ny prioritering av backloggen | En liten förbättring till nästa sprint |

**Och vad har det med test att göra?** Mycket. En demo av något som inte fungerar är pinsamt. Därför är *"testerna är gröna"* en viktig punkt i **Definition of Done**: det är teamets gemensamma svar på frågan *"när är något klart?"*.

[![Why Have A Daily Standup - Agile Practices av Mark Shead](https://i.ytimg.com/vi/YHMw3CL5cXE/hqdefault.jpg)](https://www.youtube.com/watch?v=YHMw3CL5cXE)

**Why Have A Daily Standup - Agile Practices** · [Titta på YouTube](https://www.youtube.com/watch?v=YHMw3CL5cXE)

<iframe width="560" height="315" src="https://www.youtube.com/embed/YHMw3CL5cXE" title="Why Have A Daily Standup - Agile Practices av Mark Shead" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
[![Regular Demos - Creating Agile Software av Mark Shead](https://i.ytimg.com/vi/Njxek3s3Shs/hqdefault.jpg)](https://www.youtube.com/watch?v=Njxek3s3Shs)

**Regular Demos - Creating Agile Software** · [Titta på YouTube](https://www.youtube.com/watch?v=Njxek3s3Shs)

<iframe width="560" height="315" src="https://www.youtube.com/embed/Njxek3s3Shs" title="Regular Demos - Creating Agile Software av Mark Shead" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

**Skriv ner:** en sak som en daily ska ge teamet, och en sak som en demo ska ge kunden.

---

### Steg 4 (valfritt): User stories

På lektionen lär du dig *Som [roll] vill jag [önskan] för att [nytta]*. Här får du två filmer om samma sak: en som förklarar vad en user story är, och en om hur man delar upp en som är för stor (tänk **INVEST**: *S* som i *Small*).

#### Det här behöver du veta först

**En user story är en påminnelse om ett samtal.** Den är medvetet kort, så att teamet måste *prata med kunden* för att förstå den. En vanlig tumregel är de tre C:na:

| C | Betyder | Exempel |
|---|---|---|
| **Card** | Storyn ryms på en lapp | *Som barn vill jag skriva en önskelista för att Tomten vet vad jag vill ha.* |
| **Conversation** | Detaljerna tar vi i ett samtal | *Hur många önskningar får man ha? Går det att ändra?* |
| **Confirmation** | Vi vet när den är klar | **Acceptanskriterier**, ofta skrivna som Gherkin |

**Att dela upp stora stories** är en av de viktigaste färdigheterna i ett team. En story som är för stor går inte att estimera, går inte att testa och blir aldrig klar. Men *hur* man delar spelar roll:

- ❌ **Fel sätt (horisontellt, efter lager):** "Gör databasen", "Gör knapparna", "Gör logiken". Inget av det går att visa för kunden förrän allt är klart.
- ✅ **Rätt sätt (vertikalt, en tunn skiva genom allt):** "Barnet kan skriva *en* önskning och se den i listan". Det går igenom gränssnitt, logik och data, och det går att **visa och testa**.

Det är samma tänk som i kursens arbetssätt: en hel väg genom systemet för en funktion i taget. Ta en skiva, gör den klar, ta nästa.

**INVEST** hjälper dig kontrollera om en story är bra: *Independent, Negotiable, Valuable, Estimable, Small, Testable*. Fastnar du, fråga dig två saker: *Kan jag visa den för Tomten?* och *Kan jag skriva ett test för den?*

[![Agile User Stories av Mark Shead](https://i.ytimg.com/vi/apOvF9NVguA/hqdefault.jpg)](https://www.youtube.com/watch?v=apOvF9NVguA)

**Agile User Stories** · [Titta på YouTube](https://www.youtube.com/watch?v=apOvF9NVguA)

<iframe width="560" height="315" src="https://www.youtube.com/embed/apOvF9NVguA" title="Agile User Stories av Mark Shead" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
[![Splitting User Stories - Agile Practices av Mark Shead](https://i.ytimg.com/vi/EDT0HMtDwYI/hqdefault.jpg)](https://www.youtube.com/watch?v=EDT0HMtDwYI)

**Splitting User Stories - Agile Practices** · [Titta på YouTube](https://www.youtube.com/watch?v=EDT0HMtDwYI)

<iframe width="560" height="315" src="https://www.youtube.com/embed/EDT0HMtDwYI" title="Splitting User Stories - Agile Practices av Mark Shead" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

**Skriv ner:** hur skulle du dela upp en story som "Som barn vill jag hantera min önskelista"?

---

### Steg 5 (valfritt): Från story till test

Gherkin (*Given, When, Then*) hör ihop med något som heter BDD, *Behavior Driven Development*. Det är Tomtens önskemål, översatta till tester. Och du kan redan testa. 🟢

#### Det här behöver du veta först

**BDD (Behavior Driven Development)** betyder att man beskriver vad programmet ska **göra** (dess *beteende*) på ett språk som både kunden och programmeraren förstår, och sedan använder beskrivningen som test.

Idén är att tre personer pratar ihop sig *innan* någon skriver kod: kunden (vad vill vi ha?), utvecklaren (hur bygger vi det?) och testaren (vad kan gå fel?). Ibland kallas det *tre amigos*. Det är samma fråga som i förra veckans **Vad kan gå fel?**, fast med kunden i rummet.

**Gherkin** är språket man skriver i. Tre nyckelord:

```gherkin
Scenario: En nisse får betalt för övertid
  Given en nisse som har jobbat 42 timmar
  When lönen räknas ut
  Then ska 2 timmar räknas som övertid
```

Och här är kopplingen till det du redan kan:

| Gherkin | Betyder | Du känner igen det som |
|---|---|---|
| **Given** | Utgångsläget | **Arrange** |
| **When** | Det som händer | **Act** |
| **Then** | Det vi förväntar oss | **Assert** |

Du kan alltså redan översätta Gherkin till ett xUnit-test:

```csharp
[Fact]
public void Nisse_with_42_hours_gets_2_overtime_hours()
{
    // Given (Arrange)
    var hours = 42;

    // When (Act)
    var overtime = ElfPayroll.CountOvertimeHours(hours);

    // Then (Assert)
    Assert.Equal(2, overtime);
}
```

**Varför är det här smart?** För att ett scenario som är skrivet *före* koden blir både en önskan från kunden och ett test för programmeraren. Samma mening, två användningsområden. Och det är **röd, grön, blå** igen: först är testet rött, sedan gör du det grönt.

Gränsvärden får ett eget scenario. Vad händer vid exakt 40 timmar? Vid 0? Vid -5? 🕷️

[![What is Behavior Driven Development? (4 minute cartoon on BDD) av Mark Shead](https://i.ytimg.com/vi/ydddSkVz_a8/hqdefault.jpg)](https://www.youtube.com/watch?v=ydddSkVz_a8)

**What is Behavior Driven Development? (4 minute cartoon on BDD)** · [Titta på YouTube](https://www.youtube.com/watch?v=ydddSkVz_a8)

<iframe width="560" height="315" src="https://www.youtube.com/embed/ydddSkVz_a8" title="What is Behavior Driven Development? (4 minute cartoon on BDD) av Mark Shead" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

**Skriv ner:** vilket av *Given, When, Then* motsvarar *Arrange, Act, Assert*?

---

### Steg 6 (valfritt): När det går snett

Man kan hålla alla möten och ändå inte jobba agilt. Det här är bra att se i förväg, så att du känner igen det på jobbet. Det går bra att jämföra med övningen [Vad är fel med sprinten?](../exercises/vad_ar_fel_med_sprinten.md).

#### Det här behöver du veta först

**"Agile in name only"** betyder att ett team *har* ritualerna men inte *tanken*. Det kallas ibland **cargo cult**: man gör som de andra, med tavla, post-it-lappar och dailys, men man har inte förstått *varför*, och då händer ingenting bra.

Så här kan det se ut i verkstaden:

| Man gör … | … men man har missat |
|---|---|
| Daily varje morgon | …att den ska vara till för *teamet*, och inte en rapport till chefen |
| Sprintar på två veckor | …att något ska vara **helt klart** efter varje sprint |
| Stories på tavlan | …att man pratar med kunden. Backloggen är bara en lista med önskemål som aldrig granskas |
| Retro varje sprint | …att man gör något åt det man kommer fram till |
| Ett möte till | …att mötena skulle ersätta onödigt arbete, inte skapa mer |

**Är Scrum agilt?** Det är en bra fråga. Scrum är ett *ramverk* som är **byggt** för att vara agilt, men man kan göra Scrum *fel*. Ett skämt som finns bland utvecklare är **"Scrum, men …"** (*"vi kör Scrum, men vi har ingen Product Owner, och sprinten tar tre månader"*). Då är det inte Scrum längre.

**Hur kollar du?** Ställ frågor som:

1. **Får kunden se något fungerande ofta?**
2. **Ändrar vi oss när vi lär oss något nytt?**
3. **Pratar vi med varandra, eller rapporterar vi uppåt?**

Om svaret är "nej" på de flesta är det kanske agilt bara till namnet.

[![Agile in Name Only av Mark Shead](https://i.ytimg.com/vi/5JN8W_LdF2o/hqdefault.jpg)](https://www.youtube.com/watch?v=5JN8W_LdF2o)

**Agile in Name Only** · [Titta på YouTube](https://www.youtube.com/watch?v=5JN8W_LdF2o)

<iframe width="560" height="315" src="https://www.youtube.com/embed/5JN8W_LdF2o" title="Agile in Name Only av Mark Shead" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
[![Is Scrum Agile? av Mark Shead](https://i.ytimg.com/vi/gi4SOP2ElAw/hqdefault.jpg)](https://www.youtube.com/watch?v=gi4SOP2ElAw)

**Is Scrum Agile?** · [Titta på YouTube](https://www.youtube.com/watch?v=gi4SOP2ElAw)

<iframe width="560" height="315" src="https://www.youtube.com/embed/gi4SOP2ElAw" title="Is Scrum Agile? av Mark Shead" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

**Skriv ner:** en sak som får ett team att *se* agilt ut utan att vara det.

---

### Fler filmer i spellistan

Hela spellistan *Agile Cartoons* har **18 filmer**. Det finns bland annat filmer om att prata med användarna, att visa fungerande kod som mått på framsteg, DevOps och distansarbete. Bläddra gärna.

<iframe width="560" height="315" src="https://www.youtube.com/embed/videoseries?list=PLBUu5aGDLKnbeEx8U-5r436bw6p9wv1rS" title="Agile Cartoons, spellista av Mark Shead" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

- Spellistan: [Agile Cartoons](https://www.youtube.com/playlist?list=PLBUu5aGDLKnbeEx8U-5r436bw6p9wv1rS)
- Kanalen: [Mark Shead på YouTube](https://www.youtube.com/@MarkShead)

### Credits

Filmerna **Agile Cartoons** är gjorda av **Mark Shead** och ägs av honom. Vi har inte kopierat dem: de spelas upp direkt från hans YouTube-kanal, och länkarna leder dit. Tack, Mark, för att du gör svåra saker enkla. 🙏

*Marcus har inte sett varje film i förväg. Titta själv, och säg till om något är konstigt.*

---

## Prata om det

1. Vem är Product Owner när du bygger en app **åt dig själv**?
2. Varför tror du att en sprint har en tydlig sluttid, i stället för att jobba tills det är klart?
3. Vad är skillnaden mellan en review och ett retrospektiv, med dina egna ord?
4. Vilken punkt i en Definition of Done tycker du är viktigast för ett team som vill ha **få buggar**?
5. Kan ett team vara agilt **utan** att köra Scrum? Hur då?

Nästa steg: läs [Scrum: roller, ritualer och varför testning trivs där](scrum_roller_och_ritualer.md) om du vill gräva djupare, eller gå direkt till övningarna i `../exercises/` (börja med 🟢 i [🟢 Tomtens Scrum-rollspel: tre sprintar på papper](../exercises/tomtens_scrum_rollspel.md)).

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
