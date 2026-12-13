# User stories, use cases och Gherkin: från önskan till test

> Den här texten hör ihop med föreläsningen *User stories, use cases och Gherkin* ([📝 User stories, use cases och Gherkin](../lectures/12_user_stories_use_cases_gherkin_marp.md)) och övningarna [🟢 Skriv user stories: Tomtens önskelista](../exercises/skriv_user_stories_tomtens_onskelista.md), [🟢 Use case eller user story?](../exercises/use_case_eller_user_story.md) och [🟢 Gherkin: från story till scenario (och vidare till test)](../exercises/gherkin_fran_story.md).

Barnen skriver brev till tomten. Ett brev säger: *"Jag vill ha något roligt."* Ett annat: *"Cykel."* Ett tredje: *"En röd cykel med ringklocka, och jag ska kunna åka den själv utan stödhjul. Tack!"*

Vilket brev är lättast att uppfylla? Och viktigare: vilket går att **kontrollera** när paketet är öppnat?

Det är poängen med den här texten. Ett krav som inte går att kontrollera går inte att testa. Och ett krav som går att skriva som ett test går att bygga.

---

## User story: ett önskemål, sett från användaren

En **user story** är en mening om vad en användare vill göra, och varför. Formatet är:

> **Som** *roll* **vill jag** *göra något* **så att** *jag får ett värde*.

Exempel från verkstaden:

> Som **barn** vill jag **skriva en önskelista** så att **tomten vet vad jag hoppas på**.

> Som **nisse** vill jag **se vilka paket som är oinslagna** så att **jag vet vad jag ska slå in härnäst**.

Tre delar, tre frågor: *Vem? Vad? Varför?* Särskilt "varför" är viktigt. Utan det bygger du saker som ingen behöver.

Det är **inte** en teknisk uppgift. "Lägg till en kolumn i databasen" är ingen user story. Den hör hemma *inuti* en story, som en av uppgifterna för att uppfylla den.

### Är storyn bra? INVEST

En tumregel för att bedöma en story är **INVEST**. Varje bokstav är en egenskap:

| Bokstav | Engelska | Betyder | Tomteexempel |
|---|---|---|---|
| **I** | Independent | Går att bygga utan att vänta på andra stories | Inslagning kan byggas utan att tågbanan är klar |
| **N** | Negotiable | Detaljerna kan diskuteras, det är en samtalsstart | "Röd eller blå cykel? Vi pratar." |
| **V** | Valuable | Ger värde åt någon | Ett barn blir glatt |
| **E** | Estimable | Teamet kan uppskatta storleken | "Det tar ungefär en dag" |
| **S** | Small | Ryms i en sprint, helst några dagar | Inte "bygg hela verkstaden" |
| **T** | Testable | Går att kontrollera om den är klar | "Paketet har rätt namnlapp" |

Faller en story på ett av dem? Skriv om den eller dela upp den. Ofta är det **S** (för stor) och **T** (går inte att testa) som slår först.

### Acceptanskriterier: hur ser vi att den är klar?

Till varje story hör **acceptanskriterier**: konkreta villkor som måste vara sanna för att storyn ska räknas som klar. Det är de som gör storyn *testbar*.

> **Story:** Som barn vill jag skriva en önskelista så att tomten vet vad jag hoppas på.
>
> **Acceptanskriterier:**
> - Jag kan lägga till en önskning med ett namn.
> - En tom önskning sparas inte.
> - Samma önskning två gånger räknas bara en gång.
> - Listan visar önskningarna i den ordning jag skrev dem.

Känner du igen dem? Det här är precis reglerna för `WishList` från veckan med TDD. Varje kriterium blir minst ett test.

---

## Use case: hela samtalet mellan användare och system

Ett **use case** (användningsfall) beskriver **steg för steg** hur en **aktör** (en användare eller ett annat system) uppnår ett mål, inklusive vad som händer när det går fel.

Exempel: *Skicka önskelista*

| Fält | Innehåll |
|---|---|
| **Aktör** | Barn |
| **Mål** | Få sin önskelista till tomten |
| **Förutsättning** | Barnet har ett konto |
| **Huvudflöde** | 1. Barnet öppnar sin lista. 2. Barnet lägger till önskningar. 3. Barnet trycker på *Skicka*. 4. Systemet bekräftar att listan är skickad. |
| **Alternativt flöde** | 3b. Listan är tom: systemet visar "Skriv minst en önskning först". |
| **Resultat** | Tomten har listan |

### Use case eller user story?

De löser ungefär samma problem på olika sätt. Ingen är bättre. Du väljer efter situationen.

| | **User story** | **Use case** |
|---|---|---|
| **Längd** | En mening plus acceptanskriterier | Ofta en halv till en hel sida |
| **Detaljnivå** | Låg, öppnar för samtal | Hög, beskriver alla steg |
| **Fokus** | *Varför*: värdet för användaren | *Hur*: flödet mellan aktör och system |
| **Felsituationer** | I acceptanskriterierna | Egna alternativa flöden |
| **Passar bra i** | Scrum, korta sprintar, tät kontakt | Större system, avtal, formella krav |
| **Att testa** | Acceptanskriterierna blir tester | Varje flöde blir ett testfall |
| **Tomteversion** | Lappen på tavlan i verkstaden | Instruktionsboken för släden |

Tumregel: **story** när teamet och Product Owner pratar mycket med varandra. **Use case** när något är komplext, när många system är inblandade, eller när någon utomstående kräver att allt skrivs ner.

I praktiken blandas de ofta: en story på tavlan och ett use case som bilaga för de krångliga delarna.

---

## Gherkin: acceptanskriterier som både människor och datorer läser

Acceptanskriterier på vanlig svenska kan tolkas olika. "Tom önskning sparas inte", men vad *händer* då? Visas ett fel? Ignoreras den tyst?

**Gherkin** är ett litet, strukturerat språk för att skriva exempel på hur systemet ska bete sig. Det används i **BDD**, *Behaviour-Driven Development* (beteendedriven utveckling): du beskriver *beteendet* först, i ett språk som både Product Owner, testare och utvecklare förstår.

Ett Gherkin-scenario har tre delar:

| Nyckelord | Betyder |
|---|---|
| **Given** (givet) | Utgångsläget. Hur världen ser ut innan. |
| **When** (när) | Handlingen. Vad användaren gör. |
| **Then** (så) | Det förväntade resultatet. |

```gherkin
Scenario: En tom önskning sparas inte
  Given en önskelista utan några önskningar
  When barnet försöker lägga till en tom önskning
  Then ska listan fortfarande vara tom
  And barnet ska få veta att önskningen inte sparades
```

Med `And` lägger du till fler villkor av samma sort. Du kan också använda `But` ("men").

Hela filen brukar börja med en `Feature`, som är storyn, följd av flera scenarier:

```gherkin
Feature: Önskelista
  Som barn vill jag skriva en önskelista
  så att tomten vet vad jag hoppas på

  Scenario: Lägga till en önskning
    Given en tom önskelista
    When barnet lägger till "Cykel"
    Then ska listan innehålla "Cykel"

  Scenario: Samma önskning två gånger
    Given en önskelista som innehåller "Cykel"
    When barnet lägger till "cykel"
    Then ska listan fortfarande innehålla en enda önskning
```

Läs scenariona högt. Förstår du dem utan att kunna programmera? Då är de bra.

Skriv gärna Gherkin på svenska när du pratar med icke-tekniska personer. Nyckelorden `Given`, `When`, `Then` är de som är standard, och de är bra att kunna på engelska.

---

## Från Gherkin till test: samma tre steg

Nu kommer den fina delen. Minns du **AAA** från vecka 50?

| Gherkin | AAA i xUnit | Betyder |
|---|---|---|
| **Given** | **Arrange** | Förbered utgångsläget |
| **When** | **Act** | Gör handlingen |
| **Then** | **Assert** | Kontrollera resultatet |

Det är **exakt samma tankesätt**, bara olika ord. Ett Gherkin-scenario är ett test på människospråk. Ett xUnit-test är samma sak på C#.

Scenariot "Samma önskning två gånger" blir:

```csharp
[Fact]
public void Same_wish_twice_is_counted_once()
{
    // Given en önskelista som innehåller "Cykel"  (Arrange)
    var list = new WishList();
    list.Add("Cykel");

    // When barnet lägger till "cykel"  (Act)
    var added = list.Add("cykel");

    // Then ska listan fortfarande innehålla en enda önskning  (Assert)
    Assert.False(added);
    Assert.Single(list.Wishes);
}
```

Titta på kommentarerna: de är scenariots rader, ordagrant. Så här kopplas en önskan från Product Owner hela vägen till ett grönt eller rött test.

### Hela kedjan

```mermaid
flowchart LR
    A[User story] --> B[Acceptanskriterier]
    B --> C[Gherkin-scenarier]
    C --> D[xUnit-tester]
    D --> E[Kod som gör testet grönt]
```

Och här knyter vi ihop det med **TDD** från förra veckan. Du skriver testet *först* (rött), sedan koden (grön), sedan städar du (blå). Gherkin-scenariot är det som talar om *vilket test du ska skriva först*. Varje scenario är ett varv i röd-grön-blå.

Och det hänger i sin tur ihop med **Definition of Done** från förra texten: när alla scenarier är gröna är storyn klar.

---

## Tre vanliga fällor

1. **För tekniskt språk i Gherkin.** "When metoden Add anropas med null." Product Owner förstår inte det. Skriv som användaren, inte som programmeraren.
2. **För många steg i ett scenario.** Ett scenario testar *en* sak. Blir det långt: dela upp.
3. **Stories som är uppgifter.** "Skapa tabell för önskningar" är en uppgift, inte en story. Fråga: vem vill ha det här, och varför?

## Sammanfattning på en minut

- **User story:** Som *roll* vill jag *göra* så att *värde*. Bedöm den med **INVEST**.
- **Acceptanskriterier** talar om när storyn är klar.
- **Use case** är den längre, stegvisa varianten med aktör och flöden.
- **Gherkin** (Given, When, Then) skriver kriterierna som exempel.
- **Given = Arrange, When = Act, Then = Assert.** Ett scenario blir ett test.

## Prata om det

1. Ta ett av barnens brev överst i texten. Skriv om det till en bra user story.
2. Varför är "så att ..." en så viktig del av en story?
3. När skulle du välja ett use case i stället för en story i ett riktigt projekt?
4. Varför passar Gherkin så bra ihop med TDD?
5. Hitta en story i ett program du själv använder (en app, ett spel) och skriv två acceptanskriterier för den.

## Läs mer

[Gherkin Reference (Cucumber)](https://cucumber.io/docs/gherkin/reference/)

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
