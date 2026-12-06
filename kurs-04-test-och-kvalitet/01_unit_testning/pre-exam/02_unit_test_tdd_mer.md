# Övningsfrågor 2: vecka 50, mer unit tests och TDD

Tolv frågor till, på samma ämnen men från nya håll: xUnit, `Assert`, bra testnamn, oberoende tester, kundens mening, varför man skriver testet först, den gröna och blå fasen och vad ett grönt test egentligen bevisar. Fundera först, klicka sedan på **Visa svar och förklaring**. Inget betyg, bara träning inför tentan 23 dec. 🎅

Fel svar är också bra: förklaringarna visar varför de andra alternativen lockar.

---

## Fråga 1 — Oberoende tester

Test B blir bara grönt om test A har körts före. Vad är problemet?

A) Test B är för långt, eftersom ett test bara får vara en enda rad

B) Inget problem, så länge båda blir gröna när man kör alla tillsammans

C) Test A har blivit svartsjuk på test B och vägrar samarbeta längre 💔

D) De hänger ihop. Varje test ska kunna köras ensamt, i valfri ordning


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: D**

**A)** Nej. Längden är inte problemet. Ett test har ofta flera rader, tack vare Arrange, Act och Assert.

**B)** Nej. Ordningen är inte garanterad, och kör du bara B blir det rött av fel skäl.

**C)** Ha ha, nej. Tester är inte svartsjuka, de är bara olyckligt ihopkopplade.

**D)** Rätt. Hänger testerna ihop vet du inte vad ett rött test beror på. Ett test ska själv skapa det det behöver (Arrange).

</details>

---

## Fråga 2 — Röd, grön, blå

Du har skrivit ett rött test. Vad gör du i nästa steg, den gröna fasen?

A) Tar en kaffe och hoppas att testet blir grönt av sig självt ☕

B) Ändrar testet så att det blir grönt, för koden är nog redan rätt

C) Skriver enklaste koden som får testet grönt, även om den är ful

D) Skriver hela metoden färdig, med alla specialfall du kan komma på


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: C**

**A)** Ha ha, nej. Testet blir grönt först när någon har skrivit koden som gör det.

**B)** Nej. Testet är kundens önskan. Ändrar du det för att slippa laga koden förlorar det sitt värde.

**C)** Rätt. Grön fas är att få det att fungera. Det snygga kommer i blå fas.

**D)** Nej. Det blir för mycket på en gång. I TDD tar du ett litet steg, ett test i taget.

</details>

---

## Fråga 3 — Assert

Vad gör raden `Assert.Equal(17, days);` i ett test?

A) Sätter `days` till 17, så att resten av testet kan använda det värdet

B) Skriver ut 17 och `days` i konsolen så att du själv kan se om de stämmer

C) Bjuder siffran 17 på julfest och kollar om `days` kommer dit också 🎉

D) Jämför det förväntade 17 med `days`, och testet blir rött om de skiljer sig


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: D**

**A)** Nej. `Assert` ändrar ingenting. Den bara kontrollerar det som redan finns.

**B)** Nej. xUnit avgör själv om testet är grönt eller rött, du behöver inte läsa av något.

**C)** Ha ha, nej. Siffror får tyvärr inga inbjudningar. `Assert` jämför två värden.

**D)** Rätt. `Assert` är steget som kontrollerar resultatet. Det förväntade värdet står först, det faktiska sedan.

</details>

---

## Fråga 4 — xUnit

Vad är xUnit?

A) Ett ramverk som hittar testerna, kör dem och visar grönt eller rött

B) Ett nyckelord i C# som gör att kompilatorn bevisar att koden är rätt

C) Ett verktyg som skriver testerna åt dig så att du slipper göra jobbet

D) En mätenhet som tomten använder när han ska väga sina pepparkakor 🍪


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: A**

**A)** Rätt. xUnit är verktyget som kör testerna och rapporterar resultatet. Testerna skriver du själv, med `[Fact]` och `Assert`.

**B)** Nej. xUnit är ett paket som du lägger till i ett testprojekt, inget nyckelord i språket.

**C)** Nej. xUnit skriver inga tester. Du bestämmer vad som ska testas, och xUnit kör dem.

**D)** Ha ha, nej. xUnit väger inga pepparkakor. Det kör tester.

</details>

---

## Fråga 5 — Röd, grön, blå

Alla tester är gröna men koden är klumpig. Vad får du göra i blå fasen?

A) Ta bort några tester så att de inte hindrar när koden skrivs om

B) Städa koden utan att ändra beteendet, och köra testerna igen

C) Lägga till en ny funktion som kunden bad om, för allt är grönt

D) Måla koden blå så att den syns mycket bättre i editorn 🎨


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: B**

**A)** Nej. Det är testerna som gör det säkert att städa. Tar du bort dem flyger du blint.

**B)** Rätt. Blå fas är refaktorering: bättre kod med samma beteende, och testerna är nätet som fångar misstag.

**C)** Nej. En ny funktion är nytt beteende och börjar med ett nytt rött test.

**D)** Ha ha, nej. Blå är bara namnet på fasen, inte en färg man ska måla med.

</details>

---

## Fråga 6 — Kundens mening

Kunden säger: *"Om vi antar att det är den 24 december, då ska det vara 0 dagar kvar."* Hur hänger det ihop med AAA?

A) Antagandet blir Arrange, anropet blir Act och "0 dagar" blir Assert

B) Det är en bugg som kunden hittat och som ska lagas först av allt

C) Det är ett Act, eftersom kunden berättar vad metoden ska göra nu

D) Det är en trollformel som får datorn att byta datum av sig själv 🪄


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: A**

**A)** Rätt. Kundens mening är ett test i vanliga ord: "om vi antar" är Arrange, "då ska" är Assert.

**B)** Nej. Det är inget fel, bara ett önskat beteende. Det blir ett nytt test.

**C)** Nej. Kundens mening innehåller alla tre stegen. Act är själva anropet, som kunden inte nämner.

**D)** Ha ha, nej. Datorn byter inte datum. Meningen beskriver ett test.

</details>

---

## Fråga 7 — Exception

Vad betyder `Assert.Throws<ArgumentOutOfRangeException>(() => Workshop.CountGifts(-1, 2));`?

A) Testet kastar ut felet genom fönstret och hoppas att ingen märker 🪟

B) Testet är grönt bara om just det felet kastas. Annars blir det rött

C) Testet är grönt om anropet går bra, och rött om det kastar ett fel

D) Testet fångar alla sorters fel, och blir grönt oavsett vilket fel


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: B**

**A)** Ha ha, nej. Testet kastar inget. Det är metoden som kastar, och testet väntar på det.

**B)** Rätt. Här är felet själva poängen: testet ska bevisa att metoden säger nej till ogiltiga värden.

**C)** Nej, det är tvärtom. Med `Assert.Throws` är det ett fel som gör testet grönt.

**D)** Nej. Det måste vara just `ArgumentOutOfRangeException`. Ett annat fel gör testet rött.

</details>

---

## Fråga 8 — Edge case

Släden klarar högst 500 kg: `totalKg <= 500`. Någon byter av misstag till `<`. Vilket test fångar det?

A) Inget test, för ett litet byte som det går aldrig att upptäcka 🕵️

B) Testet med 501, för det är ju det enda som bytet kan påverka

C) Testet med exakt 500, som ska ge `true` men nu ger `false`

D) Testet med 499, som ligger under gränsen och då blir rött


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: C**

**A)** Ha ha, nej. Just sådana fel fångas av gränsfallstester, och det är därför man skriver dem.

**B)** Nej. 501 är för tungt både med `<=` och `<`. Bytet syns bara på gränsen.

**C)** Rätt. Bytet ändrar bara beteendet på själva gränsen. Därför testar man exakt på gränsen.

**D)** Nej. 499 är mindre än 500 både med `<=` och `<`, så det testet är grönt i båda fallen.

</details>

---

## Fråga 9 — Grönt betyder inte rätt

Alla dina tester är gröna. Vad vet du då?

A) Att tomten är nöjd och att julklapparna kommer fram i tid 🎁

B) Att testerna är bra, för ett grönt test kan aldrig vara fel

C) Att koden är fri från alla buggar, så testandet kan avslutas

D) Att koden fungerar för de exempel du testat, men inte för allt


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: D**

**A)** Ha ha, nej. Gröna tester säger inget om postgången, bara om koden du testat.

**B)** Nej. Ett test kan vara fel, till exempel `Assert.Equal(Cost(2), Cost(2))`, som alltid blir grönt.

**C)** Nej. Det finns alltid fall du inte testat. Grönt är ett bra tecken, inget bevis.

**D)** Rätt. Tester visar att något *fungerar* för de exempel du valt, inte att det saknas fel. Därför tänker du på gränsfall.

</details>

---

## Fråga 10 — [Fact]

Du skriver en testmetod men glömmer `[Fact]` ovanför den. Vad händer?

A) Koden kompilerar inte, och kompilatorn klagar högljutt på att `[Fact]` saknas

B) Testet körs ändå, eftersom xUnit letar efter alla metoder som börjar på Test

C) Testet körs aldrig, så det blir varken grönt eller rött och ingen märker det

D) Testet blir rött av ren skam över att ha glömt sin fina, lilla etikett 😳


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: C**

**A)** Nej. Det är en vanlig metod som kompilerar fint. Bara xUnit hoppar över den.

**B)** Nej. xUnit letar efter `[Fact]`, inte efter namn. Namnet spelar ingen roll.

**C)** Rätt. Utan `[Fact]` ser xUnit inte testet. Ett test som aldrig körs kan aldrig larma.

**D)** Ha ha, nej. Tester skäms inte. De bara inte kommer med i körningen.

</details>

---

## Fråga 11 — Testnamn

Ett test kollar att det är 17 dagar kvar den 7 december 2026. Vilket namn hjälper mest den som ser testet bli rött?

A) `Test1`, eftersom det är kort, enkelt och går snabbt att skriva

B) `Is_17_on_7_December_2026`, eftersom namnet säger vad som ska gälla

C) `Hejhej_tomten_vad_gor_du_idag`, för det är roligast att läsa 🎅

D) `DaysUntilChristmasEveTest`, för det berättar vilken metod som testas


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: B**

**A)** Nej. `Test1` säger ingenting. När det blir rött vet du inte vad som slutade fungera.

**B)** Rätt. Ett namn som ett påstående talar om vad som gick fel, redan innan du öppnat testet.

**C)** Ha ha, kul men värdelöst. Ett namn ska beskriva beteendet, inte stämningen.

**D)** Nästan. Det säger vilken metod, men inte vad som förväntas. Du måste öppna testet för att förstå.

</details>

---

## Fråga 12 — Testet först

Varför skriver man testet före koden i TDD?

A) Man bestämmer vad som är klart och ser testet bli rött först

B) För att kompilatorn kräver ett test innan metoden får skapas

C) För att testerna går snabbare att köra när de skrivs först

D) För att tomten tycker att allt blir mer julstämning baklänges 🎄


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: A**

**A)** Rätt. Testet blir en tydlig definition av klart, och det röda visar att testet kan fallera.

**B)** Nej. Kompilatorn bryr sig inte om ordningen. Du kan skriva en metod utan test.

**C)** Nej. Testerna går lika fort oavsett när de skrevs. Skillnaden är att du tänker först.

**D)** Ha ha, nej. Det finns en riktig anledning, och den handlar om att veta vad klart betyder.

</details>

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
