---
marp: true
theme: nion-dark
paginate: true
footer: "© 2025–2026 Nion Education. Får inte användas av andra skolor utan tillstånd."
---

<!-- _class: title -->

# 📝 User stories, use cases och Gherkin

Från tomtens önskelista till ett test som går 🟢

![w:560](images/onskelista.png)

Marcus Ackre Medina · YRGO · CLO26

---

## Det här kan du efter idag

1. Skriva en **user story** i rätt format
2. Kolla den mot **INVEST** och lägga till **acceptanskriterier**
3. Skilja på **use case** och **user story**
4. Skriva ett **Gherkin-scenario** (Given, When, Then) och se hur det blir ett xUnit-test

Mer i notes: [User stories, use cases och Gherkin: från önskan till test](../notes/user_stories_use_cases_gherkin.md).

---

## Problemet: mening som betyder för mycket

Tomten får en lapp från ett barn:

> "Jag vill ha något som är roligt."

- Är det en **leksak**?
- Ett **spel**?
- En **hund**?

Samma mening. Tre helt olika julklappar.

Det är exakt samma problem som med **kundens krav** i ett program.

---

## 🎬 Samma mening, tre program

<!-- WOW-MOMENT: Ta en dålig kundmening och visa att tre olika tolkningar ger tre olika program. Mening: "Systemet ska hantera tomtens önskelistor snabbt." Dela klassen i tre grupper, ge varje grupp en tolkning i hemlighet (1: snabbt = svarar under 1 sekund, 2: hantera = lägga till och ta bort, 3: önskelistor = bara de snälla barnens). Låt varje grupp rita sitt program på tre minuter. Visa alla tre bredvid varandra. Alla tre ser "rätt" ut, men ingen liknar de andra. -->

Kunden säger:

> "Systemet ska hantera tomtens önskelistor snabbt."

| Tolkning | Programmet blir |
|---|---|
| **Snabbt** = svar under 1 sekund | En cache och en snabb databas |
| **Hantera** = lägga till och ta bort | Ett formulär med två knappar |
| **Önskelistor** = bara de snälla barnens | Ett filter på ett fält |

Tre tolkningar, tre helt olika program. Alla tre hävdar att de byggde "det kunden bad om".

![bg right:30% contain](images/detektiv_tomte.png)

---

## 💬 Prata 2 minuter med grannen

**Hur skulle du tolka meningen "Appen ska vara lätt att använda"? Skriv tre olika tolkningar.**

---

## Lösningen: user story

En **user story** är en kort mening om vad någon vill kunna, och varför.

```text
Som <vem>
vill jag <vad>
så att <varför>
```

Exempel:

> **Som** tomte
> **vill jag** se alla önskelistor sorterade efter snällhet
> **så att** jag packar presenterna till de snällaste först.

---

## Varför "så att"?

Utan "så att" vet teamet inte **varför**. Då bygger de fel sak, fast det ser rätt ut.

| Utan | Med |
|---|---|
| "Jag vill ha en knapp" | "Jag vill ha en knapp **så att** jag kan skriva ut listan" |
| Teamet gissar | Teamet kan föreslå något **bättre** |

Det tredje ledet är det viktigaste. 🎁

---

## Fyra bra exempel

1. **Som** nisse **vill jag** markera en present som klar **så att** tomten ser vad som är inpackat.
2. **Som** ren **vill jag** se vilken väg jag ska flyga **så att** jag inte åker vilse.
3. **Som** barn **vill jag** ändra min önskelista **så att** jag kan byta mig till en hjälm.
4. **Som** tomtemor **vill jag** få en lista på saknade pepparkakor **så att** jag kan baka mer.

---

## INVEST: är storyn bra?

| Bokstav | Betyder | Fråga |
|---|---|---|
| **I** | Independent | Kan den byggas utan att vänta på en annan? |
| **N** | Negotiable | Går det att prata om *hur*? |
| **V** | Valuable | Ger den något till kunden? |
| **E** | Estimable | Kan teamet gissa hur stor den är? |
| **S** | Small | Får den plats i en sprint? |
| **T** | Testable | Går det att veta när den är klar? |

---

## Acceptanskriterier

Hur vet vi att storyn är **klar**? Genom **acceptanskriterier**: tydliga punkter som går att kontrollera.

> **Som** tomte **vill jag** se önskelistor sorterade efter snällhet **så att** jag packar de snällaste först.

Acceptanskriterier:

- ✅ Listan visar barnets namn och snällhetspoäng (0 till 10)
- ✅ Högst poäng står överst
- ✅ Vid samma poäng sorteras barnen i alfabetisk ordning
- ✅ En tom lista visar meddelandet "Inga önskelistor än"

Varje punkt går att **testa**. 🟢

---

## 💬 Prata 2 minuter med grannen

**Skriv en user story för något i er egen skolvardag. Ge den två acceptanskriterier.**

Använd "Som, vill jag, så att".

---

## Use case eller user story?

Två sätt att beskriva samma sak, med olika detaljnivå.

| | **User story** | **Use case** |
|---|---|---|
| Längd | En mening | Flera steg, ibland en sida |
| Fokus | Vad och varför | Hur samspelet går, steg för steg |
| Bra för | Planera och prioritera | Förstå ett flöde i detalj |
| Format | "Som, vill jag, så att" | Aktör, förvillkor, huvudflöde, alternativa flöden |

---

## Samma sak, två sätt

**User story:**
> Som barn vill jag skicka min önskelista så att tomten får den.

**Use case: Skicka önskelista**

1. Barnet öppnar sidan
2. Barnet skriver tre önskningar
3. Barnet trycker på "Skicka"
4. Systemet sparar listan
5. Systemet visar "Tack! Tomten har fått den"

*Alternativt flöde:* Listan är tom. Systemet säger "Skriv minst en önskan".

Ofta skriver man **story först**, och use case när något är krångligt.

---

## Gherkin: ett språk som alla förstår 🥒

**Gherkin** låter oss skriva acceptanskriterier som **små berättelser**, så att både kunden och utvecklaren förstår dem.

```gherkin
Scenario: Tomt namn på önskelistan
  Given tomten har en tom önskelista
  When ett barn skickar in en önskan utan namn
  Then visas felet "Skriv ditt namn"
```

Tre nyckelord:

- **Given:** utgångsläget
- **When:** det som händer
- **Then:** det vi förväntar oss

---

## Wow, det är AAA!

Du känner redan igen det från vecka 50:

| Gherkin | AAA i xUnit |
|---|---|
| **Given** | **Arrange**: ställ i ordning |
| **When** | **Act**: gör det som ska testas |
| **Then** | **Assert**: kolla resultatet |

Samma tanke, olika språk. Gherkin är för **människor**, xUnit är för **datorn**.

![bg right:30% contain](images/kalender_jul.png)

---

## Från Gherkin till xUnit

Gherkin:

```gherkin
Scenario: Negativt antal renar
  Given tomten har 10 kakor
  When han delar dem på -5 renar
  Then får han ett tydligt fel
```

xUnit:

```csharp
[Fact]
public void Negative_reindeer_is_refused()
{
    // Given (Arrange)
    int cookies = 10;
    int reindeer = -5;

    // When + Then (Act + Assert)
    Assert.Throws<ArgumentOutOfRangeException>(
        () => CookieJar.CookiesPerReindeer(cookies, reindeer));
}
```

Se hur varje rad i berättelsen blir en rad i testet.

---

## Ett till exempel, med riktig logik

```gherkin
Scenario: Snäll nisse får lön
  Given en nisse har jobbat 40 timmar
  And timlönen är 50 kronor
  When lönen räknas ut
  Then blir lönen 2000 kronor
```

```csharp
[Fact]
public void Forty_hours_at_fifty_gives_two_thousand()
{
    // Given
    var elf = new Elf(hoursWorked: 40, hourlyRate: 50);

    // When
    var pay = elf.CalculatePay();

    // Then
    Assert.Equal(2000, pay);
}
```

---

## 💬 Prata 2 minuter med grannen

**Skriv ett Gherkin-scenario för: "Som tomte vill jag se hur många presenter som är packade."**

Vad är Given? Vad är When? Vad är Then?

---

## Bra Gherkin och dålig Gherkin

| Dåligt | Bra |
|---|---|
| "Given att användaren klickar på knappen och sedan på en annan" | Ett **When** i taget |
| "Then ser det bra ut" | "Then visas texten 'Tack!'" |
| Ett scenario testar fem saker | Ett scenario, en sak |
| Teknikspråk: "databasen har en rad" | Berättarspråk: "barnet finns på listan" |

> Skriv Gherkin så att tomten (som inte kan C#) förstår den.

---

## Hela kedjan

![w:1100](images/story_till_kod_kedjan.png)

Vi går från **kundens ord** till **ett test som datorn kan köra**, utan att tappa bort något på vägen.

---

## Det här tar du med dig

- En **user story**: Som, vill jag, så att
- **INVEST** kollar om storyn är bra
- **Acceptanskriterier** säger när den är klar
- **Use case** beskriver flödet steg för steg
- **Gherkin** (Given, When, Then) är samma sak som **AAA**
- Ett Gherkin-scenario blir ett **xUnit-test**

> Marcus tips: skriv acceptanskriterierna **innan** du skriver koden. Då vet du exakt vad som ska bli grönt.

---

## Nu: övningar

- 📝 [Skriv user stories till tomtens önskelista](../exercises/skriv_user_stories_tomtens_onskelista.md)
- 🔀 [Use case eller user story?](../exercises/use_case_eller_user_story.md)
- 🥒 [Gherkin från en story](../exercises/gherkin_fran_story.md)

Nästa föreläsning: hur vi **gissar** hur lång tid allt tar.
