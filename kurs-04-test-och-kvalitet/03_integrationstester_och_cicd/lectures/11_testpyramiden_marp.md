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

## Nisse Kajsa vill testa allt på riktigt

Hon lastar släden, flyger en runda över byn och räknar presenterna.

Ett sådant test tar **40 minuter**. Hon tänker upprepa testet **hundra** gånger. 💪

---

## 🙋 Skrik om du kan svaret

**Hur lång tid tar det att köra alla?** Svar på nästa bild.

*(Tips: 60 minuter på en timme.)*

---

## Räkna med

100 × 40 minuter = **4 000 minuter** = **66 timmar och 40 minuter**.

Nästan **tre dygn**. Till **en** körning.

Och när du ändrar en enda rad? Då får hon börja om. 😬

Hennes tester är bra, men **långsamma**, **dyra** och de går sönder av helt andra saker (snöstorm, en trött ren).

![w:340 Nissen som tittar förskräckt på en kalender med tre överkryssade dygn](images/nisse_tre_dygn.png)

---

## Tre sorters tester

| Sort | Testar | I verkstaden |
|---|---|---|
| **Enhetstest** | en liten del | väger nallen 450 gram? |
| **Integrationstest** | flera delar ihop | får nalle och tåg plats på släden? |
| **End-to-end** | hela systemet, som användaren | lasta släden och flyga hela rutten |

Ju längre ner, desto **snabbare**, **billigare** och **stabilare**.

---

## Pyramiden

![w:620 Pyramid byggd av presentpaket, många små längst ner och ett stort överst](images/testpyramid_presenter.png)

**Många** små längst ner. **Några** i mitten. **Få** överst.

---

## 🙋 Skrik om du kan svaret

Enhet, integration eller end-to-end?

1. `Weigh("tåg")` ger 1200
2. En robot klickar sig igenom hela chatboxen i en webbläsare
3. `LetterService` körs mot en riktig databas
4. Ett tomt namn ger `ArgumentException`

Svar på nästa bild.

---

## Svar

1. **Enhet.** En liten del.
2. **End-to-end.** Hela systemet.
3. **Integration.** Riktiga delar ihop.
4. **Enhet.** En metod, en regel.

Känns något halvt mellan två nivåer? Bra. Gränserna är **suddiga**, och det är ingen tävling om etiketter.

---

## Och vår verkstad?

- **11** enhetstester ✅
- **0** integrationstester 😬
- **0** end-to-end

Det är ingen pyramid. Det är en **stolpe**.

![w:340 En vinglig stolpe av paket, bredvid en tom pyramid](images/paketstolpe.png)

---

## 🍰 Marcus tips

Du smakar på kladdkakesmeten **hela tiden**. Det kostar ingenting. (Enhetstest.)

Du provbakar **en liten kaka** ibland för att se att ugnen funkar. (Integrationstest.)

Du bjuder hela släkten på **hela kalaset** en gång, innan stora dagen. (End-to-end.)

Du bakar **inte** hundra kakor för att kolla om det är för lite salt.

---

## 🧠 Fundera själv

I er chatbox:

- Hur många **små** tester har ni?
- Finns det **något** test som sätter ihop flera riktiga delar?

Hinner ni bara **ett** integrationstest: vilka två delar ska det koppla ihop? Nästa: vi skriver det. 🧩
