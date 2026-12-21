# CI/CD och GitHub Actions: roboten som testar åt dig

> Den här texten hör ihop med föreläsning 21 (*CI/CD och automatiserade tester*) och övningen `din_forsta_workflow.md`. Du kan läsa den utan bildspelet.

Fredag, 23:58. Nisse Knut har jobbat hela veckan på släde-programmet och är trött. "Bara en liten ändring till i lastningskoden", tänker han, och trycker push. Han testar inte. Det är ju bara en rad. Vad kan gå fel?

Måndag, 07:30. Tomten står vid släden. Den startar inte.

"Det funkade på min dator!" säger Knut.

"Din dator står inte i Lappland, Knut", säger Tomten.

Knut gjorde inget ont. Han var trött. Det fanns tester som hade sagt "stopp" på fredagskvällen, men ingen körde dem. Hur får vi det att inte spela någon roll om Knut är trött, glömsk eller har bråttom? Vi låter en **robot** köra testerna åt oss, varje gång. Den roboten heter **CI**.

---

## Vad betyder CI och CD?

| Förkortning | Fullt namn | Vad den gör |
|---|---|---|
| **CI** | *Continuous Integration* (ungefär "ständig sammanslagning") | Bygger och testar koden **varje gång** någon laddar upp ändringar |
| **CD** | *Continuous Delivery* ("ständig leverans") | Förbereder något färdigt att skicka ut, men en människa trycker på knappen |
| **CD** | *Continuous Deployment* ("ständig utskick") | Skickar ut det helt **automatiskt** när alla tester är gröna |

Ja, förkortningen CD kan betyda två saker. Det bråkar folk om. I den här kursen ligger fokus på **CI**: att roboten bygger och kör testerna.

Allt som roboten gör, från att hämta koden till att rapportera resultatet, kallas en **pipeline** (en rörledning, eller en rullande bana). Koden går in i ena änden och en **bock** kommer ut i andra: grön eller röd.

---

## Lite historik: varför gör vi så här?

Förr kunde ett team jobba var för sig i veckor, och sedan slå ihop allt på en gång. Det berättas att dagen då allt skulle passa ihop ofta blev långdragen och oförutsägbar: allt gick sönder samtidigt, och ingen visste vems ändring som gjorde vad.

Lösningen blev att slå ihop **ofta, i små bitar**, och testa varje gång. Termen *Continuous Integration* brukar kopplas till Grady Booch (omkring 1991, uppgifterna varierar mellan källor). Kent Beck gjorde det till en av de grundläggande metoderna i **Extreme Programming**, och år 2000 skrev Martin Fowler och Matt Foemmel en känd artikel om det. Året därpå, 2001, kom verktyget CruiseControl.

<!-- KÄLLA (WebSearch 2026-12-15): Wikipedia "Continuous integration"; martinfowler.com/articles/continuousIntegration.html; CircleCI "A brief history of DevOps, part III". Booch-årtalet skiljer mellan källorna (1991 eller 1994), därför formuleringen "uppgifterna varierar". Detaljer om hur långdraget det var återges som "det berättas". -->

Idag behöver du inte sätta upp en egen server. **GitHub Actions** lånar ut roboten gratis (inom vissa gränser) till de flesta projekt.

---

## Hur fungerar det?

1. Du **pushar** din kod till GitHub.
2. GitHub startar en **tillfällig dator**, en så kallad *runner*.
3. Datorn **hämtar din kod**, installerar .NET, bygger och kör `dotnet test`.
4. Du får en **bock**: ✅ grön eller ❌ röd. Och ett mejl om den blev röd.
5. Datorn **släcks** och försvinner. Nästa push får en alldeles ny.

Att datorn är ny varje gång är en stor fördel. Den har inte din inställning, ditt cachade paket eller din installerade extra-dll. Om det funkar där, funkar det för alla. **"Det funkade på min dator" slutar vara en ursäkt.** 😄

Allt styrs av **en textfil** som ligger i ditt repo, i mappen `.github/workflows/`.

---

## Workflow-filen, bit för bit

En **workflow** är beskrivningen av vad roboten ska göra. Den är skriven i **YAML**, ett textformat där indrag (mellanslag) betyder något. Använd mellanslag, aldrig tab.

### Namn och start

```yaml
name: Tester

on:
  push:
  pull_request:
```

`name` är det du ser i GitHub. `on` säger **vad som startar roboten**: varje `push` och varje `pull_request` (när någon föreslår en ändring).

### Jobb och dator

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    permissions:
      contents: read
```

Ett **jobb** (`job`) är en grupp steg som körs på en dator. Vi har ett, som vi kallar `test`. `runs-on: ubuntu-latest` är en Linuxdator. `permissions: contents: read` betyder att roboten bara får **läsa** koden. Det är en bra vana: ge roboten så lite makt som möjligt.

### Stegen

```yaml
    steps:
      - name: Hämta koden
        uses: actions/checkout@v7

      - name: Installera .NET
        uses: actions/setup-dotnet@v6
        with:
          dotnet-version: '10.0.x'
```

Varje steg börjar med ett bindestreck. `uses` betyder "använd en färdig bit som någon annan har skrivit". `checkout` hämtar din kod. `setup-dotnet` installerar .NET, och `10.0.x` betyder "senaste 10.0-versionen".

> **Versionsnummer ändras.** `@v7` och `@v6` är de som stod i verktygens egna beskrivningar när den här texten skrevs (december 2026). När du skriver en egen fil: kolla repot (`github.com/actions/setup-dotnet`) eller GitHub Marketplace.

### Bygg och testa

```yaml
      - name: Återställ paket
        run: dotnet restore

      - name: Bygg
        run: dotnet build --no-restore

      - name: Kör testerna
        run: dotnet test --no-build --verbosity normal
```

`run` kör ett **kommando**, precis som i din egen terminal. `restore` hämtar NuGet-paketen, `build` kompilerar och `test` kör testerna. Flaggorna `--no-restore` och `--no-build` betyder "gör inte om det du redan gjort", så det går snabbare. Misslyckas ett steg stannar roboten, och bocken blir röd.

### Spärra på testtäckning

Roboten kan också stoppa koden om för lite av den är testad. Du minns **testtäckning** från måndagen: hur stor del av raderna som körs av testerna. Vi sätter en gräns på **90 %**:

```yaml
      - name: Spärra under 90 % test-coverage
        run: dotnet test /p:CollectCoverage=true /p:Threshold=90 /p:ThresholdType=line /p:ThresholdStat=total
```

Under 90 % blir steget rött, precis som om ett test hade fallerat. Så här läser du kommandot:

| Del | Betyder |
|---|---|
| `CollectCoverage=true` | Mät täckningen när testerna körs |
| `Threshold=90` | Gränsen är 90 |
| `ThresholdType=line` | Räkna **rader** (inte grenar eller metoder) |
| `ThresholdStat=total` | Räkna ihop **alla** projekt, så att ett litet hjälpprojekt inte fäller allt |

Tre saker att veta:

1. **Det krävs ett extra paket.** I testprojektet måste `coverlet.msbuild` finnas: `dotnet add package coverlet.msbuild`. Det som följer med xUnit-mallen, `coverlet.collector`, kan mäta täckning men **kan inte spärra**. Saknas paketet går steget grönt utan att kolla något, så en spärr som inte finns ser ut precis som en spärr som funkar. Kontrollera därför en gång att den kan bli röd (till exempel genom att tillfälligt höja gränsen till 100).
2. **Testprojektet räknas aldrig.** Täckningen mäts på koden som testas, så den ska ligga i ett **annat projekt** än testerna. Ligger allt i samma projekt blir täckningen 0 % och spärren fäller alltid.
3. **Det här steget bygger om koden**, därför står det utan `--no-build`. Mätaren behöver komma åt koden medan den byggs.

90 % är en gräns som är hög men går att nå. Den säger **hur mycket** som testas, inte **hur bra** testerna är. Ett test utan `Assert` ger full täckning och ingen trygghet.

---

## En röd bock är din vän

Det är lätt att se rött som ett straff. Det är tvärtom: det är en vän som säger ifrån **i tid**.

- Rött på fredagskvällen: billigt. Du lagar det direkt.
- Rött på måndag morgon vid släden: dyrt.

När bygget blir rött: andas, skaka av dig det (ja, som Taylor Swift i *Shake It Off*, 2014), läs felet och lagar det. Och en sak till: **rött fixas först**, före nya funktioner. En pipeline som alltid är röd är lika dålig som ingen pipeline alls. Då slutar alla titta på den, och den har gjort slut med teamet, som i *We Are Never Ever Getting Back Together* (2012). 💔

<!-- KÄLLA: låttitlarna enligt Wikipedia och Songfacts, kontrollerade med WebSearch 2026-12-15. Bara titlarna används, inga textrader. -->

Och grönt? Grönt är ett löfte, inte en garanti. Det betyder "inget av det vi bestämt oss för att kolla har gått sönder". Det betyder inte "inga buggar finns".

---

## Nycklar och hemligheter

Tomtens chatbox använder en nyckel för att prata med en AI. Den får **aldrig** stå i `test.yml`, i koden eller i något annat som pushas.

Och här kommer en glad nyhet från onsdagen förra veckan: eftersom dina tester använder en **mock** i stället för den riktiga AI-tjänsten, så **behöver testerna ingen nyckel**. De går att köra överallt, även på en robot som aldrig fått nyckeln.

Behöver roboten ändå en hemlighet till något annat finns **GitHub Secrets**. Du lägger in värdet i repots inställningar och använder det i filen som `${{ secrets.NAMN }}`, utan att själva värdet syns.

---

## Vad ska roboten köra?

| Ska med | Ska inte med |
|---|---|
| Unit tests (snabba) | Tester som ringer en riktig AI |
| Integrationstester (till exempel SQLite i minnet) | Tester som bara funkar på en enda dator |
| Bygget | Tester som beror på klockan eller slumpen (**flaky tests**) |

Roboten ska vara **snabb och pålitlig**. Tar den tio minuter slutar folk vänta på den. Och beror ett test på klockan (som i måndags: `DateTime.Now`) kan det vara grönt idag och rött i morgon utan att någon rört koden. Det kallas ett **flaky test** ("skakigt" test), och det förstör förtroendet för roboten.

---

## Från CI till CD

CI stannar vid "bygg och testa". **CD** tar nästa steg: roboten **paketerar** koden (till exempel med `dotnet publish`), sparar resultatet som en **artefakt** (en fil som roboten lämnar efter sig) och skickar den till en server eller ett Docker-register.

Det är samma idé med fler steg under `steps`. Det hör till senare kurser, men nu vet du att det finns.

---

## Marcus tips

**Lägg upp roboten på dag ett i ett projekt, inte på dag trettio.** Det tar tio minuter första dagen. Att lägga till den i ett stort projekt som aldrig körts tar en vecka, för då är allt rött.

Det är som att smaka på kladdkaksmeten **medan** du bakar, inte när gästerna redan tagit andra tuggan. 🍫

---

## Hela workflow-filen

Spara som `.github/workflows/test.yml` i ditt repo:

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

      - name: Spärra under 90 % test-coverage
        run: dotnet test /p:CollectCoverage=true /p:Threshold=90 /p:ThresholdType=line /p:ThresholdStat=total
```

Det sista steget kräver `coverlet.msbuild` i testprojektet (se *Spärra på testtäckning* ovan).

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
