---
marp: true
theme: nion-dark
paginate: true
footer: "© 2025–2026 Nion Education. Får inte användas av andra skolor utan tillstånd."
---

<!-- _class: title -->

# Måndag vecka 52

**När delarna möts: integrationstester och testpyramiden**

21 december · online · YRGO · CLO26

![w:520 Tomten och två nissar står bredvid en släde som inte vill lyfta](images/slade_lyfter_inte.png)

---

## 🎄 3 dagar till julafton

Alla era enhetstester är gröna. Grattis! 🎉

Men släden lyfter inte.

Idag handlar det om det som händer **mellan** delarna: testerna som sätter ihop riktiga delar och ser om de förstår varandra.

![w:380 En nisse som provsmakar kladdkaksmet](images/nisse_lon.png)

---

## Agenda

1. Repetition: onsdagen och läxan (15 min)
2. 🛷 **Helheten:** alla tester gröna, ändå fel (kodfri)
3. 🔺 **Testpyramiden:** vilka tester, och hur många
4. 🧩 **Integrationstest i praktiken:** riktiga delar ihop
5. 🗄️ **Testa mot databas:** SQLite i minnet
6. 🧮 **Testtäckning och flaky tests**
7. Backspegel (15 min)

> Vi är online idag. Kameran får vara av, men chatten och rösten är på. 🎧

---

## Repetition (15 min)

Sex snabba frågor från onsdagen och läxan *Mocka Tomtens lista*. **Fundera först**, svar på nästa bild.

1. Varför går det inte att enhetstesta en klass som gör `new HttpClient()` inuti sig själv?
2. Vad är ett **interface**, med egna ord?
3. Vad gör `Substitute.For<IChatClient>()` och vad gör `.Returns(...)`?
4. Vad är **Dependency Injection**?
5. Vad betyder `Received(1)` i ett test?
6. Läxan: vilket varv i *Mocka Tomtens lista* var knepigast, och varför?

---

## Svar

1. Klassen har **låst fast** sig vid den riktiga tjänsten. Testet skulle ringa på riktigt: långsamt, dyrt och olika varje gång.
2. Ett **kontrakt**: det säger *vad* som ska gå att göra, inte *hur*.
3. Den bygger en **låtsasdel** åt dig. `.Returns(...)` bestämmer vad den svarar.
4. Att **ta emot** det du behöver i konstruktorn i stället för att bygga det själv.
5. Att låtsasdelen ska ha blivit anropad **exakt en gång**.
6. Inget fel svar. Berätta vilket varv och vad som fastnade. 🎅

![w:340 Santa med en lång önskelista](images/onskelista.png)

---

## Dagens ämnen

Onsdagens delar (interface, mock, DI) gjorde koden **testbar**. Idag sätter vi ihop delarna på riktigt.

- **10:** [🛷 Helheten: alla tester gröna, ändå fel](10_helheten_marp.md)
- **11:** [🔺 Testpyramiden](11_testpyramiden_marp.md)
- **12:** [🧩 Integrationstest i praktiken](12_integrationstest_i_praktiken_marp.md)
- **13:** [🗄️ Testa mot databas (SQLite i minnet)](13_testa_mot_databas_marp.md)
- **14:** [🧮 Testtäckning och flaky tests](14_testtackning_och_flaky_tests_marp.md)

![w:360 Nissar vid en scrumtavla](images/scrumtavla_nissar.png)

---

## Så hänger det ihop med inlämningen

Er chatbox (Inlämning 1) har flera delar: chatten, historiken, kanske en lagring.

- Enhetstester visar att **varje del** är rätt.
- Integrationstester visar att delarna **förstår varandra**.

Bra gruppinlämning har **båda**. Kodkvalitet och verktyg kommer mån 4 jan, men en pyramid med bara en nivå räknas inte som en teststrategi.

---

## Övningar (tisdag 22 dec)

Alla börjar med 🟢. Börja där. Ni gör dem själva, i er egen takt.

- 🟢 **Pyramiden:** sortera testerna (ingen kod)
- 🟢 **Tomtens rullband:** skriv ert första integrationstest
- 🟡 **Testa mot SQLite i minnet**
- 🟡 **Jaga det flaky testet**
- 🟢 **Läxa före tentan:** kodkvalitet och komplexitet (läsning, termerna finns i termlistan)

Filerna ligger i `exercises/`, se veckans lista i portalen.

---

## Backspegel (15 min)

**Skriv själv först** (3 minuter), utan att fråga grannen:

1. Vad är skillnaden mellan ett **enhetstest** och ett **integrationstest**?
2. Varför mockar man **bara kanten** i ett integrationstest?
3. Varför ska varje test få **en egen, ny databas**?
4. Vad betyder det att ett test är **flaky**?
5. Vad var roligast, och vad var svårast?

Sedan tar vi några snabba frågor tillsammans. 🎧

---

## Det här gjorde vi

- Vi såg hur allt kan vara grönt och ändå vara fel
- Vi byggde **testpyramiden** och fördelade tester i den
- Vi skrev ett **integrationstest** och lagade ett rött
- Vi testade mot en **riktig databas** som bara fanns i minnet
- Vi mätte **täckning** och jagade ett **flaky** test

![w:320 Nissar som tittar tillbaka på veckan](images/retro_tre_kolumner.png)

---

## Härnäst

**Tisdag 22 december:** eget arbete. Övningarna ovan.

**Onsdag 23 december (online):** **tentan 09 till 11 på exam.net.** Därefter CI/CD, sprint review 2 och planeringen över jul.

**Söndag 3 januari 23:59:** deadline Inlämning 1.

**Inför tentan:** läs igenom termlistan (`kurs4_termlista.md`) en gång, och gör övningsfrågorna för vecka 50 till 52. Du behöver inte kunna något utantill. 🎅

Vi ses! 🎄
