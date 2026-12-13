# Programmeringstermer — Scrum, user stories och estimering

> Den här listan hör till vecka 51 (måndag 14 dec) och bygger vidare på `../../01_unit_testning/terms/kurs4_termlista.md`.
> Du behöver inte kunna något utantill nu. Läs igenom en gång, så känns orden igen när de dyker upp på lektionerna. 🎅

---

## Arbetssätt och roller

### Agil · Agile

Ett sätt att arbeta där du bygger lite, visar upp, lär dig och justerar, i stället för att planera allt i förväg. Ordet betyder "rörlig, snabb på foten".

*Som tomten som provbakar en pepparkaka i taget i stället för att baka 4 000 på måfå.*

### Scrum

Ett agilt sätt att arbeta i team med tre roller, tre artefakter och fem ritualer. Ordet kommer från rugby, där laget håller ihop i en klunga. Det är inte en förkortning.

*Tomtens verkstad med fasta rutiner: vem bestämmer vad, när vi ses och när något är klart.*

📖 *Läs mer:* [Scrum Guide](https://scrumguides.org/scrum-guide.html)

### Scrum-team

Alla tre rollerna tillsammans: Product Owner, Scrum Master och utvecklingsteamet. Ingen är chef över de andra.

*Hela nissegänget i verkstaden, inklusive tomtefar och Kajsa som håller koll på rutinerna.*

### Product Owner · Produktägare

Den som äger önskelistan och bestämmer **vad** som ska byggas och i vilken ordning. Hen bestämmer inte *hur*.

*Tomtefar, som vet vad barnen vill ha, men inte hur ett dockhus snickras.*

### Scrum Master

Teamets coach för arbetssättet. Hen röjer hinder och hjälper teamet följa Scrum. Hen är inte chef eller projektledare.

*Pepparkaksnissen Kajsa som hämtar mer lim när limmet är slut, men som inte säger åt någon vad de ska snickra.*

### Utvecklingsteam · Developers

De som bygger och testar. Teamet organiserar sig självt och har alla färdigheter som behövs för att göra något klart, inklusive testning.

*Nissarna som snickrar, målar och provar leksakerna.*

### Självorganiserat team

Ett team som själva bestämmer hur de fördelar arbetet. Ingen utifrån delar ut uppgifterna.

*Nissarna bestämmer själva vem som målar och vem som slår in, utan att tomten pekar.*

### Stakeholder · Intressent

Någon som har ett intresse i produkten men inte sitter i teamet: användare, kunder, chefer.

*Barnen som önskar sig paket, och föräldrarna som betalar elräkningen.*

---

## Listor och leveranser

### Product Backlog

Den stora, prioriterade listan över allt som kan behövas i produkten. Den ägs av Product Owner och ändras hela tiden. Det viktigaste ligger överst.

*Tomtens långa önskelista, sorterad med det viktigaste överst.*

### Sprint Backlog

Det teamet har åtagit sig att göra under en sprint, med deras plan för hur. Den hör till teamet.

*Veckans lapp på tavlan i verkstaden: det här tar vi den här veckan.*

### Backlog refinement

Att putsa på Product Backlog: göra uppgifter tydligare, dela upp stora, uppskatta storlek. Görs löpande, så att listan är redo när sprinten ska planeras.

*Nissarna som sitter och sorterar önskebreven i högar innan veckan börjar.*

### Increment

Summan av allt som är **klart** i slutet av en sprint och som går att använda. Halvfärdigt räknas inte.

*Ett färdigt, målat och testat dockhus. Inte ett dockhus utan tak.*

### Definition of Done · DoD

Teamets överenskomna lista över vad "klart" betyder. Där står i regel att tester är skrivna och gröna.

*"Byggt, målat, testat, granskat, förpackat." Först då är leksaken klar.*

### Sprintmål · Sprint Goal

En enda mening om *varför* den här sprinten är värd att göra. Det styr vad teamet väljer och vad de hoppar över.

*"Den här veckan ska tio dockhus vara klara att packas."*

---

## Tid och ritualer

### Sprint

En tidsram på 1 till 4 veckor där teamet bygger ett Increment. Alla sprintar är lika långa, och nästa börjar när den förra slutar.

*Ett varv i verkstaden: planera, bygga, visa, förbättra.*

### Sprint Planning

Mötet i början av sprinten där teamet väljer vad som ryms och sätter ett sprintmål.

*Måndag morgon: "Den här veckan tar vi dockhusen."*

### Daily Scrum

Ett kort möte varje dag, högst 15 minuter, där teamet samordnar sig. Det är för teamet, inte en rapport till chefen.

*Nissarna runt kaffebordet: "Jag målar idag. Jag behöver mer röd färg."*

### Sprint Review

Mötet i slutet av sprinten där teamet visar vad som blev klart och får synpunkter. Det handlar om **produkten**.

*Barnen provar dockhusen. "Dörren går inte att stänga!"*

### Retrospektiv · Retrospective

Mötet efter review där teamet pratar om **arbetssättet** och väljer något att förbättra. Bara för teamet.

*"Renarna avbröt oss tre gånger. Nästa vecka hänger vi upp en skylt."*

### Blocker · Hinder

Något som hindrar ett arbete från att gå framåt. Tas upp på Daily Scrum, och Scrum Master hjälper till att röja det.

*Limmet har tagit slut och ingen kan fortsätta bygga.*

### Timebox

En tidsgräns som inte flyttas. Mötet slutar när tiden är slut, även om ni inte hann allt.

*Pepparkakorna sitter i ugnen exakt 10 minuter. Sen åker de ut.*

---

## Kvalitet och krav

### User story · Användarberättelse

En mening om vad en användare vill och varför: *Som* roll *vill jag* något *så att* värde.

*"Som barn vill jag skriva en önskelista så att tomten vet vad jag hoppas på."*

### INVEST

En minnesramsa för en bra story: **I**ndependent (oberoende), **N**egotiable (förhandlingsbar), **V**aluable (värdefull), **E**stimable (går att uppskatta), **S**mall (liten) och **T**estable (testbar).

*En bra paketlapp: går att skriva själv, går att diskutera, glädjer någon, går att bedöma, ryms på lappen och går att kolla.*

### Acceptanskriterier · Acceptance criteria

Konkreta villkor som måste vara sanna för att en story ska räknas som klar. De gör storyn testbar.

*"Paketet har rätt namnlapp, är slaget i papper och rasslar inte."*

### Use case · Användningsfall

En längre, stegvis beskrivning av hur en aktör uppnår ett mål, med huvudflöde och alternativa flöden.

*Instruktionsboken för släden: steg 1, 2, 3, och vad som händer om en ren är sjuk.*

### Aktör · Actor

Den (person eller system) som gör något i ett use case.

*Barnet som skickar brevet, eller postnissen som sorterar det.*

### Gherkin

Ett litet, strukturerat språk för att beskriva beteende med nyckelorden Given, When och Then. Både människor och verktyg kan läsa det.

*Ett recept som både tomten och pepparkaksmaskinen förstår.*

📖 *Läs mer:* [Gherkin Reference](https://cucumber.io/docs/gherkin/reference/)

### Given, When, Then · Givet, när, så

Gherkins tre delar: utgångsläget, handlingen och det förväntade resultatet. Motsvarar Arrange, Act och Assert i ett xUnit-test.

*Givet en tom önskelista, när barnet skriver "Cykel", så ska listan innehålla "Cykel".*

### Scenario

Ett konkret exempel i Gherkin som beskriver en situation. Ett scenario blir ofta ett test.

*"Samma önskning två gånger räknas en gång."*

### BDD · Behaviour-Driven Development

Beteendedriven utveckling: du beskriver hur systemet ska bete sig, i ett språk alla förstår, innan du bygger. Ett steg från TDD mot samtalet med Product Owner.

*Tomten och nissarna är överens om hur leksaken ska fungera innan någon tar fram hammaren.*

---

## Estimering och flöde

### Estimering · Estimation

Att uppskatta hur stor en uppgift är innan du gör den. Du behöver inte veta exakt, bara rimligt.

*Att gissa att dockhuset är ungefär dubbelt så stort jobb som tågbanan.*

### Relativ estimering

Att jämföra uppgifter med varandra i stället för att gissa tid. Människor är bättre på "större än" än på "exakt tre timmar".

*"Dockhuset är ungefär åtta gånger så mycket jobb som att slå in ett paket."*

### Story points · Poäng

Ett tal som visar hur stor en story är: hur mycket arbete, hur krångligt och hur osäkert. **Poäng är inte timmar.**

*Storleksetiketten på paketet: S, M eller XL, men med tal.*

### Fibonacci

En talföljd där varje tal är summan av de två före: 1, 2, 3, 5, 8, 13, 21. Används i estimering för att luckorna växer med osäkerheten.

*Du väljer mellan 13 och 21 för ett jättepaket, inte mellan 14 och 15.*

### Planning poker

En lek där teamet väljer varsitt kort i hemlighet, visar samtidigt och diskuterar skillnaderna. Diskussionen är poängen.

*Nissarna lägger varsin lapp med ett tal under hatten, och lyfter hattarna samtidigt.*

### Ankring · Anchoring

När den första siffran som sägs högt styr alla andra. Planning poker motverkar det genom att alla visar samtidigt.

*Om tomten säger "det här är väl en fråga om 3" gissar alla 3.*

### Velocity · Hastighet

Antalet story points teamet brukar få **helt klara** under en sprint. Används för att planera nästa sprint, inte för att jämföra team.

*"Vi brukar hinna ungefär 20 poäng pepparkaksbak per vecka."*

### Kanban

Ett arbetssätt med en tavla där uppgifter flyttas från "Att göra" via "Pågår" till "Klart". Utan fasta sprintar, med fokus på flödet.

*Tavlan på verkstadsväggen där lapparna flyttas åt höger.*

### WIP-gräns · Work In Progress limit

En gräns för hur många uppgifter som får vara pågående samtidigt. Gör att teamet blir klara med saker innan de börjar nya.

*Max tre leksaker på arbetsbänken på en gång. Är bänken full får ingen börja något nytt.*

### Burndown

Ett diagram som visar hur mycket arbete som återstår i sprinten, dag för dag. Linjen ska sjunka mot noll.

*Högen av ouppackade paket som blir lägre för varje dag.*

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
