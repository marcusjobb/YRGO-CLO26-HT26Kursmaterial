---
marp: true
theme: nion-dark
paginate: true
footer: "© 2025–2026 Nion Education. Får inte användas av andra skolor utan tillstånd."
---

<!-- _class: title -->

# Måndag vecka 51

**Scrum, user stories och att gissa tillsammans**

14 december · YRGO · CLO26

![w:520](images/scrumtavla_nissar.png)

---

## Agenda

1. Repetition: vecka 50 (15 min)
2. 🎅 Varför jobba i team?
3. 🗂️ Scrum: roller och ritualer
4. 📝 User stories, use cases och Gherkin
5. 🃏 Estimering och planning poker
6. Backspegel (15 min)

---

## Repetition (15 min)

Sex snabba frågor från förra veckan. **Fundera först**, svar på nästa bild.

1. Vad är ett **unit test**, och varför har vi det?
2. Vad betyder **AAA**?
3. Vilket attribut gör en metod till ett test i xUnit, och vad ska du skriva i `Assert`?
4. Vad betyder **röd, grön, blå** i TDD?
5. Vilka **gränsvärden** testar du för ett tal, och vilka för en `string`?
6. Du skriver testet först och det går 🟢 direkt. Är det bra eller dåligt?

---

## Svar

1. Ett litet test som kollar **en sak** i en liten bit kod, snabbt och automatiskt. Vi har det för att hitta felet innan tomten gör det på julafton.
2. **Arrange** (ställ i ordning), **Act** (gör det som ska testas), **Assert** (kolla resultatet).
3. `[Fact]`. I `Assert` jämför du det du fick med det du **förväntade** dig, till exempel `Assert.Equal(3, result)`.
4. 🔴 Skriv ett test som faller. 🟢 Skriv minsta möjliga kod så det går grönt. 🔵 Städa koden, med testet som skyddsnät.
5. Tal: `0`, negativt, väldigt stort, precis vid gränsen. Text: `null`, `""`, `"   "`, konstig text.
6. Dåligt, eller åtminstone misstänkt. Ett test som aldrig varit rött har du aldrig sett **fånga** något. Kolla att det testar det du tror.

---

## Dagens ämnen

Idag lär vi oss **hur ett team jobbar**. Ingen kod, men mycket tomtar.

- **10:** [🎅 Varför jobba i team?](10_varfor_team_marp.md)
- **11:** [🗂️ Scrum: roller och ritualer](11_scrum_roller_och_ritualer_marp.md) · notes: [Scrum: roller, ritualer och varför testning trivs där](../notes/scrum_roller_och_ritualer.md)
- **12:** [📝 User stories, use cases och Gherkin](12_user_stories_use_cases_gherkin_marp.md) · notes: [User stories, use cases och Gherkin: från önskan till test](../notes/user_stories_use_cases_gherkin.md)
- **13:** [🃏 Estimering och planning poker](13_estimering_planning_poker_marp.md) · notes: [Estimering och planning poker: gissa tillsammans, bli klokare](../notes/estimering_planning_poker.md)

> Målet idag är inte att kunna orden. Det är att **känna** hur det är att jobba tillsammans.

---

## Övningar idag

Ni gör dem i grupp, tillsammans, och pratar högt:

- 💬 [Diskussionsämnen: Scrum](../exercises/diskussionsamnen_scrum.md)
- 🎭 [Tomtens Scrum-rollspel](../exercises/tomtens_scrum_rollspel.md)
- 📝 [Skriv user stories till tomtens önskelista](../exercises/skriv_user_stories_tomtens_onskelista.md)
- 🔀 [Use case eller user story?](../exercises/use_case_eller_user_story.md)
- 🥒 [Gherkin från en story](../exercises/gherkin_fran_story.md)
- 🃏 [Planning poker: tomten](../exercises/planning_poker_tomten.md)
- 🔎 [Vad är fel med sprinten?](../exercises/vad_ar_fel_med_sprinten.md)

Alla börjar med 🟢. Börja där.

---

## Backspegel (15 min)

**Skriv själv först** (3 minuter), utan att fråga grannen:

1. Vilka tre roller finns i Scrum, och vad gör varje roll?
2. Vad är en user story, och hur ser den ut?
3. Varför är poäng inte timmar?
4. Vad var roligast, och vad var svårast?

Sedan tar vi några snabba frågor tillsammans.

---

## Det här gjorde vi

- Vi pratade om **varför** man jobbar i team
- Vi lärde oss **Scrum**: roller, sprint, daily, review och retro
- Vi skrev **user stories** och gjorde dem till **Gherkin**
- Vi spelade **planning poker** och såg hur olika vi tänker

---

## Härnäst

**Onsdag 16 december:**

- 🔁 **Repetition:** Scrum och user stories
- 🧸 **Mockning:** låtsasdelar som gör testet stabilt
- 💉 **Dependency Injection:** så att man *kan* byta ut delarna
- 🔗 **Integrationstester:** när delarna ska fungera tillsammans

**Läxan:** [Scrum i vardagen](../exercises/laxa_scrum_i_vardagen.md). Ingen deadline, gör den till tisdag eller torsdag.

Vi ses på onsdag! 🎅
