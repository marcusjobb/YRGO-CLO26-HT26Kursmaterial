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

<!-- Kodkälla: live/kurs-04-test-och-kvalitet/v52_referens/ (bugg/CountdownWithNow.cs, bugg/TimeBombTests.cs, fixad/Countdown.cs, fixad/Fakes.cs, fixad/UnitTests.cs). Täckningssiffrorna är uppmätta med coverlet 2026-12-15. -->

---

## Juldagen

Verkstaden är tyst. Utom en nisse som svär.

*"Tomten! Mina tester är **röda**! Jag har inte ändrat **ingenting**. De var gröna igår!"*

Hur kan ett test gå från grönt till rött utan att koden ändras?

Det löser vi sist. Först: **hur mycket** av koden testar vi egentligen?

![w:340 En nisse som stirrar på en kalender där datumen byter sig själva](images/flaky_klocka.png)

---

## 🙋 Skrik om du kan svaret

Vi har **100 % testtäckning**. Alla rader kördes av något test.

**Betyder det att koden är buggfri?** Ja eller nej?

---

## Täckning

**Testtäckning** (*code coverage*) = hur stor del av koden som **har kört** när testerna gick.

```bash
dotnet test --collect:"XPlat Code Coverage"
```

Verktyget **coverlet** följer med i xUnit-mallen. Du får en fil med en siffra per klass.

Svaret var **nej**. Täckning säger vad som **kört**, inte vad som är **rätt**.

<!-- Källa: coverlet.collector finns i xUnit-projektmallen (coverlet.collector 6.0.4 i den genererade csproj-filen) och användes med kommandot ovan 2026-12-15. -->

---

## Vår verkstad, mätt

| Klass | Täckning |
|---|---|
| `PresentScale` (vågen) | **100 %** |
| `SleighLoader` (släden) | **100 %** |
| `SleighPlanner` | **100 %** |
| `WishRepository` (databasen) | 0 % |

Med alla tester ungefär **98 %**, och det röda testet är fortfarande rött.

Vågen och släden var **fullt täckta**. Och buggen satt där ändå.

> *"Program testing can be used to show the presence of bugs, but never to show their absence!"* Dijkstra, 1970

<!-- Källa (kontrollerad med WebSearch 2026-12-15): Wikiquote, Edsger W. Dijkstra (https://en.wikiquote.org/wiki/Edsger_Dijkstra); citatet finns i EWD249 "Notes on Structured Programming" 1970. -->

---

## Vad är täckning bra för?

✅ Den visar **vad du glömt**. 0 % på `WishRepository` betyder att inget test någonsin gått dit.

❌ Den visar **inte** om testerna kollar något vettigt. Ett test utan `Assert` ger full täckning.

❌ Den ser inte **skarven** mellan två delar.

Använd siffran som en **kompass**, inte som ett betyg. 🧭

---

## Nu juldagens mysterium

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

```csharp
[Fact]
public void DaysToChristmasEve_IsNeverNegative()
{
    var countdown = new CountdownWithNow();
    Assert.True(countdown.DaysToChristmasEve() >= 0);
}
```

Hittar du vad som är **olika** varje dag? 🔎 Testet frågar **klockan**. Den 25 december blir svaret `-1`, och testet blir rött fast ingen rört koden.

---

## Flaky = opålitligt

Ett **flaky test** är ibland grönt och ibland rött, **utan att koden ändras**.

- 🕒 **Tiden** (`DateTime.Now`, midnatt)
- 🎲 **Slump** (`Random` utan fast frö)
- 🔀 **Ordning** (testerna delar data)
- 🌐 **Nätet** (en riktig tjänst som är seg)

Samma sak varje gång: testet beror på något **utanför** sig själv.

![w:280 En maskerad nisse som sabotar en maskin](images/sabotor.png)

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

public class FixedClock(DateTime now) : TimeProvider
{
    public override DateTimeOffset GetUtcNow() => new(now, TimeSpan.Zero);
    public override TimeZoneInfo LocalTimeZone => TimeZoneInfo.Utc;
}
```

`TimeProvider` är .NET:s inbyggda "klocka". Klockan är en **kant**: vi tar emot den utifrån, som AI:n.

---

## Åk i tiden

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

Gröna **idag, imorgon och nästa år**. Juldagen går att testa **före** juldagen. 🎁

---

## 🙋 Ett flaky test du inte hinner laga?

A. Kör det tills det blir grönt
B. Tar bort det och glömmer det
C. Stänger av det **med en förklaring och en påminnelse**, och lagar det snart

**Svar: C.**

```csharp
[Fact(Skip = "Flaky: beror på klockan. Lagas i ärende 42.")]
```

*"Bad Blood"*, som Taylor Swift säger: har man dålig kemi i bygget slutar alla lita på **alla** tester, även de bra. 🩸

<!-- Källa: låttiteln "Bad Blood", Taylor Swift, album 1989 (2014) (Wikipedia: https://en.wikipedia.org/wiki/Bad_Blood_(Taylor_Swift_song)). Bara titeln citeras. xUnit: Skip-parametern på [Fact] är xUnit.net 2.x. -->

---

## 🍰 Marcus tips

Ett flaky test är som en **brandvarnare som tjuter utan brand**. Första gången springer du ut. Tredje gången tar du ur batteriet. Och då brinner det en dag på riktigt.

Min regel: **ett rött test ska alltid betyda något.**

Och mät täckning som du provsmakar kladdkakan: för att hitta det du glömt, inte för att få en gyllene stjärna.

---

## 🧠 Fundera själv

Titta i er kod:

1. Finns en `DateTime.Now`, en `Random` eller ett riktigt nätanrop som ett test **beror på**?
2. Vilken klass i er chatbox skulle få **0 %** täckning idag?

Tisdag: övningarna. Onsdag: tentan. 🎅
