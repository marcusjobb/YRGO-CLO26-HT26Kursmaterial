# Övningsfrågor: vecka 52, integrationstester och testpyramiden

Elva frågor på det vi gör på måndagen: integrationstester, testpyramiden, testdatabas, testtäckning och flaky tests. Fundera först, klicka sedan på **Visa svar och förklaring**.

Fel svar är också bra: förklaringarna visar varför de andra alternativen lockar.

---

## Fråga 1 — Pyramidens lager

Ett test skapar en databas i minnet, kör både tjänst och databaskod och kontrollerar att en rad har sparats. Vilket lager i pyramiden hör det till?

A) Unit tests

B) Manuella tester

C) Integrationstester

D) Pepparkakslagret 🍪


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: C**

**A)** Ett unit test prövar en liten bit isolerat. Här körs flera delar tillsammans.

**B)** Testet körs automatiskt och kräver ingen människa.

**C)** Rätt. Flera riktiga delar körs ihop utan användargränssnitt.

**D)** Det finns inget sådant lager i pyramiden.

</details>

---

## Fråga 2 — Flaky tests

Ett test är grönt vissa körningar och rött andra, utan att koden har ändrats. Vad kallas det?

A) Ett regressionstest som körs om efter ändringar

B) Ett överanpassat test skrivet för koden

C) Ett så kallat tomtetest för jultid 🎅

D) Ett flaky test, alltså ett opålitligt test


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: D**

**A)** Ett regressionstest körs om för att se att gammalt fortfarande fungerar. Det kan vara fullt stabilt.

**B)** Överanpassning handlar om kod som skrivits bara för att just de testerna ska bli gröna.

**C)** Ingen sådan sort finns.

**D)** Rätt. Resultatet varierar utan att koden ändrats, och därför går det inte att lita på.

</details>

---

## Fråga 3 — Integrationstest

Vad skiljer ett integrationstest från ett unit test?

A) Det kör flera riktiga delar tillsammans, till exempel kod och databas

B) Det körs bara av kunden efter att systemet har levererats

C) Det räknas som integrationstest bara om det tar över en timme 🐌

D) Det använder alltid fler låtsasdelar än ett unit test


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: A**

**A)** Rätt. Ett unit test isolerar en liten bit, ett integrationstest prövar att delarna fungerar tillsammans.

**B)** Det beskriver ett acceptanstest. Integrationstester skriver och kör utvecklaren själv, ofta vid varje bygge.

**C)** Körtiden avgör inte vilken sorts test det är. Det är vad som testas ihop som avgör.

**D)** Tvärtom. I ett integrationstest använder man så få låtsasdelar som möjligt, annars testas ingen helhet.

</details>

---

## Fråga 4 — Testtäckning

Testtäckningen i ett projekt är 100 %. Vad vet du då säkert?

A) Att testerna aldrig kommer att bli röda 🛡️

B) Att varje rad kod har körts minst en gång

C) Att koden inte innehåller några buggar

D) Att alla gränsvärden i koden är testade


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: B**

**A)** Testerna blir röda när koden ändras fel, oavsett täckning.

**B)** Rätt. Täckning mäter vilken kod som körts, inte om resultatet var rätt.

**C)** Kod kan köras utan att resultatet kontrolleras, och buggar kan ligga i fall som ingen tänkt på.

**D)** En rad kan köras med ett värde långt från gränsen. Då är raden täckt men gränsen otestad.

</details>

---

## Fråga 5 — Oberoende tester

Varför ska varje integrationstest få en egen, ny och tom databas?

A) Resultatet ska inte bero på vilka tester som körts före

B) Tomma databaser är mer rättvisa mot alla testerna 😇

C) xUnit tillåter inte att två tester använder samma databas

D) En tom databas gör att testet går snabbare än ett unit test


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: A**

**A)** Rätt. Delat tillstånd mellan tester ger resultat som skiftar med körordningen.

**B)** Rättvisa har inget med saken att göra. Det handlar om att testerna inte ska påverka varandra.

**C)** xUnit har ingen sådan regel. Skälet är att testerna ska vara oberoende.

**D)** Ett integrationstest är normalt långsammare än ett unit test. Den tomma databasen handlar om pålitlighet.

</details>

---

## Fråga 6 — Vad saknas?

Alla unit tests är gröna, men programmet ger fel svar när del A och del B körs ihop. A skickar belopp i ören och B förväntar sig kronor. Vilket test hade hittat felet?

A) Fler unit tests på A, med fler gränsvärden

B) Ett integrationstest som kör A och B tillsammans

C) Ett test som bara körs på julafton 🎄

D) Ett stresstest med tusentals samtidiga användare


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: B**

**A)** A och B är rätt var för sig. Fler tester på en enda del hittar inte ett missförstånd mellan två delar.

**B)** Rätt. Felet ligger i mötet mellan delarna. Det syns först när båda körs ihop.

**C)** Datumet har ingen betydelse för felet. Felet finns varje dag.

**D)** Ett stresstest mäter belastning. Det säger inget om delarna förstår varandras enheter.

</details>

---

## Fråga 7 — Låtsasdelar

Ett integrationstest kör chatt-koden och en riktig databas. Vilken del är mest rimlig att ersätta med en låtsasdel?

A) Alla delar, så att testet blir så snabbt som det går att få 🏎️

B) Koden som sparar svaret, eftersom det är just den som testas

C) AI-tjänsten på internet, som är långsam och svarar olika varje gång

D) Databasen, eftersom den alltid är för långsam att starta upp


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: C**

**A)** Då blir det ett unit test, och mötet mellan delarna testas aldrig.

**B)** Ersätter du koden som ska testas testar du ingenting. Det är just den som ska köras på riktigt.

**C)** Rätt. Man ersätter det som lämnar huset och är oförutsägbart, och behåller det som ska testas ihop.

**D)** En databas i minnet startar på millisekunder, och den är en av delarna som ska testas ihop med koden.

</details>

---

## Fråga 8 — Testpyramiden

Varför har testpyramiden många unit tests i botten och få end-to-end-tester i toppen?

A) Unit tests hittar alla sorters fel, så övriga tester behövs knappt

B) Botten är snabb och billig att köra, toppen är långsam och dyr

C) Formen valdes för att en pyramid ser stabil ut på bild 🔺

D) End-to-end-tester får bara skrivas av särskilda testare


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: B**

**A)** Unit tests hittar inte fel i mötet mellan delar. Därför finns lagren ovanför.

**B)** Rätt. Pyramiden handlar om kostnad och hastighet. Det som går fort och är billigt skriver man många av.

**C)** Formen visar hur många tester av varje sort som är rimligt. Utseendet är en följd av det.

**D)** Ingen sådan regel finns. Vem som skriver testet har inget med lagrens storlek att göra.

</details>

---

## Fråga 9 — Flaky tests

En metod räknar dagar till julafton med DateTime.Now, och testet blir rött varje år den 25 december. Vad är bästa lösningen?

A) Ta bort testet helt, eftersom tid inte går att testa

B) Skriv om testet så att det bara körs under tiden före jul

C) Be tomten stoppa tiden varje år den 25 december ⏰

D) Ge klassen en klocka utifrån så att testet bestämmer datumet


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: D**

**A)** Tid går att testa om klockan skickas in utifrån, på samma sätt som andra beroenden.

**B)** Då finns det inget skydd resten av året, och testet är fortfarande beroende av klockan.

**C)** Det går inte, och det löser inte att testet beror på en yttre faktor.

**D)** Rätt. Då hänger inte resultatet på datorns klocka, och testet blir likadant varje dag.

</details>

---

## Fråga 10 — Testdatabas

Varför är en SQLite-databas i minnet ett vanligt val för integrationstester?

A) Den startar snabbt, kräver ingen installation och försvinner när testet är klart

B) Den sparar data för alltid, så nästa test kan fortsätta där det förra slutade

C) Den är exakt samma databas som i produktion, så inga skillnader kan finnas

D) Den fungerar bara om koden inte har några tabeller 📭


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: A**

**A)** Rätt. Det gör testet snabbt, enkelt att köra överallt och rent efter sig.

**B)** Tvärtom. Varje test ska börja på en tom databas och inte bero på något annat test.

**C)** Produktion använder ofta en annan databas. Fördelen är snabbhet och enkelhet, inte likhet.

**D)** Tabeller skapas som vanligt. Skillnaden är bara var datan ligger.

</details>

---

## Fråga 11 — End-to-end

Vad är ett end-to-end-test?

A) Ett test som skrivs först när projektet är avslutat

B) Ett test som körs från ena änden av kontoret till den andra 🏃

C) Ett test som kör hela appen från början till slut

D) Ett test som bara kontrollerar den sista metoden i en kedja


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: C**

**A)** När testet skrivs avgör inte sorten. Ett end-to-end-test kan skrivas under hela projektet.

**B)** Ordet 'end' syftar på kedjans ändar, inte på lokalen.

**C)** Rätt. Det prövar hela kedjan, från det användaren gör till det som händer längst bak.

**D)** Det vore ett unit test av en metod, inte ett test av hela flödet.

</details>

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
