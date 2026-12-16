# 🧹 Läxa: kodkvalitet inför tentan

Tentan på onsdag handlar om **termer**, och det finns ett avsnitt vi inte hunnit föreläsa om: **kodkvalitet**. Det räcker att du läser det en gång. Den här läxan hjälper dig att göra det på ett lugnt och roligt sätt.

Gör den **tisdag 22 december** (eller när du vill innan tentan). Ingen deadline, ingen som rättar, och inget är farligt. Du kollar själv.

> 🟢 **Nivå:** börjar grön. Du behöver bara termlistan `kurs4_termlista.md` (veckans länk i portalen) och tio minuter.

---

## 🟢 Steg 1: läs fyra ord (10 minuter)

Öppna termlistan och scrolla till avsnittet **Kodkvalitet (läxa före tentan)**. Läs de fyra termerna **en gång**:

- **Clean Code (ren kod)**
- **Komplexitet**
- **Statisk analys**
- **Testtäckning (code coverage)**

Du behöver inte lära dig något utantill. Läs bara, och fråga dig: *"Förstod jag vad det betyder?"*

Tomtens kladdkaka-tips: tänk dig att koden är ett recept. **Clean Code** är ett recept som en annan kan följa utan att ringa dig. **Komplexitet** är hur många "om det är..., gör så, annars gör så" det finns i receptet. **Statisk analys** är en kompis som läser receptet innan du bakar. **Testtäckning** är hur stor del av receptet du faktiskt provat. 🍫

---

## 🟢 Steg 2: självtest, svara först

Täck över svaren (de ligger gömda under varje fråga) och svara **högt eller på papper**. Ingen kollar. Det här är inte tentan, det är ett uppvärmningsvarv.

**1.** Vilket av följande är ett tecken på **ren kod**? 
A) Tydliga namn och korta metoder  B) Så få mellanslag som möjligt  C) Allt i en enda lång metod  D) 🧦 Kommentarer på varje rad

<details>
<summary>Lösningsförslag</summary>

**A.** Ren kod är lätt att läsa och ändra: tydliga namn, korta metoder och en uppgift per metod. Fler kommentarer räddar inte oklara namn, och en enda lång metod är motsatsen.

</details>

**2.** En metod har tre `if` och två loopar. Vad kan du säga om den?
A) Den har många olika vägar, så den kräver fler tester  B) Den är alltid buggig  C) Den går inte att testa  D) 🎄 Den är redan färdigtestad

<details>
<summary>Lösningsförslag</summary>

**A.** Komplexitet handlar om hur många olika vägar det finns genom koden. Ju fler `if` och loopar, desto fler vägar, och desto fler tester behövs. Det betyder inte att koden är buggig eller omöjlig att testa, bara att den kräver mer arbete.

</details>

**3.** Vad gör ett verktyg för **statisk analys**?
A) Kör programmet och mäter hastigheten  B) Läser koden utan att köra den och varnar för misstänkta saker  C) Skriver testerna åt dig  D) 🛷 Städar din skrivbordsyta

<details>
<summary>Lösningsförslag</summary>

**B.** *Statisk* betyder att koden inte körs. Verktyget läser den och varnar, till exempel för en variabel du aldrig använder.

</details>

**4.** Dina tester har **100 % täckning**. Vad vet du då?
A) Att koden är felfri  B) Att allt i koden har körts när testerna gick, men inte att det är rätt  C) Att du inte behöver fler tester  D) 🎅 Att Tomten är nöjd

<details>
<summary>Lösningsförslag</summary>

**B.** Täckning mäter hur stor del av koden som har *körts*. Hög täckning betyder att koden blivit testad, inte att den är rätt. Ett test utan bra kontroller (`Assert`) kan köra all kod och ändå aldrig hitta ett fel.

</details>

---

## 🟡 Steg 3: förklara för en nisse

Välj **en** av termerna och förklara den för någon som inte kan programmera, till exempel en familjemedlem. Använd ett eget exempel, inte termlistans. Klarar du det på två meningar har du förstått den.

Skriv gärna ner din förklaring. Om du vill kan du jämföra med termlistan efteråt.

<details>
<summary>Lösningsförslag</summary>

Det finns inget enda rätt svar. Så här kan det låta för **komplexitet**:

*"Tänk dig en vägkarta. En väg utan avfarter är enkel. Varje avfart du lägger till är ett nytt val du måste kunna köra, och bygga skyltar för. I koden är varje `if` en avfart, och varje avfart är ett test till."*

Har du förklarat det annorlunda och ändå fått med att komplexitet är *antalet vägar genom koden* är det helt rätt.

</details>

---

## 🔴 Steg 4: titta på din egen kod

Öppna din chatbox (eller valfri kod du skrivit) och leta efter **en** metod som är lång eller har många `if`. Ställ dig tre frågor:

1. Går den att dela i två metoder med tydliga namn?
2. Hur många tester skulle det behövas för att alla vägar ska ha körts?
3. Skulle en kollega förstå den utan att fråga dig?

Du ska inte laga något nu. Det kommer vi göra tillsammans på **måndag 4 januari**, då vi går igenom kodkvalitet och statisk analys på riktigt. Du har bara värmt upp ögonen. 👀

<details>
<summary>Lösningsförslag</summary>

Det finns inget facit för den här. Du har lyckats om du hittade en metod och kan säga *vad* som gör den svår att läsa (långa rader, djupa `if` i `if`, otydliga namn, många uppgifter i en). Hittade du ingen: bra jobbat, då skriver du redan ren kod. Titta gärna på en kamrats kod med samma frågor.

</details>

---

## Klart!

Du har läst alla fyra termerna och prövat dem. Det räcker, tentan är på **termer** och du har sett dem nu. Sov gott inatt och tänk på att tentan är snäll. 🎅

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
