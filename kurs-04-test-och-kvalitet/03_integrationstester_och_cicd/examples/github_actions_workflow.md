# GitHub Actions: en workflow som bygger och testar

> I det här exemplet bygger du roboten del för del. Koden är den **riktiga** filen, och kommandona i den är provkörda mot Tomtens Verkstaden-projekt (ett klassbibliotek, ett xUnit-projekt och en lösning), där de gav grönt: bygge utan fel och alla tester godkända.

**Förutsättning:** du har ett repo på GitHub med en `.slnx`-fil (eller `.sln`) i rotmappen. I vårt exempel heter lösningen `Verkstaden.slnx` (den skapas med `dotnet new sln -n Verkstaden`, som i .NET 10 ger en `.slnx`). Det får bara finnas **en** lösningsfil i mappen, annars vet `dotnet restore` inte vilken den ska använda.

---

## Steg 1: skapa mappen och filen

Roboten letar bara i en bestämd mapp. Skapa den:

```text
.github/workflows/test.yml
```

Lägg märke till att mappen börjar med en punkt och att den heter `workflows` i plural. Fel namn betyder att ingenting händer: roboten ser inte filen.

---

## Steg 2: namn och start

Först berättar vi vad workflowen heter och **när** den ska köra:

```yaml
name: Tester

on:
  push:
  pull_request:
```

Lägg märke till att `push:` och `pull_request:` inte har något efter sig. De betyder "vid alla pushar" och "vid alla pull requests". Du kan senare begränsa till en viss gren, men börja enkelt.

---

## Steg 3: jobb, dator och rättigheter

Nu bestämmer vi vilken sorts dator och vad roboten får göra:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    permissions:
      contents: read
```

Lägg märke till att roboten bara får **läsa** koden (`contents: read`). Den behöver inte mer, och mindre makt är säkrare.

---

## Steg 4: hämta koden och installera .NET

Roboten startar på en tom dator. Den har varken din kod eller .NET:

```yaml
    steps:
      - name: Hämta koden
        uses: actions/checkout@v7

      - name: Installera .NET
        uses: actions/setup-dotnet@v6
        with:
          dotnet-version: '10.0.x'
```

Lägg märke till att `uses` hämtar färdiga bitar och att `with` ger dem inställningar. Versionsnumren (`@v7`, `@v6`) ändras med tiden: kolla verktygens egna sidor när du skriver en ny fil.

---

## Steg 5: bygg och testa

Nu kör vi samma kommandon som du skulle ha kört själv:

```yaml
      - name: Återställ paket
        run: dotnet restore

      - name: Bygg
        run: dotnet build --no-restore

      - name: Kör testerna
        run: dotnet test --no-build --verbosity normal
```

Lägg märke till att stegen körs i ordning och att roboten **stannar** vid första felet. Då blir bocken röd, och du ser exakt vilket steg som föll.

---

## Så ser det ut när det är rött

Provkört med buggen från måndagen (vågen mäter i gram, släden räknar i kilo): bygget går bra, men ett integrationstest faller. Utskriften slutar med raden:

```text
Failed!  - Failed:     1, Passed:    11, Skipped:     0, Total:    12
```

I GitHub syns det som ett rött kryss vid din commit, och du kan klicka dig in och se vilket steg och vilket test som felade. När du lagat enhetsfelet är det grönt igen: **12 av 12**.

---

## Hela koden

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
```

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
