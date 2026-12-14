# Övningsfrågor: vecka 51, Scrum, user stories och Gherkin

Tolv frågor på det vi gör i vecka 51: roller och ritualer i Scrum, user stories, Gherkin, estimering och velocity. Fundera först, klicka sedan på **Visa svar och förklaring**.

Fel svar är också bra: förklaringarna visar varför de andra alternativen lockar.

---

## Fråga 1 — Gherkin

Ett scenario beskriver att ett paket läggs i kundvagnen. Vilken rad hör hemma under Given?

A) Användaren klickar på knappen Lägg i kundvagn

B) Kundvagnen är tom och paketet finns i lager

C) Kundvagnen visar ett paket och summan 100 kronor

D) Tomten kliar sig i skägget och funderar länge 🤔


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: B**

**A)** Det är en handling, och handlingar hör hemma under When.

**B)** Rätt. Given beskriver startläget, det som redan gäller innan något händer.

**C)** Det är resultatet man vill kontrollera, alltså Then.

**D)** Det är ingen del av systemets tillstånd, och går inte att kontrollera.

</details>

---

## Fråga 2 — Use case och user story

Vad skiljer ett use case från en user story?

A) Ett use case används bara av Scrum, en story bara av Kanban

B) Ett use case är en sorts julklapp som bara kunder får 🎁

C) Ett use case beskriver stegen, aktörerna och alternativa vägar mer i detalj

D) En user story är alltid längre än ett use case, med fler sidor


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: C**

**A)** Båda kan användas i olika arbetssätt, och ingen av dem tillhör bara ett.

**B)** Ha ha, nej. Det är en beskrivning av hur någon använder systemet.

**C)** Rätt. En user story är en kort påminnelse om ett behov. Ett use case går igenom flödet steg för steg.

**D)** Tvärtom. Storyn är kort, ofta bara en eller två meningar.

</details>

---

## Fråga 3 — Sprint review

Vad visas på en sprint review, och för vem?

A) En lista med alla buggar, för teamet internt, så att de kan skämmas

B) Det som blev klart i sprinten, visat för intressenter som ger sin åsikt

C) En film om julgranen som växer, för alla tomtar 🎄

D) En plan för nästa år, för styrelsen, som ska godkänna den


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: B**

**A)** Det är ingen skampåle. Review visar fungerande resultat och är öppen för intressenter.

**B)** Rätt. Review handlar om att visa något som fungerar och få återkoppling medan det går att ändra.

**C)** Fin film, men review visar fungerande programvara, inte bakgrundsbilder.

**D)** Review visar det som gjorts i just den sprinten, inte en långtidsplan.

</details>

---

## Fråga 4 — INVEST

En story lyder: Som tomte vill jag ha ett komplett logistiksystem för hela julafton. Vilken INVEST-bokstav bryter den mest mot?

A) I, Independent: den kan inte levereras utan några andra stories

B) E, Eftersmak: den smakar inte gott i munnen 🍬

C) S, Small: den är för stor och behöver delas upp i flera små stories

D) V, Valuable: den ger ingen nytta för tomten


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: C**

**A)** Beroenden kan vara ett problem, men här är det storleken som sticker ut mest.

**B)** INVEST handlar om hur väl en story är formad, inte om smak. E står för Estimable.

**C)** Rätt. En story som inte ryms i en sprint ska delas upp, annars går den inte att uppskatta eller bli klar med.

**D)** Nytta finns, tomten vill ju ha logistik. Det är omfånget som är fel.

</details>

---

## Fråga 5 — Roller i Scrum

Vem bestämmer i vilken ordning sakerna i produktbacklogen ska göras?

A) Renarna röstar med hovarna, och flest hovar vinner 🦌

B) Product Owner, som vet vad som är mest värdefullt för kunden

C) Scrum Master, som leder alla möten och styr arbetsordningen

D) Utvecklarna, som väljer det som känns roligast att koda


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: B**

**A)** Ha ha, nej. Ordningen är inte en omröstning, den ägs av en roll.

**B)** Rätt. Product Owner äger ordningen i backlogen och väger värde mot kostnad.

**C)** Scrum Master hjälper teamet att följa arbetssättet och tar bort hinder. Prioriteringen av backlogen är inte hens uppgift.

**D)** Teamet bestämmer hur arbetet görs och hur mycket som ryms i sprinten, men inte vad som är viktigast för kunden.

</details>

---

## Fråga 6 — Sprint

En sprint är slut, men två stories hann inte bli klara. Vad gör ett Scrum-team normalt?

A) Förlänger sprinten tills allt är klart, så att ingen blir besviken

B) Räknar dem som klara ändå, eftersom det mesta var gjort

C) Gömmer dem i en mapp som heter Senare och hoppas att ingen märker det 📦

D) Lämnar tillbaka dem till backlogen, och Product Owner prioriterar om dem


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: D**

**A)** En sprint har fast längd. Förlänger man den förlorar man rytmen och hela poängen med att mäta.

**B)** Halvklart är inte klart. Då visar tavlan och velocity något som inte stämmer.

**C)** Det går inte att dölja. Backlogen är öppen för alla och är till för just det som återstår.

**D)** Rätt. En sprint har fast längd. Det som inte blev klart räknas inte som levererat och får ta nästa plats i kön.

</details>

---

## Fråga 7 — Retrospective

Ett team har just avslutat en sprint. Vilken fråga hör hemma på retrospektivet?

A) Vad gick bra och vad ska vi göra annorlunda i vårt sätt att jobba?

B) Hur många pepparkakor åt Tomten under julstöket? 🎅

C) Vem i teamet gjorde flest misstag den här gången?

D) Vilken ny funktion ska vi visa för kunden nästa vecka?


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: A**

**A)** Rätt. Retrospektivet handlar om arbetssättet, så att nästa sprint blir lite bättre än den förra.

**B)** Kul siffra, men den förbättrar inget i teamets sätt att jobba.

**C)** Retrospektivet söker förbättringar i processen, aldrig syndabockar.

**D)** Det hör till sprint review och planering. Retron handlar om hur teamet jobbar.

</details>

---

## Fråga 8 — User stories

Vilken är den bäst formulerade user storyn?

A) Som tomte vill jag ha en jättefin app med glitter överallt ✨

B) Systemet ska vara snabbt och användarvänligt för alla tomtar

C) Skapa tabellen Paket i databasen och lägg till kolumnen By

D) Som tomte vill jag se paketen per by, så att jag packar släden i rätt ordning


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: D**

**A)** Det finns en roll, men ingen anledning och inget som går att kontrollera.

**B)** Det går inte att testa. Vad är snabbt, och för vem? Det saknas både roll och mål.

**C)** Det är en teknisk uppgift. Storyn ska beskriva värdet för någon, inte hur det byggs.

**D)** Rätt. Den har en roll, ett önskemål och en anledning, och går att testa.

</details>

---

## Fråga 9 — Daily scrum

Vad är det främsta syftet med den dagliga stand-up-träffen?

A) Att teamet synkar sig, ser hinder tidigt och planerar dagen tillsammans

B) Att Scrum Master fördelar nya uppgifter åt var och en

C) Att alla rapporterar sin arbetstid till chefen

D) Att alla sitter ner och äter pepparkakor i en timme 🍪


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: A**

**A)** Rätt. Det är teamets egen träff, kort och till för att hjälpas åt, inte för att rapportera uppåt.

**B)** Teamet väljer själva sina uppgifter. Scrum Master delar inte ut arbete.

**C)** Det är inget rapportmöte. Träffen är teamets, inte chefens.

**D)** Träffen är kort och står för sig själv. Det är en synkning, inget fika.

</details>

---

## Fråga 10 — Velocity

Ett lag har klarat 20, 22 och 18 story points de tre senaste sprintarna. Hur används det bäst?

A) Som ett betyg på varje utvecklare, så att man ser vem som är bäst

B) Som ett krav: nästa sprint måste vara minst 22, annars blir det straff

C) Som tomtens skostorlek, för den är ungefär lika stor 👞

D) Som en grov uppskattning av hur mycket som ryms i nästa sprint, cirka 20 poäng


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: D**

**A)** Velocity mäter teamets takt, inte enskilda personer, och ska aldrig jämföras mellan lag eller personer.

**B)** Siffran är en uppskattning. Pressas den uppåt börjar lagen blåsa upp sina estimat.

**C)** Skostorlek säger inget om hur mycket arbete ett team hinner med.

**D)** Rätt. Velocity är historik som hjälper planeringen. Den är ett riktmärke, inget löfte.

</details>

---

## Fråga 11 — Gherkin

Varför är det en fördel att skriva Gherkin-scenarier innan koden byggs?

A) De blir ett gemensamt, testbart språk mellan kund och utvecklare om vad som är klart

B) De gör att koden går snabbare att köra när programmet startar

C) De ersätter behovet av att testa koden över huvud taget

D) De bevisar att tomten bor på Nordpolen och inte på Island 🧊


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: A**

**A)** Rätt. Scenariot visar i klartext vad som ska gälla, och kan senare bli ett automatiskt test.

**B)** Gherkin är en beskrivning av beteende och påverkar inte körhastigheten.

**C)** De beskriver vad som ska testas, men något måste fortfarande köra och kontrollera det.

**D)** Gherkin handlar om systemets beteende, inte om var tomten bor.

</details>

---

## Fråga 12 — Planning poker

I planning poker visar ett lag 2, 3, 3 och 13 för samma story. Vad är det klokaste nästa steget?

A) Man tar medelvärdet och går vidare utan att prata mer

B) Man stryker högsta kortet, eftersom det ser konstigt ut

C) Den som visade 13 och den som visade 2 förklarar sina skäl, och sedan röstar alla igen

D) Man singlar slant med en pepparkaksslant och accepterar resultatet 🪙


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: C**

**A)** Då förloras det viktiga: varför bedömningarna skilde sig åt.

**B)** Det högsta kortet kan just vara den som sett den dolda risken.

**C)** Rätt. Stora skillnader betyder ofta att någon sett en risk eller missat något, och samtalet är hela poängen.

**D)** Estimering ska bygga på förståelse, inte slump.

</details>

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
