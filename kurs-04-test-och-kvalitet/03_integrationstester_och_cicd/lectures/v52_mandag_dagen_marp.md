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

Idag handlar det om det som händer **mellan** delarna.

> Vi är online. Kameran får vara av, men chatten och rösten är på. 🎧

![w:340 En nisse som provsmakar kladdkaksmet](images/nisse_provsmakar.png)

---

## Agenda

1. Repetition: onsdagen och läxan (15 min)
2. 🛷 **Helheten** och 🔺 **testpyramiden**
3. 🧩 **Integrationstest** och 🗄️ **databas**
4. 🧮 **Testtäckning och flaky tests**
5. 🤖 **CI/CD-demo** (15 min, ingen tentastoff)
6. Backspegel och julplanen (15 min)

---

## Repetition (15 min)

**Fundera först**, svar på nästa bild.

1. Varför går det inte att enhetstesta en klass som gör `new HttpClient()` inuti sig själv?
2. Vad är ett **interface**, med egna ord?
3. Vad gör `Substitute.For<IChatClient>()` och `.Returns(...)`?
4. Vad är **Dependency Injection**?
5. Läxan *Mocka Tomtens lista*: vilket varv var knepigast?

---

## Svar

1. Klassen har **låst fast** sig vid den riktiga tjänsten. Testet skulle ringa på riktigt.
2. Ett **kontrakt**: *vad* som ska gå att göra, inte *hur*.
3. Den bygger en **låtsasdel**, och `.Returns(...)` bestämmer vad den svarar.
4. Att **ta emot** det du behöver i konstruktorn i stället för att bygga det själv.
5. Inget fel svar. Berätta vad som fastnade. 🎅

---

## Dagens ämnen

- **10:** [🛷 Helheten: alla tester gröna, ändå fel](10_helheten_marp.md)
- **11:** [🔺 Testpyramiden](11_testpyramiden_marp.md)
- **12:** [🧩 Integrationstest i praktiken](12_integrationstest_i_praktiken_marp.md)
- **13:** [🗄️ Testa mot databas (SQLite i minnet)](13_testa_mot_databas_marp.md)
- **14:** [🧮 Testtäckning och flaky tests](14_testtackning_och_flaky_tests_marp.md)
- **15:** [🤖 CI/CD på 15 minuter (demo)](15_cicd_demo_marp.md)

![w:340 Nissar vid en scrumtavla](images/scrumtavla_nissar.png)

---

## Så hänger det ihop med inlämningen

Er chatbox har flera delar: chatten, historiken, kanske en lagring.

- Enhetstester visar att **varje del** är rätt.
- Integrationstester visar att delarna **förstår varandra**.

En bra gruppinlämning har **båda**.

---

## Övningar (tisdag 22 dec)

Alla börjar med 🟢. Du gör dem själv, i din takt.

- 🟢 **Pyramiden:** sortera testerna (ingen kod)
- 🟢 **Tomtens rullband:** ditt första integrationstest
- 🟡 **Testa mot SQLite i minnet**
- 🟡 **Jaga det flaky testet**
- 🟢 **Läxa före tentan:** kodkvalitet och komplexitet (läsning)

Filerna ligger i `exercises/`, se veckans lista i portalen.

---

## Backspegel (15 min)

**Skriv själv först** (3 minuter):

1. Skillnaden mellan ett **enhetstest** och ett **integrationstest**?
2. Varför mockar man **bara kanten**?
3. Varför ska varje test få **en egen, ny databas**?
4. Vad är ett **flaky** test?
5. Vad var roligast, och vad var svårast?

Sedan snabba frågor tillsammans. 🎧

---

## Julplanen (10 min)

Inlämning 1 ska in **söndag 3 januari 23:59**. Det är mellandagar, men det finns gott om tid.

Gör i era grupper, nu:

1. Vad ska vi ha **klart** till 3 januari?
2. **Vem gör vad**, och hur hör vi av oss?
3. När kör vi **kodgranskningsprompten**? (Förslag: 30 eller 31 dec.)

Skriv in det i `SCRUM.md`. Och vila också. Det är jul. 🎄

---

## Härnäst

**Tisdag 22 december:** eget arbete. Övningarna ovan.

**Onsdag 23 december (online):** **tentan 09 till 11 på exam.net.** Därefter är du ledig. Ingen mer undervisning före jul.

**Söndag 3 januari 23:59:** deadline Inlämning 1.

**Inför tentan:** läs termlistan (`kurs4_termlista.md`) en gång och gör övningsfrågorna för vecka 50 till 52. Du behöver inte kunna något utantill.

Vi ses! 🎄
