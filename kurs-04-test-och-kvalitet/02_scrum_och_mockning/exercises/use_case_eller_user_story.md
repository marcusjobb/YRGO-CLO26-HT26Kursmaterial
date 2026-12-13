# 🟢 Use case eller user story?

Tomten har fått två olika sorters beställningar den här veckan. Pepparkaksbagaren skrev en lapp: *"Som bagare vill jag se hur många kakor som är kvar."* Renskötaren skrev tre sidor om vad som händer från det att släden spänns för till att den landar, med en massa "om det blåser", "om en ren är sjuk" och "om Rudolfs nos slocknar".

Båda är bra, men de är **olika verktyg**. Den första är en **user story**, den andra är ett **use case**. Det här passet handlar om att känna igen skillnaden, och att välja rätt verktyg för rätt jobb. 🎅

Bakgrund: [User stories, use cases och Gherkin: från önskan till test](../notes/user_stories_use_cases_gherkin.md) och [📝 User stories, use cases och Gherkin](../lectures/12_user_stories_use_cases_gherkin_marp.md).

---

## Mål

- Du kan skilja en user story från ett use case.
- Du kan skriva om en story till ett use case med **huvudflöde** och **alternativa flöden**.
- Du kan resonera om när du väljer vilken.

**Tid:** 40 till 50 minuter.

---

## Kort om skillnaden

| | User story | Use case |
|---|---|---|
| **Längd** | En mening, kort | Flera steg, ofta en halv sida |
| **Fokus** | *Varför* någon vill något | *Hur* samspelet går, steg för steg |
| **Bra när** | Man vill hålla det litet och prata | Man behöver koll på alla vägar och fel |
| **Innehåll** | Roll, önskan, nytta | Aktör, mål, förutsättning, huvudflöde, alternativa flöden |
| **Exempel** | "Som bagare vill jag se antal kakor kvar." | "Packa släden" med steg 1 till 8 och undantag |

Ett use case har en **struktur**. Så här kan det se ut:

```
Namn:            Packa släden
Aktör:           Renskötaren
Mål:             Släden är lastad och redo att starta
Förutsättning:   Alla paket är sorterade och vägda

Huvudflöde:
1. Renskötaren väljer första leveransområdet.
2. Systemet visar paketen som hör till området.
3. Renskötaren lastar paketen på släden.
4. Systemet visar totalvikten.
5. Vikten är under gränsen, så systemet markerar området som "packat".
6. Steg 1 till 5 upprepas för alla områden.

Alternativa flöden:
5a. Vikten är över gränsen:
    1. Systemet varnar.
    2. Renskötaren plockar bort ett paket eller flyttar det till nästa tur.
    3. Fortsätt från steg 4.
```

Nu kör vi. Du behöver ingen kod, bara blyertspenna och nyfikenhet.

---

## 🟢 Övning 1: Sortera tolv påståenden

Läs varje påstående. Skriv **S** om det är en user story, **U** om det är ett use case (eller en del av ett), och **?** om du är osäker.

```
1.  Som nisse vill jag se vilka presenter som är klara så att jag vet vad som återstår.
2.  Aktör: Rudolf. Huvudflöde: 1. Rudolf tänder nosen. 2. Släden lyfter. 3. Rudolf väljer rutt.
3.  Som Tomten vill jag skicka ett tack till alla nissar så att de känner sig sedda.
4.  Alternativt flöde 3a: Om dimman är för tät, byt till radionavigering.
5.  Som bagare vill jag kunna se hur mycket socker som är kvar.
6.  Förutsättning: Pepparkaksdegen har vilat i 2 timmar.
7.  Som barn vill jag kunna ändra min önskan innan 20 december.
8.  Huvudflöde: 1. Barnet loggar in. 2. Barnet skriver brev. 3. Barnet skickar. 4. Systemet bekräftar.
9.  Som renskötare vill jag få en varning när en ren är trött.
10. Mål: Ett brev från ett barn är mottaget och sparat.
11. Som Tomten vill jag att systemet ska vara tillgängligt hela december.
12. Steg 5a: Om ingen ren svarar efter tre försök, ring veterinären.
```

<details>
<summary>Tips</summary>

- Ser det ut som *en mening med roll och nytta*? Då är det en story.
- Har det **steg**, **aktör**, **förutsättning** eller **alternativt flöde**? Då hör det till ett use case.
- Är något mitt emellan? Skriv `?` och diskutera.

</details>

<details>
<summary>Lösningsförslag</summary>

| Nr | Svar | Varför |
|---|---|---|
| 1 | S | Roll, önskan, nytta. |
| 2 | U | Aktör och numrerat huvudflöde. |
| 3 | S | En mening med nytta. |
| 4 | U | Alternativt flöde. |
| 5 | S | Kort, ur användarens perspektiv. |
| 6 | U | Förutsättning är en use case-del. |
| 7 | S | Roll, önskan. Har ingen struktur. |
| 8 | U | Numrerade steg med aktör. |
| 9 | S | En mening. |
| 10 | U | "Mål" är en use case-del. |
| 11 | ? | Låter som en story, men är egentligen ett *kvalitetskrav* (tillgänglighet). Det passar sällan som story. |
| 12 | U | Ett undantag från ett steg (5a). |

Nr 11 är med med flit: alla krav är inte funktioner. Prata om det.

</details>

---

## 🟢 Övning 2: Rudolf och nosen

Här är en story:

```
Som Rudolf
vill jag att min nos lyser när det är dimma
så att Tomten ser var vi är.
```

Skriv om den som ett **use case** med den struktur du såg ovan. Du ska ha med:

- Namn
- Aktör
- Mål
- Förutsättning
- Huvudflöde (4 till 6 steg)

Skriv inga alternativa flöden än, det kommer i nästa övning.

<details>
<summary>Tips</summary>

Tänk på vad som faktiskt händer, i ordning. Vem gör vad, och vem svarar? Sensor? Rudolf? Tomten? Du kan hitta på. Det här är en tankeövning, inte ett riktigt system.

</details>

<details>
<summary>Lösningsförslag</summary>

```
Namn:            Tänd nosen i dimma
Aktör:           Rudolf
Mål:             Tomten ser vägen trots dimman
Förutsättning:   Släden är i luften och Rudolf är spänd längst fram

Huvudflöde:
1. Systemet mäter sikten.
2. Sikten understiger gränsvärdet (till exempel 100 meter).
3. Systemet skickar en signal till Rudolf: "Tänd nosen".
4. Rudolf tänder nosen.
5. Systemet kontrollerar att ljuset syns bakom (släden).
6. Tomten får ett meddelande: "Nosen är tänd".
```

Hur du formulerar stegen är fritt. Huvudsaken: aktör, mål, förutsättning och en ordning.

</details>

---

## 🟢 Övning 3: När det går fel (alternativa flöden)

Ta ditt use case från Övning 2. Skriv **tre alternativa flöden**. Ett ska vara **"Renen blir sjuk"**, alltså att Rudolf inte kan tända nosen. Skriv de andra två själv.

Format:

```
3a. <vad som är annorlunda i steg 3>:
    1. ...
    2. ...
    Fortsätt med steg ...
```

<details>
<summary>Tips</summary>

Börja med frågan *"Vad kan gå fel i steg ..."*. Ett steg i taget. Tänk: Rudolf, sensorn, kommunikationen, släden.

</details>

<details>
<summary>Lösningsförslag</summary>

```
4a. Renen blir sjuk och kan inte tända nosen:
    1. Rudolf signalerar att nosen inte går att tända.
    2. Systemet skickar en varning till Tomten.
    3. Tomten väljer en reservren (till exempel den med lykta).
    4. Reservrenen tar plats längst fram.
    Fortsätt med steg 1.

2a. Sensorn svarar inte:
    1. Systemet försöker mäta sikten igen (högst tre försök).
    2. Efter tredje felet antar systemet att sikten är dålig.
    Fortsätt med steg 3.

5a. Ljuset syns inte bakom släden:
    1. Systemet varnar Tomten.
    2. Tomten saktar ner släden.
    3. Fortsätt med steg 5 när ljuset syns.
```

Flera alternativ funkar. Det viktiga är att du pekar på **vilket steg** som avviker och **var du går tillbaka** efteråt.

</details>

---

## 🟢 Övning 4: Skriv om en annan story

Skriv om den här storyn till ett use case, med huvudflöde och minst ett alternativt flöde:

```
Som pepparkaksbagare
vill jag kunna beställa mer mjöl
så att degen aldrig tar slut.
```

<details>
<summary>Tips</summary>

Vad händer i verkligheten? Bagaren ser att det är lite kvar. Hen beställer. Leverantören bekräftar. Men om mjölet är slut hos leverantören? Om det är över budget?

</details>

<details>
<summary>Lösningsförslag</summary>

```
Namn:            Beställ mer mjöl
Aktör:           Pepparkaksbagaren
Mål:             Mjölet räcker till nästa vecka
Förutsättning:   Bagaren är inloggad

Huvudflöde:
1. Bagaren öppnar lagerlistan.
2. Systemet visar att mjölet är under gränsen.
3. Bagaren väljer "Beställ".
4. Bagaren anger mängd.
5. Systemet visar pris och leveranstid.
6. Bagaren bekräftar.
7. Systemet skickar beställningen till leverantören.
8. Leverantören bekräftar.

Alternativa flöden:
5a. Pris överstiger budgeten:
    1. Systemet varnar.
    2. Bagaren ändrar mängd eller ber Tomten om godkännande.
    Fortsätt med steg 5.

8a. Leverantören har inget mjöl:
    1. Systemet föreslår en annan leverantör.
    2. Bagaren väljer eller avbryter.
```

</details>

---

## 🟡 Övning 5: När väljer vi vilken?

Diskussionsövning. Format: **tänk själv 1 minut, prata två och två 3 minuter, dela i klassen.**

Fråga: *"Tomten ska bygga ett nytt system för två saker: (1) lägga till en ny nisse i registret, och (2) hantera hela julnatten från start till landning, med väder, renar och nödlandningar. Vilken av dem passar en user story, och vilken ett use case? Varför?"*

Skriv en mening om varför du tror att det är så.

<details>
<summary>Lösningsförslag</summary>

(1) Ny nisse i registret passar en **user story**. Det är kort och enkelt, och några acceptanskriterier räcker.

(2) Julnatten passar ett **use case**. Många steg, flera aktörer, många undantag. En story räcker inte, och man riskerar att glömma viktiga fall.

**Det här brukar komma upp (följdfrågor):**

- *"Kan man ha båda?"* Absolut. Många team skriver en story för att komma överens om *varför* och ett use case för att utreda *hur*.
- *"Är use case gammaldags?"* Namnet är kanske äldre, men *idén* att tänka igenom alla vägar lever kvar, ofta i Gherkin-scenarier (nästa övning).
- *"Hur vet man när man borde ha valt use case?"* När man skriver fler än tre alternativa flöden i acceptanskriterier är det ett tecken.

</details>

---

## 🔴 Övning 6: Från use case till Gherkin (förhandstitt)

Ta ditt use case från Övning 2. Skriv ett scenario i formen **Given / When / Then** för huvudflödet. Du gör mer av det i nästa fil ([🟢 Gherkin: från story till scenario (och vidare till test)](gherkin_fran_story.md)), så det är bara ett första försök.

<details>
<summary>Lösningsförslag</summary>

```gherkin
Scenario: Rudolf tänder nosen när det är dimma
  Given sikten är 50 meter
  When systemet mäter sikten
  Then skickas signalen "Tänd nosen" till Rudolf
  And Tomten får ett meddelande "Nosen är tänd"
```

Märk att *Given* är utgångsläget (förutsättningen från use caset), *When* är händelsen och *Then* är resultatet.

</details>

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
