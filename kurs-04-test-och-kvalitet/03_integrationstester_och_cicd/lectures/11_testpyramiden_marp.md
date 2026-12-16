---
marp: true
theme: nion-dark
paginate: true
footer: "© 2025–2026 Nion Education. Får inte användas av andra skolor utan tillstånd."
---

<!-- _class: title -->

# 🔺 Testpyramiden

Hur många tester, och av vilken sort?

Marcus Ackre Medina · YRGO · CLO26

![w:520 En pyramid av presentpaket med nissar som klättrar](images/testpyramid_presenter.png)

---

## Nisse Kajsa har en plan

**Nisse Kajsa:** Jag testar allt på riktigt! Jag lastar släden, flyger en runda över byn och räknar presenterna.

**Tomten:** Hur lång tid tar ett sådant test?

**Nisse Kajsa:** Fyrtio minuter. Plus snö.

**Tomten:** Och hur många tester har du tänkt skriva?

**Nisse Kajsa:** Hundra! 💪

![w:380 Kalender med många dagar överkryssade](images/kalender_jul.png)

---

## 🙋 Skrik om du kan svaret

Hundra tester. Fyrtio minuter vardera.

**Hur lång tid tar det att köra alla?**

Skriv i chatten. Svar på nästa bild.

*Tips: det finns 60 minuter på en timme.* ⏱️

---

## Räkna med

100 tester × 40 minuter = **4 000 minuter**.

4 000 / 60 = **66 timmar och 40 minuter**.

Det är nästan **tre dygn**. Till **en** körning.

**Tomten:** Det är 21 december. Julafton är om tre dagar.

**Nisse Kajsa:** ...då hinner jag köra dem en gång. Om jag inte sover.

**Tomten:** Vad händer när du ändrar en rad? 😬

---

## Cliffhangern

Kajsas tester är bra. De testar **hela vägen**.

Men de är **långsamma**, **dyra** och går sönder av helt andra saker (snöstorm, en trött ren).

*Så hur många tester av varje sort ska man ha?*

Det finns en bild som svarar på det.

![w:380 Tomten som tittar förskräckt på kalendern](images/tomte_vettskramd.png)

---

## Tre sorters tester

| Sort | Testar | Exempel i verkstaden |
|---|---|---|
| **Enhetstest** | en liten del | vågen: väger nallen 450 gram? |
| **Integrationstest** | flera delar ihop | vågen + släden: får nalle och tåg plats? |
| **End-to-end** | hela systemet, som användaren | lasta släden, flyga hela rutten |

Ju längre ner, desto **snabbare**, **billigare** och **stabilare**.

---

## Pyramiden

![w:700 Pyramid byggd av presentpaket, många små längst ner och ett stort överst](images/testpyramid_presenter.png)

**Många** små längst ner. **Några** i mitten. **Få** överst.

---

## 📖 Varifrån kommer pyramiden?

Det berättas att idén kommer från **Mike Cohn**, som beskrev den i boken *Succeeding with Agile* (2009).

Hans pyramid har tre lager: **enhetstester**, **servicetester** och **UI-tester** (de som styr ett användargränssnitt).

Han skrev att mittenlagret ofta **glöms bort**. Många hoppar rakt från små tester till stora.

Vi kallar mittenlagret **integrationstester**.

<!-- Källa (kontrollerad med WebSearch 2026-12-15): Martin Fowler, "Test Pyramid" (https://www.martinfowler.com/bliki/TestPyramid.html) och Mountain Goat Software, "The Forgotten Layer of the Test Automation Pyramid" (https://www.mountaingoatsoftware.com/agile/the-forgotten-layer-of-the-test-automation-pyramid). Boken är från 2009. Några källor säger att idén togs fram redan 2003, därför "det berättas". -->

---

## 🙋 Skrik om du kan svaret

Vilken nivå är det?

1. Ett test som kollar att `Weigh("tåg")` ger 1200
2. Ett test där en robot klickar sig igenom hela chatboxen i en webbläsare
3. Ett test som kör `LetterService` mot en riktig databas
4. Ett test som kollar att tomma namn ger `ArgumentException`

*A, B eller C: enhet, integration eller end-to-end?* Svar på nästa bild.

---

## Svar

1. **Enhetstest.** En liten del, inga andra delar inblandade.
2. **End-to-end.** Hela systemet, som en användare ser det.
3. **Integrationstest.** Flera riktiga delar (tjänst och databas) tillsammans.
4. **Enhetstest.** En metod, en regel.

Känns någon halvt mellan två nivåer? Bra. Gränserna är **suddiga**, och det är inte en tävling om etiketter.

![w:320 Detektiv-Tomten med förstoringsglas](images/detektiv_tomte.png)

---

## Varför ser pyramiden ut så?

| | Enhet | Integration | End-to-end |
|---|---|---|---|
| Tid per test | millisekunder | tiotals ms | sekunder till minuter |
| Går sönder av | din kod | din kod + kopplingen | allt möjligt |
| När det blir rött | du vet **var** | du vet **ungefär** | du vet **att** något är fel |

*Storleksordningar för att visa idén, inga mätvärden.*

---

## Och vår verkstad?

Efter v.50 och v.51 har vi ungefär så här:

- **11** enhetstester ✅
- **0** integrationstester 😬
- **0** end-to-end

Det är ingen pyramid. Det är en **stolpe**.

![w:340 Tomten som tittar på en lång smal stapel av paket](images/tomte_fel_present.png)

---

## 🎤 Citat för dagen

> **"We Are Never Ever Getting Back Together"**
> Taylor Swift, *Red* (2012)

Så säger Tomten om testet som tog **fyrtio minuter** och gick sönder av en snöstorm. ❄️

*Slutsats: håll de stora testen få.*

<!-- Källa: låttiteln "We Are Never Ever Getting Back Together", Taylor Swift, album Red (2012), singel 13 aug 2012 (kontrollerad med WebSearch, Wikipedia: https://en.wikipedia.org/wiki/We_Are_Never_Ever_Getting_Back_Together). Bara titeln citeras, ingen låttext. -->

---

## 🍰 Marcus tips

Du smakar på kladdkakesmeten **hela tiden**. Det kostar ingenting och går på en sekund. (Enhetstester.)

Du provbakar **en liten kaka** ibland för att se att ugnen funkar. (Integrationstest.)

Du bjuder hela släkten på **hela kalaset** en gång, innan stora dagen. (End-to-end.)

Du bakar **inte** hundra kakor för att kolla om det är för lite salt.

![w:320 Nissar vid en tavla med färdiga uppgifter](images/scrumtavla_nissar.png)

---

## 🧠 Fundera själv

Tänk på er chatbox:

- Hur många **små** tester har ni skrivit?
- Finns det **något** test som sätter ihop flera riktiga delar?
- Om ni bara hinner skriva **ett** integrationstest: vilka två delar ska det koppla ihop?

Nästa föreläsning: vi skriver det första. 🧩
