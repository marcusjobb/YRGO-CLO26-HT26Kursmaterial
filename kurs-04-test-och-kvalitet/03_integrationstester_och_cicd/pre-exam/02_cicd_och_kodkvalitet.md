# Övningsfrågor 2: vecka 52, CI/CD och kodkvalitet

Elva frågor på CI/CD, pipelines och GitHub Actions, samt på kodkvalitet: Clean Code, komplexitet och statisk analys (läxan före tentan). Fundera först, klicka sedan på **Visa svar och förklaring**.

Fel svar är också bra: förklaringarna visar varför de andra alternativen lockar.

---

## Fråga 1 — Refaktorering

En metod läser in data, räknar och skriver ut allt på 80 rader. Vilken ändring gör den mest lättläst?

A) Göra metoden private så att färre kan se den 🔒

B) Dela upp den i flera metoder med var sin uppgift

C) Korta variabelnamnen så att raderna blir kortare

D) Lägga en kommentar efter varje rad i metoden


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: B**

**A)** Åtkomstnivån ändrar inte hur läsbar koden är.

**B)** Rätt. Små metoder med tydliga namn är lättare att läsa, förstå och testa var för sig.

**C)** Korta namn gör koden svårare att förstå.

**D)** Kommentarer hjälper lite, men koden är fortfarande lång och gör för mycket.

</details>

---

## Fråga 2 — CI/CD

Vad skiljer Continuous Delivery (CD) från Continuous Integration (CI)?

A) CD körs på den egna datorn medan CI körs på en server

B) CD är en skiva som programmet bränns på för kunden 💿

C) CD tar den testade koden vidare och gör den redo att levereras

D) CD betyder att testerna hoppas över för att det ska gå fortare


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: C**

**A)** Båda körs normalt på en server. Skillnaden är vad de gör, inte var.

**B)** I det här sammanhanget betyder D delivery. Det handlar om leverans.

**C)** Rätt. CI bygger och testar. CD fortsätter med nästa steg, att paketera och leverera.

**D)** Tvärtom. Leverans sker efter att testerna gått igenom.

</details>

---

## Fråga 3 — Clean Code

Vilken metod ligger närmast Clean Code?

A) Foo2Final2NEW(object data), med ett namn ingen förstår 🙈

B) CalculateShippingCost(Order order), som räknar ut frakten

C) M1(int a, int b, int c), med korta namn för att spara plats

D) DoStuff(object x), som gör flera olika saker efter varandra


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: B**

**A)** Namnet berättar inget om vad metoden gör.

**B)** Rätt. Namnet säger vad den gör, och den har en enda uppgift.

**C)** Korta namn sparar plats men kostar läsbarhet. Man ska kunna förstå koden utan att gissa.

**D)** Namnet säger ingenting och metoden har flera uppgifter. Båda delarna gör den svår att läsa och testa.

</details>

---

## Fråga 4 — Komplexitet och test

Varför påverkar komplexiteten hur många tester en metod behöver?

A) Komplex kod går över huvud taget inte att testa

B) Testerna måste vara lika komplexa som koden

C) Fler tester gör koden enklare automatiskt 🪄

D) Fler vägar genom koden betyder fler fall att pröva


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: D**

**A)** Den går att testa, men det krävs fler tester och därför är enklare kod att föredra.

**B)** Testerna ska tvärtom vara enkla att läsa. De blir fler, inte nödvändigtvis svårare.

**C)** Tester ändrar inte koden. Det gör bara refaktorering.

**D)** Rätt. Varje gren kan bete sig olika, så den behöver ett eget fall.

</details>

---

## Fråga 5 — Pipeline

Vad är en pipeline i CI/CD?

A) Ett rör som koden rinner genom hela vägen till kunden 🚰

B) En lista över alla buggar som hittats i projektet

C) En serie automatiska steg, som bygg och test, i ordning

D) En ledning som för koden direkt in i en databas


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: C**

**A)** Bilden är rolig men ofullständig. En pipeline kontrollerar koden på vägen och kan stoppa den.

**B)** Det är en buggrapport eller en backlog, inte en pipeline.

**C)** Rätt. Varje steg kan stoppa kedjan om det misslyckas.

**D)** En pipeline flyttar inte kod in i en databas. Den kör steg som bygger, testar och levererar.

</details>

---

## Fråga 6 — Komplexitet

Vad innebär det att en metod har hög komplexitet?

A) Att den har ett svårt och krångligt namn som ingen förstår 🧩

B) Att den tar mycket lång tid för en person att skriva

C) Att den är skriven med många avancerade C#-funktioner

D) Att den har många vägar genom koden, som många if-satser


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: D**

**A)** Namnet påverkar läsbarheten men inte komplexiteten.

**B)** Skrivtiden säger ingenting om vägarna genom koden.

**C)** Komplexitet mäter hur många vägar koden har, inte hur nya funktioner den använder.

**D)** Rätt. Ju fler vägar, desto fler fall kan bete sig olika.

</details>

---

## Fråga 7 — Statisk analys

Vad gör ett verktyg för statisk analys?

A) Det läser koden utan att köra den och ger varningar

B) Det kör alla tester och räknar hur många som blir gröna

C) Det mäter hur snabbt programmet svarar vid hög belastning

D) Det fryser koden så att ingen längre kan ändra den ❄️


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: A**

**A)** Rätt. Verktyget hittar sådant som ser fel ut, till exempel oanvända variabler.

**B)** Det gör ett testramverk. Statisk analys körs utan att programmet startas.

**C)** Det är ett stresstest eller ett prestandatest.

**D)** Ett analysverktyg ändrar eller låser ingenting. Det rapporterar.

</details>

---

## Fråga 8 — GitHub Actions

Var beskrivs i GitHub Actions vilka steg som ska köras?

A) I en inställningsruta i Visual Studio som inte följer med repot

B) I testklassen, med attributet [Pipeline]

C) I en YAML-fil i mappen .github/workflows i repot

D) I README-filen, som GitHub läser av 📜


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: C**

**A)** Då skulle pipelinen bara finnas på en dators installation. GitHub läser filen i repot.

**B)** Inget sådant attribut finns i xUnit. Pipelinen beskrivs utanför testkoden.

**C)** Rätt. Filen följer med repot, så att alla som klonar det får samma pipeline.

**D)** README är dokumentation för människor. GitHub kör inte vad som står där.

</details>

---

## Fråga 9 — Röd markering

Du laddar upp en ändring och ser en röd markering vid din commit på GitHub. Vad betyder den vanligen?

A) Att ett steg i pipelinen misslyckades, till exempel bygget

B) Att någon annan har ändrat exakt samma rad som du

C) Att GitHub vill påminna dig om att det snart är jul 🎄

D) Att koden har godkänts men tar för lång tid att köra


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: A**

**A)** Rätt. Öppna körningens logg för att se vilket steg som föll.

**B)** En sådan krock visas som en merge-konflikt, inte som en röd markering på pipelinen.

**C)** Färgen har inget med högtider att göra. Den visar status på körningen.

**D)** Långsam kod ger inte en röd markering. Röd betyder att ett steg misslyckades.

</details>

---

## Fråga 10 — Ren miljö

Varför är det bra att testerna också körs på en ren server och inte bara på den egna datorn?

A) Servern har snabbare processor, så testerna blir mer riktiga

B) Det avslöjar om koden bara fungerar på den egna datorn

C) Servern kan rätta stavfel och slarvfel i testerna ✏️

D) Tester som körs lokalt räknas inte som riktiga tester


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: B**

**A)** Hastigheten gör inte testerna mer riktiga. Poängen är den rena miljön.

**B)** Rätt. Servern börjar från noll och visar saknade filer, paket eller inställningar.

**C)** Servern kör testerna men ändrar dem inte.

**D)** De räknas, och man ska köra dem lokalt också. Servern är ett extra skydd.

</details>

---

## Fråga 11 — CI

Vad betyder Continuous Integration (CI)?

A) Att koden byggs och testas automatiskt vid varje uppladdning

B) Att datorn fortsätter integrera även när den är avstängd 🔌

C) Att alla i teamet skriver i samma kodfil på samma gång

D) Att koden skickas ut till kunden en gång i timmen


<details>
<summary>Visa svar och förklaring</summary>

**Rätt svar: A**

**A)** Rätt. Det ger snabb återkoppling på om den nya koden passar ihop med resten.

**B)** En avstängd dator kör ingenting. CI körs på en server.

**C)** CI handlar om automatisk byggning och testning, inte om hur man delar upp skrivandet.

**D)** Det är närmare leverans (CD) och beskriver inte vad integrationen innebär.

</details>

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
