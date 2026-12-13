# 🟢 Gherkin: från story till scenario (och vidare till test)

Pepparkaksbagaren har ett problem. Hon skrev en story, nissarna byggde något, och när hon såg det sa hon: *"Nej, det var inte det jag menade."* Alla blev ledsna. Tomten suckade och sa: *"Nästa gång skriver vi ett exempel först. Ett riktigt, med siffror."*

Det är precis vad **Gherkin** gör. Det är ett sätt att skriva exempel på hur något ska bete sig, med tre små ord: **Given** (utgångsläget), **When** (något händer), **Then** (så här blir det). Alla kan läsa det: kunden, testaren och utvecklaren.

Och det bästa: ett Gherkin-scenario är nästan ett **test** redan. Du har skrivit tester sedan förra veckan, så du är närmare än du tror. 🎅

Bakgrund: [User stories, use cases och Gherkin: från önskan till test](../notes/user_stories_use_cases_gherkin.md) och [📝 User stories, use cases och Gherkin](../lectures/12_user_stories_use_cases_gherkin_marp.md).

---

## Mål

- Du kan skriva ett scenario med Given, When, Then.
- Du hittar **gränsfall** (null, tom, 0, gränsvärden) som du lärde dig förra veckan.
- 🟡 Du kan översätta ett scenario till ett xUnit-test.
- 🔴 Du kan skriva en **Scenario Outline** och koppla den till `[Theory]`.

**Tid:** 50 till 70 minuter. De gröna är kärnan, gult och rött är extra.

---

## Kort om Gherkin

```gherkin
Feature: Packa släden

  Scenario: Släden är under viktgränsen
    Given släden har en viktgräns på 500 kg
    And paketen väger 120 kg tillsammans
    When renskötaren lastar paketen
    Then markeras släden som "redo"
```

- **Feature** är det stora, ofta en story.
- **Scenario** är ett konkret exempel.
- **Given** beskriver *hur det ser ut innan*.
- **When** är *det som händer* (en enda sak, helst).
- **Then** är *vad vi ska se efteråt*.
- **And** och **But** lägger till fler rader av samma slag.

Skriv Gherkin **på svenska eller engelska**, men blanda inte i samma fil. Här skriver vi nyckelorden på engelska (Given/When/Then), eftersom verktygen förväntar sig det, och själva texten på svenska.

---

## 🟢 Övning 1: Tre stories blir tre scenarier

Här är tre stories. Skriv **ett scenario** (huvudflödet) för var och en med Given, When och Then.

```
Story A:
Som pepparkaksbagare vill jag veta hur många kakor som är kvar
så att jag kan baka mer i tid.

Story B:
Som renskötare vill jag att systemet räknar ut totalvikten på presenterna
så att släden inte blir för tung.

Story C:
Som Tomten vill jag kunna markera ett brev som "läst"
så att jag inte läser samma brev två gånger.
```

<details>
<summary>Tips</summary>

- Hitta ett **konkret** exempel med riktiga siffror. "Vissa kakor" är dåligt, "120 kakor" är bra.
- Given är *utgångsläget*, When är *en händelse*, Then är *det man kan se eller mäta*.
- Skriv så att en nisse som aldrig sett systemet förstår.

</details>

<details>
<summary>Lösningsförslag</summary>

```gherkin
Scenario: Se antal kakor kvar
  Given bagaren har bakat 200 kakor
  And 80 kakor har skickats iväg
  When bagaren öppnar lagerlistan
  Then visas "120 kakor kvar"

Scenario: Räkna ut totalvikt
  Given tre presenter väger 2 kg, 5 kg och 3 kg
  When renskötaren öppnar vikten
  Then visas totalvikten 10 kg

Scenario: Markera brev som läst
  Given ett oläst brev finns i listan
  When Tomten markerar brevet som läst
  Then försvinner brevet från "olästa"
  And brevet finns kvar under "lästa"
```

Din formulering får vara annorlunda. Håll koll på att varje *Then* går att kontrollera utan att tycka något.

</details>

---

## 🟢 Övning 2: Hitta gränsfallen

Förra veckan lärde vi oss testa det som lätt går fel: **null, tom, noll och gränsvärden**. Det gäller i Gherkin också. Ta dina tre scenarier från Övning 1 och skriv **minst ett gränsfallsscenario** till varje.

Inspiration:

| Tänk på | Exempel |
|---|---|
| **Tom** | Inga kakor alls. Inga presenter alls. |
| **Noll** | Alla kakor är slut. Vikten är 0 kg. |
| **Null / saknas** | Ett brev utan text. En present utan angiven vikt. |
| **Gräns** | Exakt 500 kg när gränsen är 500. 501 kg. |
| **Negativt** | -3 kakor. (Hur ens?) |

<details>
<summary>Tips</summary>

Fråga *"Vad händer om det är precis på gränsen?"* Det är där buggar gillar att bo.

</details>

<details>
<summary>Lösningsförslag</summary>

```gherkin
Scenario: Inga kakor kvar
  Given bagaren har bakat 200 kakor
  And 200 kakor har skickats iväg
  When bagaren öppnar lagerlistan
  Then visas "0 kakor kvar"

Scenario: Inga presenter alls
  Given inga presenter finns i släden
  When renskötaren öppnar vikten
  Then visas totalvikten 0 kg

Scenario: Exakt på viktgränsen
  Given släden har en viktgräns på 500 kg
  And paketen väger 500 kg tillsammans
  When renskötaren lastar paketen
  Then markeras släden som "redo"

Scenario: En kilo över gränsen
  Given släden har en viktgräns på 500 kg
  And paketen väger 501 kg tillsammans
  When renskötaren lastar paketen
  Then visas varningen "För tungt"
  And släden markeras inte som "redo"

Scenario: Brev utan text
  Given ett brev utan någon text finns i listan
  When Tomten öppnar brevet
  Then visas "Inget skrivet"
```

**Det här brukar komma upp:** *"Är exakt 500 kg okej eller för tungt?"* Bra fråga! Det är ett beslut som kunden ska ta. Gherkin tvingar fram frågan, och det är en av dess stora poänger.

</details>

---

## 🟢 Övning 3: Vad är fel med de här scenarierna?

Alla fem har något som gör dem svåra att använda. Hitta felet och skriv om.

```gherkin
A. Scenario: Allt fungerar
     When Tomten gör något
     Then blir det bra

B. Scenario: Packa släden
     Given en släde
     When renskötaren lastar 10 paket, trycker på knappen, väntar 3 sekunder,
          läser varningen och ringer Tomten
     Then allt är klart

C. Scenario: Tänd nosen
     Given Rudolf
     When Rudolf tänder nosen
     Then nosen lyser med exakt rätt ljusstyrka

D. Scenario: Skicka brev
     Given barnet är inloggat
     Then skickas brevet

E. Scenario: Beställa socker
     Given lagret är fullt
     When bagaren beställer 1000 kg socker
     Then det går ändå bra
```

<details>
<summary>Tips</summary>

- Saknas något av Given, When eller Then?
- Gör When mer än en sak?
- Går Then att mäta?
- Är Given ett *utgångsläge* eller bara ett substantiv?

</details>

<details>
<summary>Lösningsförslag</summary>

**A.** *Given saknas, och "gör något" och "blir bra" är för vaga.* Skriv: *Given 120 kakor finns. When bagaren skickar 20. Then visas 100.*

**B.** *When innehåller sex saker.* Ett scenario ska testa **en** sak. Dela upp i flera scenarier. Och "allt är klart" kan inte mätas.

**C.** *"Exakt rätt ljusstyrka" är inte testbart.* Skriv ett konkret värde: *"nosen lyser med minst 800 lumen"*.

**D.** *When saknas.* Det som utlöser något är inte beskrivet. Skriv: *When barnet trycker "Skicka".*

**E.** *Then är en åsikt, inte ett resultat.* Och Given ("lagret är fullt") säger att man inte kan beställa mer, så det här är ett *gränsfall* som måste ha ett riktigt svar: *Then visas "Lagret räcker inte till 1000 kg".*

</details>

---

## 🟢 Övning 4: Skriv ett riktigt scenario ur en egen story

Välj **en** story från [🟢 Skriv user stories: Tomtens önskelista](skriv_user_stories_tomtens_onskelista.md) (eller hitta på en ny). Skriv **tre scenarier**:

1. Det vanliga flödet.
2. Ett gränsfall (tom, null eller noll).
3. Ett fel som användaren gör (till exempel ett tomt fält).

<details>
<summary>Lösningsförslag</summary>

Story: *Som tomtenisse vill jag markera ett brev som dubblett.*

```gherkin
Scenario: Markera ett vanligt brev som dubblett
  Given brev 12 och brev 13 från samma barn finns
  And båda önskar sig "ett tåg"
  When nissen markerar brev 13 som dubblett av brev 12
  Then försvinner brev 13 från "att läsa"
  And brev 13 finns under "dubbletter"

Scenario: Markera dubblett när det bara finns ett brev
  Given endast brev 12 finns
  When nissen försöker markera brev 12 som dubblett av sig självt
  Then visas "Ett brev kan inte vara dubblett av sig självt"
  And ingenting ändras

Scenario: Markera utan att välja originalet
  Given brev 13 är markerat
  When nissen väljer "Markera som dubblett" utan att välja vilket brev det dubblerar
  Then visas "Välj vilket brev det här är en dubblett av"
```

</details>

---

## 🟡 Övning 5: Från scenario till xUnit-test

Ta det här scenariot:

```gherkin
Scenario: Släden är under viktgränsen
  Given släden har en viktgräns på 500 kg
  And paketen väger 120 kg tillsammans
  When renskötaren lastar paketen
  Then markeras släden som "redo"
```

Skriv ett **xUnit-test** med **AAA** (Arrange, Act, Assert). Du behöver ingen riktig kod bakom, bara testets skelett och en tänkt klass `Sleigh` med en metod `Load` som tar totalvikt och returnerar en `bool` (true = redo).

Så här ser skelettet ut:

```csharp
public class SleighTests
{
    [Fact]
    public void ...
    {
        // Arrange

        // Act

        // Assert
    }
}
```

Hjälp med kopplingen:

| Gherkin | AAA |
|---|---|
| **Given** | **Arrange** (förbered) |
| **When** | **Act** (gör) |
| **Then** | **Assert** (kontrollera) |

<details>
<summary>Tips</summary>

- Namnet på testet kan vara själva scenariot, men skrivet som ett påstående: `Sleigh_under_weight_limit_is_ready`.
- `Assert.Equal(true, resultat)` funkar, men `Assert.True(resultat)` är läsbarare.

</details>

<details>
<summary>Lösningsförslag</summary>

```csharp
public class SleighTests
{
    [Fact]
    public void Sleigh_under_weight_limit_is_ready()
    {
        // Arrange
        var sleigh = new Sleigh(weightLimitKg: 500);
        int packagesWeightKg = 120;

        // Act
        bool isReady = sleigh.Load(packagesWeightKg);

        // Assert
        Assert.True(isReady);
    }
}
```

Och med `Assert.Equal`, om du föredrar det:

```csharp
Assert.Equal(true, isReady);
```

Båda fungerar. Men `Assert.True` säger vad du menar, och det är nästan alltid bättre.

Märk hur Given-raderna blev **Arrange** (släde med gräns 500, vikt 120), When blev **Act** (`Load`) och Then blev **Assert**. Så direkt är kopplingen.

</details>

---

## 🟡 Övning 6: Gränsfallen som tester

Skriv två tester till, för de gränsfall du hittade i Övning 2:

1. Exakt 500 kg, då ska släden vara redo.
2. 501 kg, då ska släden **inte** vara redo.

<details>
<summary>Lösningsförslag</summary>

```csharp
[Fact]
public void Sleigh_exactly_at_limit_is_ready()
{
    // Arrange
    var sleigh = new Sleigh(weightLimitKg: 500);

    // Act
    bool isReady = sleigh.Load(500);

    // Assert
    Assert.True(isReady);
}

[Fact]
public void Sleigh_one_kilo_over_limit_is_not_ready()
{
    // Arrange
    var sleigh = new Sleigh(weightLimitKg: 500);

    // Act
    bool isReady = sleigh.Load(501);

    // Assert
    Assert.False(isReady);
}
```

Och en metod som klarar båda:

```csharp
public bool Load(int totalWeightKg)
{
    // Tänk på att lägga till Try Catch
    return totalWeightKg <= WeightLimitKg;
}
```

Ett `<=` i stället för `<` är precis den sortens liten bugg som ett gränsfallstest fångar.

</details>

---

## 🔴 Övning 7: Scenario Outline och Theory

När du har flera scenarier som ser likadana ut, men med olika siffror, kan du slå ihop dem med en **Scenario Outline** och en **Examples**-tabell:

```gherkin
Scenario Outline: Släden kontrollerar vikten
  Given släden har en viktgräns på 500 kg
  When renskötaren lastar paket som väger <vikt> kg
  Then är släden redo: <redo>

  Examples:
    | vikt | redo  |
    | 0    | true  |
    | 120  | true  |
    | 500  | true  |
    | 501  | false |
    | 900  | false |
```

Varje rad i tabellen blir ett eget testfall. I xUnit finns samma sak: **`[Theory]`** med **`[InlineData]`**.

Din uppgift: översätt Outline-scenariot ovan till ett `[Theory]`-test. Samma testkropp för alla fem raderna.

<details>
<summary>Tips</summary>

- `[InlineData(0, true)]` skickar in `0` och `true` som parametrar.
- Metoden tar parametrar som matchar: `int weightKg, bool expectedReady`.
- Tänk på att `<vikt>` i Gherkin blir `weightKg` i C#.

</details>

<details>
<summary>Lösningsförslag</summary>

```csharp
public class SleighWeightTests
{
    [Theory]
    [InlineData(0, true)]
    [InlineData(120, true)]
    [InlineData(500, true)]
    [InlineData(501, false)]
    [InlineData(900, false)]
    public void Sleigh_is_ready_only_within_limit(int weightKg, bool expectedReady)
    {
        // Arrange
        var sleigh = new Sleigh(weightLimitKg: 500);

        // Act
        bool isReady = sleigh.Load(weightKg);

        // Assert
        Assert.Equal(expectedReady, isReady);
    }
}
```

Ett test, fem fall. När testet blir rött skriver xUnit ut vilken rad som föll, så du hittar felet direkt. Och vill du lägga till fler fall är det en rad till.

**Det här brukar komma upp:** *"Varför inte bara en loop?"* Med en loop stannar testet vid första felet, och du ser inte *vilket* fall som felade. Med `[Theory]` är varje rad ett eget test.

</details>

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
