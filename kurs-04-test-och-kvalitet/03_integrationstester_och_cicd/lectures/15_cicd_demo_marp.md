---
marp: true
theme: nion-dark
paginate: true
footer: "© 2025–2026 Nion Education. Får inte användas av andra skolor utan tillstånd."
---

<!-- _class: title -->

# 🤖 CI/CD på 15 minuter

En demo. Inte tentastoff, bara kul att se.

Marcus Ackre Medina · YRGO · CLO26

![w:520 Nissar vid ett rullband med paket](images/cicd_nissarna_rullband.png)

<!-- Workflow-filen är hämtad från 21_cicd_och_automatiserade_tester_marp.md (bonusen över jul). Fördjupning och övning: cicd_och_github_actions.md och din_forsta_workflow.md. -->

---

## Fredag 23:58

Nisse Knut är trött. En liten ändring i lastningskoden, **push**, och han hoppar inte över testerna... han bara glömmer dem. God natt!

Måndag morgon startar inte släden. *"Det funkade på min dator!"*

*"Din dator står inte i Lappland, Knut."* 😅

Testerna hade sagt **stopp**. Ingen körde dem.

![w:340 Tomten och nissar vid en släde som inte startar](images/tomte_last_fel.png)

---

## Roboten

**CI** (continuous integration) = en robot som bygger och testar **varje gång någon pushar**. Knut får vara trött. Roboten är det aldrig.

**CD** (continuous delivery) = roboten lägger dessutom ut den färdiga programvaran åt dig.

Hela kedjan (hämta, bygg, testa, leverera) kallas en **pipeline**. Den kan **stoppa** koden på vägen om något är rött.

Roboten vi tittar på idag heter **GitHub Actions**. Du beskriver vad den ska göra i en **YAML-fil** i din repo, i mappen `.github/workflows`.

---

## En fil, så är roboten igång

`.github/workflows/test.yml`

```yaml
name: Tester

on:
  push:
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Hämta koden
        uses: actions/checkout@v7

```
---

```yaml
      - name: Installera .NET
        uses: actions/setup-dotnet@v6
        with:
          dotnet-version: '10.0.x'

      - name: Återställ paket
        run: dotnet restore

      - name: Bygg
        run: dotnet build --no-restore

      - name: Kör testerna
        run: dotnet test --no-build --verbosity normal

      - name: Spärra under 90 % test-coverage
        run: dotnet test /p:CollectCoverage=true /p:Threshold=90 /p:ThresholdType=line /p:ThresholdStat=total
```

---

## Spärren: under 90 % blir bocken röd

Sista steget stoppar koden om mindre än **90 %** av raderna testas. Det kräver paketet `coverlet.msbuild` i testprojektet:

```bash
dotnet add package coverlet.msbuild
```

---

## 🌟 Demo: du gör ingenting alls

1. Jag pushar en ändring.
2. Fliken **Actions** på GitHub vaknar.
3. Roboten hämtar koden, bygger och kör testerna.
4. En **bock** dyker upp: ✅ grön eller ❌ röd.

Och en röd bock är värdefull. Den sa stopp **innan** någon annan drabbades. Inte efter.

---

## Tänk på att

Nycklar (som `OPENROUTER_API_KEY`) hör **inte** hemma i filen. Den ligger i din repo, och repon ser andra. GitHub har **Secrets** för sånt.

Och roboten ska köra era tester, **inte** anropa en riktig AI. Det vet ni redan: ni testar mot en mock. 😉

---

## 🍰 Marcus tips

CI är som att ha en **granne som alltid provsmakar** innan du bjuder gästerna. Hen blir aldrig trött, aldrig stressad och glömmer aldrig.

Vill du prova själv över jul? Övningen **Din första workflow-fil** finns, och den kan göra er inlämning bättre. Helt frivilligt. 🎄
