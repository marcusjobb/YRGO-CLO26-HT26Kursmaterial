# 🔺 Pyramiden: sortera Tomtens tolv tester

Det är tisdag 22 december och nissekontoret har fått en ny kvalitetschef: Gunilla. Hon har gått igenom verkstadens testlista, höjt på ögonbrynet och sagt en enda mening: *"Det här ser ut som en glasstrut."*

Ingen vågar fråga vad det betyder. Därför är det du som ska sortera testerna och ta reda på om hon har rätt.

![Testpyramiden byggd av presenter](../lectures/images/testpyramid_presenter.png)

> 🟢 **Nivå:** grön. Ingen kod, bara papper och penna (eller ett textdokument). Du behöver ha läst `integrationstester_och_testpyramiden.md` eller sett måndagens föreläsning. Börja med 🟢, resten är extra.

---

## Testlistan

Så här ser Tomtens tolv tester ut. Varje test är beskrivet med ord.

| Nr | Testet |
|---|---|
| 1 | Vågen får frågan `WeighInGrams("nallebjörn")` och ska svara 450. |
| 2 | Släden får en last på 700 kilo och ska svara att den inte kan lyfta. |
| 3 | Planeraren sätts ihop med den **riktiga** vågen och den **riktiga** släden och får en nallebjörn och ett tåg. |
| 4 | En önskning sparas i en riktig SQLite-databas i minnet och hämtas ut igen. |
| 5 | En robot öppnar verkstadens webbsida i en riktig webbläsare, skriver ett brev, klickar på "Skicka" och väntar på att svaret syns på skärmen. |
| 6 | `LetterService` får ett barn utan namn (en låtsas-databas står bredvid) och ska kasta `ArgumentException`. |
| 7 | `SantaChatService` får en låtsas-AI (NSubstitute) som svarar `FAILURE` och ska kasta `ChatFailedException`. |
| 8 | Nedräkningen får en fast klocka som visar 21 december och ska svara 3 dagar kvar. |
| 9 | Hela programmet startas mot en testdatabas och ringer den **riktiga** AI-tjänsten på internet. |
| 10 | `LetterService`, `SantaChatService` och `WishRepository` (SQLite i minnet) sätts ihop med en låtsas-AI, och brevet ska hamna i databasen. |
| 11 | En robot loggar in som Tomten i webbläsaren, öppnar packlistan och kollar att tre presenter syns. |
| 12 | Släden får en last på exakt 500 kilo och ska svara att den kan lyfta. |

---

## 🟢 Varv 1: de lätta sex

Sortera testerna **1, 2, 6, 7, 8 och 12** i tre högar: **unit test**, **integrationstest** eller **E2E** (hela systemet, som en användare).

**Förutsäg först**: i vilken hög hamnar flest av de sex? Skriv ner gissningen. Sedan sorterar du.

<details>
<summary>Lösningsförslag</summary>

Alla sex är **unit tests**. De testar en liten bit (en metod eller en klass), och grannarna är antingen inte med alls (1, 2, 8, 12) eller låtsas (6, 7).

Notera 6 och 7: de har en låtsasdel bredvid sig, och det är just det som gör dem till unit tests. När grannen är låtsas testar du bara din egen klass.

</details>

---

## 🟢 Varv 2: sömmarna

Sortera nu **3, 4 och 10**. Det här är lite klurigare.

1. Vilken hög hamnar de i?
2. Vad är **riktigt** i varje test, och vad (om något) är låtsas?

<details>
<summary>Lösningsförslag</summary>

Alla tre är **integrationstester**.

- **3:** två riktiga klasser (vågen och släden) tillsammans, ingenting är låtsas. Det är testet som hittade enhetsbuggen i måndagens föreläsning.
- **4:** koden mot en riktig databas (SQLite i minnet). Klassen och databasen är riktiga, och det är sömmen mellan dem som testas.
- **10:** tre riktiga klasser och en riktig databas, men AI:n är låtsas. Det är okej: AI:n lämnar huset (nätverk, kostnad, slump), så den är den enda delen vi byter ut.

Du kan ha svarat att 10 "nästan är E2E" eftersom så mycket är riktigt. Det är en rimlig tanke, men E2E betyder att man går in genom **användarens dörr** (webbsidan, knappen, kommandot), och här anropar testet koden direkt.

</details>

---

## 🟢 Varv 3: dörrarna

Sortera till sist **5, 9 och 11**.

1. Vilken hög hamnar de i?
2. Ett av dem har ett extra problem som de andra inte har. Vilket, och varför?

<details>
<summary>Lösningsförslag</summary>

Alla tre är **E2E-tester** (end-to-end): de går igenom hela systemet, som en användare eller som hela programmet skulle göra.

Test **9** har det extra problemet: det ringer den **riktiga AI-tjänsten**. Då är testet beroende av internet, av att tjänsten är uppe, av vad den kostar och av att den svarar *något likartat* varje gång. Det är en perfekt kandidat för att bli ett **flaky test**. Ett bättre sätt är att låtsas just AI-delen även i ett E2E-test.

</details>

---

## 🟢 Varv 4: Gunillas glasstrut

Räkna hur många tester du har i varje hög (de tre varven ovan ger dig svaret). Fyll i:

| Hög | Antal | Andel av tolv |
|---|---|---|
| Unit tests | | |
| Integrationstester | | |
| E2E | | |

Svara sedan på två frågor med egna ord:

1. Har Gunilla rätt? Är det här en glasstrut? Varför eller varför inte?
2. Vilken hög skulle du vilja ha **fler** tester i, och vilken **färre**?

<details>
<summary>Lösningsförslag</summary>

| Hög | Antal | Andel |
|---|---|---|
| Unit tests | 6 | hälften |
| Integrationstester | 3 | en fjärdedel |
| E2E | 3 | en fjärdedel |

1. Det är **ingen glasstrut**: den har fler unit tests än något annat, och det är det en pyramid ska ha. Men den är lite **för spetsig upptill**: en fjärdedel E2E är mycket för tester som är långsamma och sköra. Gunilla hade en poäng ändå: att test 9 ringer en riktig AI är den typen av detalj som sakta bygger en strut.
2. Fler unit tests på gränsvärden (test 12 finns, men var är 499 och 501 kilo?), och färre E2E. Test 9 kan bli ett integrationstest med låtsas-AI. Det finns inget enda rätt svar här, så har du resonerat annorlunda och motiverat det är det också ett bra svar.

</details>

---

## 🟡 Varv 5: vad saknas?

Tänk på hela verkstaden: våg, släde, brev, databas, nedräkning, chatt. Skriv **tre nya tester** i en lista, med ett i varje hög. Ge varje test en mening som beskriver det (som i tabellen ovan), och förklara varför det hör hemma just där.

<details>
<summary>Lösningsförslag</summary>

Några exempel, men det finns många bra:

- **Unit:** nedräkningen på julafton själv (24 december) ska svara 0. Gränsvärde, snabbt, billigt.
- **Integration:** två brev från samma barn sparas som två önskningar. Det prövar att repositoryt och tjänsten samarbetar.
- **E2E:** en robot skickar ett brev och kollar att en nissa får det på packlistan. Det är dyrt, så bara en.

</details>

---

## 🔴 Varv 6: glasstruten på riktigt

Ett annat team har ett projekt med **4 unit tests, 12 integrationstester och 60 E2E-tester**. Kör hela sviten tar 45 minuter, och ungefär var tionde körning är röd utan att någon ändrat något.

Skriv en kort rapport (fem till tio meningar) till teamet:

1. Vad är det för form på deras pyramid?
2. Varför blir det röda utan anledning?
3. Vad skulle du göra **först** för att få det bättre?

<details>
<summary>Lösningsförslag</summary>

1. En **glasstrut** (en upp- och nedvänd pyramid): få unit tests, många E2E.
2. E2E-tester går igenom många delar: webbläsare, nätverk, databas, tider. Varje del kan ha en dålig dag, och då blir testet rött utan att koden är fel. Det är flaky tests, och ju fler E2E-tester desto mer slump.
3. Ett bra första steg är att välja de **fem** viktigaste användarresorna och behålla E2E-tester för dem. Resten skrivs om till unit tests eller integrationstester, med låtsas-delar för det som lämnar huset. Då går sviten från 45 minuter till några minuter. Har du valt ett annat första steg och motiverar det är det också bra.

</details>

---

## Och sedan då?

Har du gjort varv 1 till 4 har du gjort tisdagens pyramidövning. Fortsätt gärna med `tomtens_rullband_integrationstest.md`, där du skriver integrationstestet på riktigt.

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
