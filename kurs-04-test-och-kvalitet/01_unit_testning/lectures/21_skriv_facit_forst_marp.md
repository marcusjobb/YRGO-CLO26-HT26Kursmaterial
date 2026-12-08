---
marp: true
theme: nion-dark
paginate: true
footer: "© 2025–2026 Nion Education. Får inte användas av andra skolor utan tillstånd."
---

<!-- _class: title -->

# 📼 Skriv facit först

Varför du bestämmer rätt svar **innan** du skriver koden

Marcus Ackre Medina · YRGO · CLO26

---

<!-- _class: lead -->

# 💡 Tre viktiga lärdomar

Här kommer vi att få **tre viktiga lärdomar**, en i varje berättelse.

Vi skriver ihop dem i slutet. Då vet ni varför en raket som tagit många år att bygga exploderade efter 37 sekunder, och vad som hade kunnat rädda den.

---

## Kapitel 1 · 9 september 1947

Klockan är **15:45**. Ett gäng operatörer står framför en dator stor som ett rum: **Harvard Mark II**, med tusentals klickande reläer.

Den räknar fel. Ingen vet varför.

De öppnar maskinen. De letar relä för relä, panel för panel. Till slut, i **relä nummer 70**, på **panel F**, hittar de något.

### 🤔 Vad tror ni att de hittade?

---

## Svaret

En **nattfjäril**. 🦋 Fast i reläet.

De plockade ut den, tejpade fast den i loggboken och skrev:

> *"First actual case of bug being found."*

*Första riktiga gången en **bug** hittades.* Ordet fanns redan (Edison använde det om fel på 1870-talet), så det var ett **skämt**. Men loggboken finns kvar på museum än idag.

💡 **Lärdom 1:** *Fel finns. Någon måste leta efter dem.*

<!-- Källa: Smithsonian, National Museum of American History: "Log Book With Computer Bug" (nmah_334663). Vem som skrev raden är omtvistat; säg "operatörerna", inte "Grace Hopper". -->

---

![Nattfjäril i reläet, 9 september 1947 w:860](images/mal_rela_1947.png)

---

## Kapitel 2 · juni 1996

Kourou, Franska Guyana. En raket som tagit **många år** att bygga står på rampen: **Ariane 5**.

Den lyfter. Allt ser perfekt ut.

Efter **37 sekunder** vänder den, bryts sönder och förstörs.

Koden som orsakade det hade fungerat **felfritt** på den gamla raketen, Ariane 4. Den var testad. Den var beprövad.

### 🤔 Vad tror ni gick fel? Ropa!

---

## Svaret

Ett tal som mätte sidledsfart låg i en **64-bitars** variabel. Det skulle in i ett **16-bitars heltal**.

På gamla raketen fick det plats. Den nya var **snabbare**. Talet blev för stort, programmet kastade ett fel som ingen fångade, och datorerna stängde av sig.

Och testerna? De hade körts med den **gamla** raketens banor.

Ingen hade testat **kanten**.

💡 **Lärdom 2:** *Det som funkade igår kan gå sönder på nya villkor. Kanterna avslöjar det.*

<!-- Källa: Ariane 501 Inquiry Board (Lions), rapport 19 juli 1996, t.ex. https://www-users.cse.umn.edu/~arnold/disasters/ariane5rep.html. Summan i kronor/dollar har jag medvetet utelämnat: siffrorna varierar. -->

---

![Ariane 5 några sekunder efter start, 1996 w:860](images/raket_vinglar_1996.png)

---

## Kapitel 3 · 1997

Två programmerare sitter på ett flygplan på väg till en konferens i Atlanta.

Det är många timmar i luften. Inget wifi. Ingen att prata med.

Det berättas att de bestämde sig för att skriva ett litet ramverk för tester. **Testet först**, förstås, för det var det de trodde på.

När planet landade fungerade det. Det kallades **JUnit**, och det blev förebilden för **xUnit**: verktyget ni använde i måndags.

💡 **Lärdom 3:** *Ett test ska vara så enkelt att skriva att du gör det hela tiden.*

<!-- Det berättas så här (Martin Fowler beskriver anekdoten: Kent Beck och Erich Gamma, flyget till OOPSLA 1997). Presentera den som "det berättas", inte som dokumenterat. -->

---

## 🔒 En fråga är fortfarande öppen

Ni har tre lärdomar. Men en **fråga** hänger kvar:

> **Vilket test hade räddat Ariane 5?**

Tänk på det medan vi jobbar. Svaret kommer sist. 🔓

---

## Nissarnas lönemaskin

Tomten betalar sina nissar varje fredag. Reglerna:

- Varje nisse får **20 kr per timme**
- Allt över **40 timmar** i veckan är övertid: **1,5 gånger** timlönen

Det finns bara tre nissar den här veckan:

| Nisse | Timmar |
|---|---|
| Pelle | 40 |
| Bosse | 45 |
| Tjalle | 0 |

---

![Nissarnas lönemaskin spottar ut mynt w:860](images/nisse_lon.png)

---

## ✍️ Din tur: skriv bandet

Ta ett papper. **60 sekunder.** Ingen dator, ingen miniräknare.

Skriv ner vad **varje nisse ska ha i lön**.

Det du skriver är **facit**. Det kallas *utdatabandet*.

> Rätt svar finns **innan** det finns en enda rad kod.

---

## Vad fick ni?

Räck upp handen:

- Vem fick **Bosse = 1 350 kr**?
- Vem fick **Bosse = 900 kr**?
- Vem fick **Bosse = 950 kr**?

---

## Facit

| Nisse | Räkning | Lön |
|---|---|---|
| Pelle | 40 × 20 | **800 kr** |
| Bosse | 40 × 20 + 5 × 30 | **950 kr** |
| Tjalle | 0 × 20 | **0 kr** |

**1 350** = övertidssats på *alla* 45 timmar.
**900** = du glömde övertiden helt.

Båda ser **rimliga** ut. Det är det som är farligt. 😬

---

## 📼 Bandet

Kent Beck, mannen som gjorde TDD känt, berättar att han som barn läste i sin pappas programmeringsbok från bandtiden:

1. Ta indatabandet
2. Skriv för hand ut det **utdataband du väntar dig**
3. Programmera tills det riktiga bandet **stämmer**

Åratal senare kom han ihåg det. Att skriva testet först *"verkade så dumt"*.

Men oron för om koden fungerade **försvann**.

<!-- Källa: Nion Advent dag 5. Beck berättar detta själv i spelet; kontrollera gärna mot hans bok Test-Driven Development: By Example innan det citeras utanför lektionen. -->

---

<!-- _class: lead -->

# 🤖 Nu kommer plot twisten

---

![Lönemaskin 2.0 är mycket nöjd med sig själv w:860](images/ai_lonemaskin.png)

---

## Lönemaskin 2.0

Tomten bad en AI skriva lönemaskinen. Den var klar på **4 sekunder**.

```csharp
public static decimal WeeklyPay(decimal hours, decimal hourlyRate)
{
    var factor = hours > 40 ? 1.5m : 1m;
    return hours * hourlyRate * factor;
}
```

Ser den bra ut? Rösta med handen: **rätt** eller **fel**?

Förutsäg innan vi kör: vad får Pelle, Bosse och Tjalle?

---

## 🥁 Vi kör den

<!-- WOW-MOMENT: AI-koden ser rimlig ut, men Bosse får 1 350. Bara den som skrev facit först ser felet. Kör ElfPayrollSmart live på bandet och låt det landa. -->

| Nisse | Facit | Maskinen |
|---|---|---|
| Pelle | 800 | 800 ✅ |
| Bosse | 950 | **1 350** 😱 |
| Tjalle | 0 | 0 ✅ |

Två av tre stämde. Koden **såg** rätt ut.

Hade du bara tittat på svaret och nickat hade **1 350** känts ganska troligt.

Du såg felet för att du hade facit **först**.

---

## Det här är TDD

**T**est-**D**riven **D**evelopment:

> Bestäm hur rätt ser ut **innan** du bygger.

Testet är bandet, fast som kod. Och det körs på en **sekund**, inte på fredag när nissarna klagar.

---

![Facit först, maskinen sen w:860](images/facit_forst.png)

---

## 🔴 🟢 🔵

| Färg | Du gör | Frågan |
|---|---|---|
| 🔴 **Röd** | Skriv ett test. Det ska **falla**. | Faller det av **rätt skäl**? |
| 🟢 **Grön** | Skriv **så lite kod som möjligt** som får det grönt. | Går det grönt? |
| 🔵 **Blå** | Städa. Samma beteende, finare kod. | Är allt **fortfarande** grönt? |

Sedan nästa test. Ett varv tar minuter, inte dagar.

---

## Nästa: vi bygger den live

Nu vet ni **varför** man skriver facit först.

Efter pausen bygger vi lönemaskinen med 🔴🟢🔵, ett test i taget. Ni förutsäger, jag trycker.

Och frågan om **Ariane 5** hänger kvar. 🔒

