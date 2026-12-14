# Övningsfrågor 2: vecka 51, interface, mockning och DI

Tolv frågor på det vi gör på onsdagen: interface, mockning med NSubstitute, dependency injection och testramverk. Fundera först, klicka sedan på **Visa svar och förklaring**.

Fel svar är också bra: förklaringarna visar varför de andra alternativen lockar.

---

## Fråga 1 — Interface och testbarhet

Varför gör ett interface som IChatClient koden lättare att testa?

A) Interfacet gör att koden kompileras snabbare än vanlig kod

B) Interfacet skyddar koden mot att tomten tittar på den innan jul 🎅

C) Testet kan skicka in en låtsasversion som svarar direkt, utan nätverk

D) Interfacet testar koden automatiskt åt dig vid varje bygge


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: C**

**A)** Kompileringstiden påverkas inte. Vinsten är att något kan bytas ut i testet.

**B)** Ha ha, nej. Det handlar om vad en klass känner till om sin omgivning.

**C)** Rätt. Klassen känner bara till interfacet, så testet kan byta ut den riktiga tjänsten mot en kontrollerad.

**D)** Ett interface innehåller inga tester. Det är bara ett kontrakt.

</details>

---

## Fråga 2 — Mocka med måtta

Vilket av dessa är en dålig användning av en mock?

A) Att mocka SantaChatService själv och sedan testa att mocken svarar rätt

B) Att mocka ingenting alls och inte testa något överhuvudtaget 🙈

C) Att mocka en klocka, så att testet kan välja vilken tid det är

D) Att mocka IChatClient, så att AI-anropet inte går ut på nätet


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: A**

**A)** Rätt. Då prövar du mocken och inte din egen kod. Det du testar ska vara riktigt.

**B)** Det är inte en användning av en mock. Poängen är att ersätta det omkring, inte allt.

**C)** Även det är bra, eftersom tiden annars ändras mellan körningar.

**D)** Det är precis rätt användning: en yttre tjänst byts mot en kontrollerad.

</details>

---

## Fråga 3 — Fake och mock

Vad är skillnaden mellan en handskriven fake och en NSubstitute-mock?

A) En mock kör alltid mot den riktiga tjänsten i bakgrunden

B) En fake är gjord av plast och en mock av riktig choklad 🍫

C) Båda ersätter interfacet, men NSubstitute skapas av biblioteket och kan registrera anropen

D) En fake kan bara användas i xUnit, en mock bara i NUnit


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: C**

**A)** Det gör den aldrig. Den ersätter helt den riktiga.

**B)** Ha ha. Båda är kod. Skillnaden är vem som skriver dem och vad de kan registrera.

**C)** Rätt. En handskriven fake skriver du själv. En substitute genereras och håller också koll på hur den anropats.

**D)** Båda fungerar i alla testramverk. De är inte knutna till ett.

</details>

---

## Fråga 4 — Testramverk

Vilket påstående om xUnit, NUnit, MSTest och NSubstitute stämmer?

A) MSTest är det enda ramverket som fungerar med moderna .NET-versioner

B) NSubstitute är ett testramverk som ersätter xUnit helt och hållet

C) Alla fyra är olika sorters gnistrande julgranskulor 🔮

D) De första tre är testramverk för att köra tester, medan NSubstitute skapar låtsasobjekt


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: D**

**A)** Alla tre fungerar med modern .NET. Valet handlar mest om smak och vana.

**B)** NSubstitute kör inga tester. Det behöver ett testramverk bredvid sig.

**C)** Ha ha, nej. Alla fyra är bibliotek som hjälper till vid testning.

**D)** Rätt. Ramverken kör och rapporterar testerna. NSubstitute är ett separat bibliotek som man lägger till.

</details>

---

## Fråga 5 — NSubstitute

Vad gör raden: client.AskAsync(Arg.Any<string>()).Returns("God jul!") i ett test?

A) Den ger tomten en julklapp om testet går igenom 🎁

B) Substituten svarar God jul! oavsett vilken text den får

C) Den kontrollerar att AskAsync har anropats med texten God jul

D) Den skickar God jul! till den riktiga AI-tjänsten på internet


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: B**

**A)** Tyvärr, men testet får inga paket. Raden bestämmer bara svaret.

**B)** Rätt. Arg.Any säger att vilket värde som helst matchar, och Returns bestämmer svaret.

**C)** Det är Received som kontrollerar anrop. Returns bestämmer vad som svaras.

**D)** Ingenting skickas. Substituten är helt lokal.

</details>

---

## Fråga 6 — Composition root

Var i en liten konsolapp brukar man koppla ihop de riktiga klasserna med new?

A) Inuti varje klass som behöver en annan klass, när den först behövs

B) I varje enskilt test, med de riktiga klasserna för att det blir säkrast

C) I en hemlig källare under Nordpolen, bakom en lucka 🕳️

D) Tidigt i Program.cs, på en enda plats, innan resten av appen börjar köra


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: D**

**A)** Då väljer varje klass själv sina beroenden och testbarheten går förlorad.

**B)** Testerna ska använda låtsasversioner, och inte de riktiga som ringer ut.

**C)** Inget är hemligt. Koppling sker öppet, i appens startkod.

**D)** Rätt. Samlar man kopplingen på ett ställe är det lätt att byta en del i taget.

</details>

---

## Fråga 7 — Konstruktorinjektion

Klassen SantaChatService tar emot en IChatClient i sin konstruktor. Vem skapar den riktiga klienten när appen körs?

A) Testet, som alltid måste skapa den riktiga klienten också

B) SantaChatService själv, första gången metoden anropas

C) Programmets startkod, till exempel Program.cs, som sätter ihop delarna

D) En snäll nisse som råkar passera förbi och hjälper till 🧝


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: C**

**A)** Testet lämnar in en låtsasversion. Den riktiga skapas bara när appen startar.

**B)** Då vore vi tillbaka där klassen väljer själv, och då går det inte att testa.

**C)** Rätt. Det kallas composition root: en enda plats där det riktiga kopplas ihop och lämnas in.

**D)** Rolig tanke, men någon i koden måste göra det på riktigt, och det görs vid start.

</details>

---

## Fråga 8 — Received

Vad kontrollerar await client.Received(1).AskAsync(Arg.Any<string>()) ?

A) Att AskAsync returnerar värdet 1 varje gång den körs

B) Att tomten har fått exakt ett paket under natten 🎄

C) Att testet tar högst en sekund att köra

D) Att AskAsync anropades exakt en gång, vilket visar beteende och inte ett svar


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: D**

**A)** Ettan är antalet anrop, inte ett returvärde.

**B)** Roligt, men Received räknar anrop på substituten och inget annat.

**C)** Received mäter inte tid. Det räknar anrop.

**D)** Rätt. Received prövar hur klassen använde sitt beroende, till exempel att den inte ringde två gånger.

</details>

---

## Fråga 9 — Riktig AI i test

Varför ska ett unit test inte ringa den riktiga AI-tjänsten?

A) xUnit nekar att köra test som använder internet överhuvudtaget

B) Svaren varierar, det tar tid och det kostar pengar, så testet blir opålitligt

C) AI-tjänster förstår aldrig svenska, så testet skulle misslyckas

D) Tomten blir ledsen om ett test ropar på honom i onödan 😢


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: B**

**A)** xUnit förbjuder inget sådant. Det är dålig praxis, inte ett tekniskt förbud.

**B)** Rätt. Ett bra test ger samma resultat varje gång, snabbt och gratis.

**C)** De förstår svenska. Problemet är att svaren inte blir samma varje gång.

**D)** Tomten klarar sig. Orsaken är att testet blir långsamt, dyrt och oförutsägbart.

</details>

---

## Fråga 10 — Beroenden

En klass skapar själv en HttpClient med new inuti sin metod. Vad är det största problemet för testning?

A) Testet kan inte byta ut anropet, så det går alltid ut på riktiga nätet

B) Man får inte skriva ordet new i en klass som testas 🚫

C) Metoden blir för kort och hamnar under minsta tillåtna längd

D) HttpClient är för långsam att skapa en enda gång


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: A**

**A)** Rätt. När klassen själv väljer sitt beroende har testet inget sätt att ersätta det.

**B)** Det är tillåtet. Poängen är att new på tjänster gör dem omöjliga att byta.

**C)** Det finns ingen sådan regel. Problemet är bundenheten, inte längden.

**D)** Att skapa den är inte det stora problemet. Det är att den inte går att byta ut.

</details>

---

## Fråga 11 — API-nycklar

Chatboxen behöver en API-nyckel till en AI-tjänst. Var ska nyckeln ligga?

A) Direkt i koden som en sträng, så att den alltid finns med

B) I en miljövariabel eller user-secrets, så att den inte hamnar i Git

C) I README-filen, så att kollegorna hittar den enkelt

D) Under mattan utanför tomtens stuga, i en liten ask 🗝️


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: B**

**A)** Då följer nyckeln med in i Git och kan läsas av alla som ser repot.

**B)** Rätt. En nyckel i koden blir publik när koden pushas, och det går inte att ta tillbaka.

**C)** README är öppen text och synlig för alla som har repot.

**D)** Fin tanke, men en nyckel i programmet ska hämtas från en säker plats vid körning.

</details>

---

## Fråga 12 — ThrowsAsync

Du vill testa hur tjänsten reagerar när nätet är nere. Vad gör du med NSubstitute?

A) Låter substituten kasta ett HttpRequestException, så att tjänstens felhantering prövas

B) Låter substituten returnera en tom sträng och räknar det som nätfel

C) Kopplar ur nätverkssladden på riktigt och kör testet medan man ber

D) Skriver en lapp som säger Nätet är nere och hänger den på skärmen 📝


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: A**

**A)** Rätt. Man simulerar felet med ThrowsAsync, så slipper man koppla ur ett riktigt nät.

**B)** En tom sträng är bara ett svar. Ett nätfel är ett exception, och det ska man efterlikna.

**C)** Ett test ska vara repeterbart. Man simulerar felet i koden i stället.

**D)** Lappar prövar ingenting. Substituten ska kasta ett riktigt undantag.

</details>

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
