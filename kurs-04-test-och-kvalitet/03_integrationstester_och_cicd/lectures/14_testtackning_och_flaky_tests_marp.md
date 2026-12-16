---
marp: true
theme: nion-dark
paginate: true
footer: "© 2025–2026 Nion Education. Får inte användas av andra skolor utan tillstånd."
---

<!-- _class: title -->

# 🧮 Testtäckning och flaky tests

Hur mycket har vi testat, och kan vi lita på testerna?

Marcus Ackre Medina · YRGO · CLO26

![w:520 En snöfilt över ett tak med ett litet hål där en spindel sitter](images/tackning_snotacke.png)

<!-- Kodkälla: live/kurs-04-test-och-kvalitet/v52_referens/ (bugg/CountdownWithNow.cs, bugg/TimeBombTests.cs, fixad/Countdown.cs, fixad/Fakes.cs, fixad/UnitTests.cs). Täckningssiffrorna är uppmätta med coverlet 2026-12-15 (se bilderna 5 och 6). -->

---

## Juldagen

*(25 december. Verkstaden är tyst. Utom en nisse som svär.)*

**Nisse Kajsa:** Tomten! Mina tester är **röda**!

**Tomten:** Vad har du ändrat?

**Nisse Kajsa:** **Ingenting!** De var gröna igår. Jag har inte rört en rad!

**Tomten:** Ingenting? Hur kan ett test gå från grönt till rött utan att koden ändras?

**Nisse Kajsa:** ...Jag vet inte. Men det var **igår**.

![w:360 En nisse som stirrar på en kalender där datumen byter sig själva](images/flaky_klocka.png)

---

## Cliffhangern

Två frågor, som vi löser idag:

1. **Hur mycket** av koden testar vi egentligen? Kan vi **mäta** det?
2. Varför kan ett test vara grönt en dag och rött nästa, **utan att koden ändras**?

Först frågan om mätning.

---

## 🙋 Skrik om du kan svaret

Vi har 100 % **testtäckning**. Alla rader kördes av något test.

**Betyder det att koden är buggfri?**

Ja eller nej? Svar på nästa bild.

---

## Täckning: vad är det?

**Testtäckning** (*code coverage*) = hur stor del av koden som **har kört** när testerna gick.

Verktyget heter **coverlet** och följer med i xUnit-mallen. Så här mäter du:

```bash
dotnet test --collect:"XPlat Code Coverage"
```

Det skapar en fil `coverage.cobertura.xml` med en siffra per klass.

Svaret på frågan: **nej**. Täckning säger vad som **kört**, inte vad som är **rätt**.

<!-- Källa: coverlet.collector finns i xUnit-projektmallen (coverlet.collector 6.0.4 i den genererade csproj-filen) och användes med kommandot ovan 2026-12-15. -->

![w:300 Snöfilt över ett tak med ett hål](images/tackning_snotacke.png)

---

## Vår verkstad, mätt

Bara **enhetstesterna** (de 9 som inte är integrationstester):

| Klass | Täckning |
|---|---|
| `PresentScale` (vågen) | **100 %** |
| `SleighLoader` (släden) | **100 %** |
| `SleighPlanner` | **100 %** |
| `WishRepository` (databasen) | 0 % |
| **Hela projektet** | **81 %** |

Vågen och släden: **fullt täckta**. Och buggen satt där ändå.

![w:320 Spindeln klättrar ner igen](images/spindel_klattrar_ner.png)

---

## Alla tester med

```text
Passed!  - Failed: 1, Passed: 12, Total: 13
```

Hela projektet: **ungefär 98 %** täckning. Och det röda testet är fortfarande rött.

Hög siffra, dold bugg.

---

## 🎤 Citat från en riktig mästare

> *"Program testing can be used to show the presence of bugs, but never to show their absence!"*
> Edsger W. Dijkstra, *Notes on Structured Programming* (1970)

<!-- Källa (kontrollerad med WebSearch 2026-12-15): Wikiquote, Edsger W. Dijkstra (https://en.wikiquote.org/wiki/Edsger_Dijkstra); citatet finns i EWD249 "Notes on Structured Programming" 1970, sektion 3, och i EWD268 (https://cs.utexas.edu/~EWD/transcriptions/EWD02xx/EWD268.html). -->

---

## Vad är täckning bra för?

✅ Den visar **vad du glömt**: `WishRepository` 0 % betyder "inget test har någonsin gått dit".

❌ Den visar **inte** om testerna kollar något vettigt. Ett test utan `Assert` ger full täckning.

❌ Den ser inte **skarven** mellan två delar.

**Mål:** använd siffran som en **kompass**, inte som ett betyg. 🧭

*(Siffran i inlämningen är aldrig målet. Förståelsen är det.)*

![w:280 Detektiv-Tomten med förstoringsglas](images/detektiv_tomte.png)

---

## Nu till juldagens mysterium

Kajsas test. Samma kod, grönt igår, rött idag.

```csharp
public class CountdownWithNow
{
    public int DaysToChristmasEve()
    {
        DateTime today = DateTime.Now.Date;
        DateTime eve = new(today.Year, 12, 24);
        return (eve - today).Days;
    }
}
```

Hittar du vad som är **olika** varje dag? 🔎

---

## Testet som var grönt, tills det inte var det

```csharp
public class TimeBombTests
{
    [Fact]
    public void DaysToChristmasEve_IsNeverNegative()
    {
        var countdown = new CountdownWithNow();
        Assert.True(countdown.DaysToChristmasEve() >= 0);
    }
}
```

Testet frågar **klockan**. Klockan ändrar sig. Den 25 december blir svaret `-1` och testet **rött**, fast ingen rört koden.

![w:380 Nisse som drar i kalenderblad medan klockan tickar](images/flaky_klocka.png)

---

## Flaky = opålitligt

Ett **flaky test** är ett test som ibland är grönt och ibland rött, **utan att koden ändras**.

Vanliga orsaker:

- 🕒 **Tiden** (`DateTime.Now`, tidszoner, midnatt)
- 🎲 **Slump** (`Random` utan fast frö)
- 🔀 **Ordning** (testerna delar data, som databasen i förra föreläsningen)
- 🌐 **Nätet** (en riktig tjänst som ibland är seg)

Samma sak varje gång: testet beror på något **utanför** sig själv.

![w:300 En maskerad nisse som sabotar en maskin](images/sabotor.png)

---

## Lagningen: klockan blir en kant

```csharp
public class Countdown(TimeProvider clock)
{
    public int DaysToChristmasEve()
    {
        DateTime today = clock.GetLocalNow().DateTime.Date;
        DateTime eve = new(today.Year, 12, 24);
        return (eve - today).Days;
    }
}
```

`TimeProvider` är en inbyggd typ i .NET som står för "klockan". Precis som `IChatClient` står för AI:n.

Klockan är en **kant**. Vi tar emot den utifrån.

---

## En klocka som står still

```csharp
public class FixedClock(DateTime now) : TimeProvider
{
    public override DateTimeOffset GetUtcNow() => new(now, TimeSpan.Zero);
    public override TimeZoneInfo LocalTimeZone => TimeZoneInfo.Utc;
}
```

Nu kan vi **åka i tiden**:

```csharp
var countdown = new Countdown(new FixedClock(new DateTime(2026, 12, 25, 10, 0, 0)));
```

Testet kör idag, men tror att det är **juldagen**. 🎅⏰

---

## Testerna, utan tidsbomb

```csharp
[Fact]
public void DaysToChristmasEve_OnThe21st_Returns3()
{
    var countdown = new Countdown(new FixedClock(new DateTime(2026, 12, 21, 10, 0, 0)));
    Assert.Equal(3, countdown.DaysToChristmasEve());
}

[Fact]
public void DaysToChristmasEve_OnThe25th_ReturnsMinus1()
{
    var countdown = new Countdown(new FixedClock(new DateTime(2026, 12, 25, 10, 0, 0)));
    Assert.Equal(-1, countdown.DaysToChristmasEve());
}
```

Gröna **idag, imorgon och nästa år**. Och juldagen går att testa **före** juldagen. 🎁

---

## 🙋 Skrik om du kan svaret

Vad gör du med ett flaky test som du inte hinner laga?

A. Kör det tills det blir grönt
B. Tar bort det och glömmer det
C. Markerar det som avstängt **med en förklaring och en påminnelse**, och lagar det snart

Svar på nästa bild.

---

## 🎤 Bannlys med stil

> **"Bad Blood"**
> Taylor Swift, *1989* (2014)

Så känns ett flaky test i bygget: ni har dålig kemi. Alla slutar lita på **alla** tester, även de bra. 🩸

Rätt svar var **C**: stäng av det tillfälligt, skriv *varför*, och lägg en lapp på det.

```csharp
[Fact(Skip = "Flaky: beror på klockan. Lagas i ärende 42.")]
```

![w:320 Tomten som skakar på huvudet åt ett rött kort](images/tomte_shake_it_off.png)

<!-- Källa: låttiteln "Bad Blood", Taylor Swift, album 1989 (2014), singel (kontrollerad med WebSearch, Wikipedia: https://en.wikipedia.org/wiki/Bad_Blood_(Taylor_Swift_song)). Bara titeln citeras. xUnit: Skip-parametern på [Fact] är xUnit.net 2.x. -->

---

## 🍰 Marcus tips

Ett flaky test är som en **brandvarnare som tjuter utan brand**. Första gången springer du ut. Tredje gången tar du ur batteriet.

Och då brinner det en dag på riktigt.

Min regel: **ett rött test ska alltid betyda något**. Annars slutar teamet lyssna.

Och mät täckning som du provsmakar kladdkakan: för att hitta det du glömt, inte för att få en gyllene stjärna.

![w:320 Tomten och nissar som skålar i julmust](images/retro_tre_kolumner.png)

---

## 🧠 Fundera själv

Titta i er kod, på tre ställen:

1. Finns det en `DateTime.Now`, `Random` eller en riktig nätverksanrop som ett test **beror på**?
2. Vilken klass i er chatbox skulle få **0 %** täckning idag?
3. Vilket test skulle ni **aldrig** vilja ha rött i bygget, och varför?

Tisdag: övningarna. Onsdag: tentan, och sedan hur vi låter datorn köra testerna åt oss. 🤖
