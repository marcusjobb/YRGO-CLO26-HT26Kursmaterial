# Övningsfrågor 3: vecka 50, vad kan gå fel och TDD i praktiken

Fjorton frågor på det vi gör på måndagen och onsdagen: vad kan gå fel, vakter, `Assert.Throws`, gränsvärden, `null` och tom text, `TryParse`, indexer, röd, grön och blå i praktiken, regressionstester, `[Theory]`, listor och `Assert` på dem, och varför ett grönt test inte bevisar att koden är rätt. Fundera först, klicka sedan på **Visa svar och förklaring**. Inget betyg, bara träning inför tentan 23 dec. 🎅

Fel svar är också bra: förklaringarna visar varför de andra alternativen lockar.

---

## Fråga 1 — Regressionstest

En bugg har laddat fel antal pepparkakor, och du har lagat den. Varför lägger du till ett test som just provar det fallet?

A) Så att pepparkakorna blir godare när testet är grönt, eller åtminstone varma 🍪

B) Så att buggen upptäcks direkt om någon råkar föra tillbaka den senare

C) Så att koden får fler rader, eftersom det visar att man har jobbat mycket

D) Så att testet slipper köras igen, eftersom buggen nu är lagad för alltid


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: B**

**A)** Ha ha, nej. Testet kontrollerar koden, inte bakverket.

**B)** Rätt. Ett test som skyddar mot en gammal bugg kallas regressionstest. Buggen är då bevisat borta, och den kan inte smyga sig tillbaka obemärkt.

**C)** Nej. Antal rader säger inget om kvalitet. Testet finns för att skydda koden.

**D)** Nej. Testet körs om varje gång, just för att visa att buggen fortfarande är borta.

</details>

---

## Fråga 2 — TryParse

Åldern kommer från ett formulär som text. Varför är `int.TryParse` ofta ett bättre val än `int.Parse` för sådan indata?

A) Den kraschar inte på text som `"sju"`, utan svarar `true` eller `false`

B) Den är alltid snabbare, så den passar bättre när man har många tester

C) Den kan tolka även ord som `"sju"` och göra om dem till talet 7

D) Den gör att formuläret bara kan fyllas i av barn som är snälla 😇


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: A**

**A)** Rätt. Text från en människa kan vara vad som helst. Med `TryParse` kan du hantera felet med en vanlig `if` i stället för ett undantag.

**B)** Nej. Skillnaden handlar om hur fel hanteras, inte om hastighet.

**C)** Nej. `"sju"` går inte att tolka. `TryParse` svarar `false` i stället för att krascha.

**D)** Ha ha, nej. Metoden bryr sig bara om texten kan bli ett tal.

</details>

---

## Fråga 3 — Theory

Du vill köra samma test med fem olika åldrar: `"-1"`, `"0"`, `"17"`, `"18"` och `"sju"`. Vad passar bäst i xUnit?

A) Ett test som bara provar `"0"`, eftersom tomten gillar jämna tal 🎁

B) En `[Theory]` med en `[InlineData]` för varje värde, så att testet skrivs en gång

C) En `[Fact]` som tar emot de fem värdena som parametrar i metoden

D) En enda `[Fact]` som skriver ut alla fem värden i konsolen


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: B**

**A)** Ha ha, nej. Då missar du alla andra gränsfall.

**B)** Rätt. `[Theory]` kör samma testmetod en gång per `[InlineData]`. Du slipper kopiera fem nästan likadana tester.

**C)** Nej. En `[Fact]` kan inte ta parametrar. Det är `[Theory]` som gör det möjligt.

**D)** Nej. Det blir ett enda test där du själv måste läsa av utskriften.

</details>

---

## Fråga 4 — Listor och kanter

Metoden `Add` ska ignorera en önskning som redan finns i listan. Vilket test kan visa att den ignoreras?

A) Lägga till samma önskning två gånger och kontrollera att listan bara har ett element

B) Lägga till en enda önskning och kontrollera att listan har ett element

C) Lägga till tre olika önskningar och kontrollera att listan har tre element

D) Lägga till tomtens egen önskan och kolla att den blir uppfylld 🎁


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: A**

**A)** Rätt. Först när samma värde kommer in två gånger kan testet bli rött om dubbletter inte stoppas.

**B)** Nej. Det blir grönt oavsett om dubbletter stoppas eller inte, så det bevisar ingenting om dubbletter.

**C)** Nej. Det visar att olika önskningar sparas, men inget om vad som händer med en dubblett.

**D)** Ha ha, nej. Testet ska pröva metodens regel, inte tomtens önskelista.

</details>

---

## Fråga 5 — Indexer

`var bag = new GiftBag(["Docka", "Bil"]);` Vilket värde på `bag[position]` ligger precis utanför det tillåtna?

A) `position = 0`, eftersom första platsen alltid är utanför säcken

B) `position = 24`, eftersom det är datumet då allt ska vara packat 🎄

C) `position = 2`, eftersom säcken har två presenter och sista platsen är 1

D) `position = 1`, eftersom sista presenten inte räknas som en present


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: C**

**A)** Nej. Plats 0 är den första presenten och är giltig.

**B)** Ha ha, nej. 24 är också utanför, men det är inte gränsen. Gränsen ligger vid 2.

**C)** Rätt. Platserna börjar på 0. Med längden 2 är 0 och 1 giltiga, och 2 är första platsen som ska avvisas. Det är ett gränsfall.

**D)** Nej. Plats 1 är sista presenten och är giltig.

</details>

---

## Fråga 6 — Blå fasen

Mitt i den blå fasen blir ett test som var grönt plötsligt rött. Vad är den troligaste förklaringen?

A) Testet har blivit gammalt och bör raderas så fort det går

B) Någon har tittat snett på datorn och den har blivit blyg 🙈

C) Det är normalt, för tester ska bli röda varje gång koden städas

D) Ändringen har råkat ändra vad koden gör, så den bör ångras eller lagas


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: D**

**A)** Nej. Ett test blir inte rött av att det är gammalt. Något i koden har ändrats.

**B)** Ha ha, nej. Det finns en orsak i koden, och testet hjälper dig hitta den.

**C)** Nej. Under städningen ska allt förbli grönt. Rött betyder att beteendet har ändrats.

**D)** Rätt. Refaktorering ska bara ändra hur koden ser ut, inte vad den gör. Ett rött test är larmet som säger att något har ändrats.

</details>

---

## Fråga 7 — Assert.Throws

Testet `Assert.Throws<ArgumentNullException>(() => Greeter.Hello(null))` blir rött med meddelandet att metoden kastade `NullReferenceException`. Vad säger det?

A) Metoden är blyg och vill inte prata med null efter klockan tre 🙈

B) Testet är trasigt och bör raderas, eftersom undantag aldrig går att testa

C) Metoden kastar ett fel, men inte den sort som testet förväntar sig

D) Metoden kastar inget fel alls, så testet har ingenting att kontrollera


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: C**

**A)** Ha ha, nej. Meddelandet handlar om vilken typ av undantag som kastades.

**B)** Nej. Undantag går utmärkt att testa. Här gör testet precis sitt jobb.

**C)** Rätt. `Assert.Throws<T>` kräver just den typen. Ett annat undantag gör testet rött, och rött säger här att metoden saknar en tydlig vakt.

**D)** Nej. Meddelandet visar att ett undantag faktiskt kastades, bara fel sort.

</details>

---

## Fråga 8 — Vakt

Metoden `ParseChildAge(string? input)` ska ge `null` tillbaka för text som inte är en ålder. Var i metoden bör kontrollen av `input` ligga?

A) Inte alls i metoden, eftersom det är testets uppgift att fånga felaktig indata

B) Sist i metoden, eftersom det är först då man vet om resultatet blev fel

C) I mitten, precis där tomten råkar tänka på att något kan vara fel 🎅

D) Först i metoden, så att dåliga värden stoppas innan resten av koden rör dem


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: D**

**A)** Nej. Testet visar att vakten finns, men det är metoden som måste skydda sig själv.

**B)** Nej. Då har metoden redan hunnit krascha på det som kontrollen skulle ha stoppat.

**C)** Ha ha, nej. Placeringen väljs med avsikt: före all bearbetning av värdet.

**D)** Rätt. En vakt (guard clause) stoppar felaktig indata direkt. Då behöver resten av metoden inte oroa sig för `null` eller tom text.

</details>

---

## Fråga 9 — Överanpassning

Testet säger att 3 barn med 2 paket var ger 6. Du skriver `if (children == 3) return 6;` och testet blir grönt. Vad gör du i TDD nu?

A) Tar bort testet, eftersom en hårdkodad lösning inte får testas

B) Lägger till en `if` för varje barn tomten någonsin har träffat 🧒

C) Skriver ett test till med andra värden, som tvingar fram den riktiga uträkningen

D) Går vidare till nästa metod, eftersom alla tester är gröna


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: C**

**A)** Nej. Testet är bra. Det är koden som ska bli mer allmän, inte testet som ska bort.

**B)** Ha ha, nej. Det är precis den väg som ett nytt test är till för att stoppa.

**C)** Rätt. Ett grönt test bevisar inte att koden är rätt, bara att den klarar just det testet. Ett nytt test med andra värden blir rött och leder till `children * giftsPerChild`.

**D)** Nej. Grönt här betyder bara att koden passar exemplet, inte att uträkningen är skriven.

</details>

---

## Fråga 10 — null och string?

Vad säger `string?` i parametern `ParseChildAge(string? input)`?

A) Att `input` kan vara `null`, så metoden måste vara beredd på det

B) Att tomten inte riktigt vet vad texten innehåller och gissar 🎅

C) Att `input` är en fråga som användaren ska svara på i programmet

D) Att `input` aldrig kan vara `null`, så ingen kontroll behövs


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: A**

**A)** Rätt. Frågetecknet är en ärlig varning om att värdet kan saknas. Då bör metoden ha en vakt, och det finns ett test för `null`.

**B)** Ha ha, nej. Typen säger bara att värdet får saknas.

**C)** Nej. Frågetecknet har inget med frågor till användaren att göra.

**D)** Nej. Det är precis tvärtom. Utan frågetecknet lovar metoden att `null` inte kommer in.

</details>

---

## Fråga 11 — Rött av rätt skäl

Du skriver en tom metod som bara har `throw new NotImplementedException();` och kör ditt nya test. Varför är `return 0;` ofta ett bättre första steg?

A) `return 0;` är en magisk rad som tomtens verkstad kräver i alla projekt ✨

B) `return 0;` gör att testet blir grönt direkt, så man kan gå vidare

C) Testet säger då "förväntade 6, fick 0" i stället för att bara krascha

D) `NotImplementedException` går inte att skriva i ett testprojekt


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: C**

**A)** Ha ha, nej. Raden har ingen magi, den ger bara ett tydligare rött.

**B)** Nej. Testet ska vara rött i det här steget. Grönt kommer först när koden är skriven.

**C)** Rätt. Rött ska vara rött av rätt skäl. Ett test som visar förväntat och faktiskt värde pekar ut vad som ska lagas. En krasch gör det inte.

**D)** Nej. Den går att skriva. Problemet är vad den gör med testresultatet.

</details>

---

## Fråga 12 — Gränsvärden

Åldern är giltig om den är mellan 0 och 17. Vilka fyra värden ger bäst koll på gränserna?

A) 5, 8, 10 och 12, eftersom de ligger mitt i det tillåtna

B) -1, 0, 17 och 18, eftersom de ligger på båda sidor om varje gräns

C) 4, 6, 20 och 24, eftersom bara jämna tal räknas i december 🎅

D) -100, -50, 50 och 100, eftersom de ligger långt från gränserna


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: B**

**A)** Nej. De är alla giltiga och visar inte om gränserna ligger rätt.

**B)** Rätt. Ett gränsvärdestest prövar värdet precis innanför och precis utanför varje gräns. Där är det lättast att råka skriva `<` i stället för `<=`.

**C)** Ha ha, nej. Jämna tal har inget med gränserna att göra.

**D)** Nej. De är tydligt utanför, men en gräns som ligger en siffra fel upptäcks inte.

</details>

---

## Fråga 13 — Listor och Assert

Du vill kontrollera att listan `wishes` innehåller exakt ett element, oavsett vilket. Vilken kontroll passar?

A) `Assert.Single(wishes)`

B) `Assert.Empty(wishes)`

C) `Assert.Santa(wishes)`, så får tomten avgöra 🎅

D) `Assert.Contains("Cykel", wishes)`


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: A**

**A)** Rätt. `Single` är grönt bara om listan har precis ett element, och rött om den har noll eller fler.

**B)** Nej. `Empty` kontrollerar att listan är tom, alltså tvärtom mot vad du vill veta.

**C)** Ha ha, nej. Någon sådan kontroll finns inte, och testet ska inte vara beroende av tomtens humör.

**D)** Nej. `Contains` säger bara att just det elementet finns någonstans. Det blir grönt även med fem element i listan.

</details>

---

## Fråga 14 — Tom text

Vilket av dessa anrop ger `true` med `string.IsNullOrWhiteSpace(s)` men `false` med `string.IsNullOrEmpty(s)`?

A) `s = ""` (en tom text)

B) `s = "   "` (tre mellanslag)

C) `s = null`

D) `s = "Tomte"` så att tomten får sin plats på listan 🎅


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: B**

**A)** Nej. En tom text ger `true` med båda metoderna.

**B)** Rätt. Texten är inte `null` och inte tom, men den består bara av blanktecken. Det är bara `IsNullOrWhiteSpace` som räknar den som tom.

**C)** Nej. `null` ger `true` med båda metoderna.

**D)** Ha ha, nej. En vanlig text med innehåll ger `false` med båda metoderna.

</details>

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
