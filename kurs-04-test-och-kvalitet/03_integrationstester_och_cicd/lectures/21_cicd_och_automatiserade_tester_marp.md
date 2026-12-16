---
marp: true
theme: nion-dark
paginate: true
footer: "© 2025–2026 Nion Education. Får inte användas av andra skolor utan tillstånd."
---

<!-- _class: title -->

# 🤖 CI/CD och automatiserade tester

Roboten som testar åt dig, varje gång

Marcus Ackre Medina · YRGO · CLO26

![w:520](images/cicd_nissarna_rullband.png)

---

## Berättelsen: fredag, 23:58

Nisse Knut är trött. Han har jobbat hela veckan på släde-programmet.

> **Knut:** Klart! Bara en liten ändring till i lastningskoden...
> **Knut:** *(trycker push)* Det är ju bara en rad. Vad kan gå fel?
> **Knut:** Jag testar inte. Det blir bra. God natt!

Han släcker lampan.

![w:380](images/kalender_jul.png)

---

## Måndag, 07:30

Tomten står vid släden. Den startar inte.

> **Tomten:** Knut! Släden vägrar åka!
> **Knut:** Det funkade på min dator!
> **Tomten:** Din dator står inte i Lappland, Knut.
> **Pyssel:** Någon ändrade lastningskoden i fredags...

Alla tittar på Knut. Knut tittar på sina skor. 👀

![w:360](images/tomte_last_fel.png)

---

## Cliffhangern

Knut gjorde inget **ont**. Han var bara trött.

Det fanns **testerna** som hade sagt "stopp!" på fredagskvällen. Ingen körde dem.

**Frågan:** hur får vi det att *inte spela någon roll* om Knut är trött, glömsk eller har bråttom?

Svaret är en robot. Den heter **CI**. 🤖

![w:340](images/slade_lyfter_inte.png)

---

## Skrik om du kan svaret

Tänk på vad du gör **idag** när du har ändrat något i din kod.

**Fråga:** Hur vet du att du inte har förstört något som funkade förut?

Tänk först. Svaret kommer på nästa bild.

![w:300](images/onskelista.png)

---

## Svar

- Du **kör testerna själv**, och hoppas att du kommer ihåg det
- Du kör dem **på din dator**, med din version av allt
- Du litar på att **alla andra i teamet** också gör det

Tre gånger "och hoppas". Det är ingen plan, det är ett önskeläge. 🎁

![w:360](images/detektiv_tomte.png)

---

## CI och CD: vad betyder det?

| Förkortning | Betyder | Gör |
|---|---|---|
| **CI** | Continuous Integration | Bygger och testar koden **varje gång** någon laddar upp |
| **CD** | Continuous Delivery | Förbereder något färdigt att skicka ut |
| **CD** | Continuous Deployment | Skickar ut det **automatiskt** |

Idag handlar det om **CI**: roboten som bygger och kör testerna.

![w:300](images/scrum_cykel.png)

Allt som roboten kör kallas en **pipeline**, en rullande bana: hämta kod, bygg, testa, rapportera.

---

## Historik-krok: veckor av panik

Förr jobbade team ofta var för sig i **veckor**, och slog sedan ihop allt på en gång.

Vad tror du hände den dagen? Skrik om du vet! 🗣️

*(Svaret på nästa bild.)*

![w:340](images/spindel_klattrar_ner.png)

---

## Svaret: det tog stopp

Det berättas att det ofta blev **långdragna, oförutsägbara** sammanslagningar: allt gick sönder på en gång, och ingen visste vems ändring som orsakade vad.

Lösningen blev att slå ihop **ofta, i små bitar**, och testa varje gång.

- Termen *Continuous Integration* brukar kopplas till **Grady Booch** (omkring 1991, uppgifterna varierar)
- Kent Beck gjorde det till en av grundreglerna i **Extreme Programming**
- År 2000 skrev **Martin Fowler** och **Matt Foemmel** en känd artikel om det, och 2001 kom verktyget **CruiseControl**

<!-- KÄLLA (kontrollerad 2026-12-15 med WebSearch): Wikipedia "Continuous integration" (Booch 1991, andra källor 1994, därför "uppgifterna varierar"); martinfowler.com/articles/continuousIntegration.html (Fowler och Foemmel, omkring 2000; CI som en av XP:s tolv praktiker); CruiseControl 2001 enligt CircleCI-bloggens historik och en medgrundares förord. Detaljer om hur långdraget det var återges som "det berättas", ej belagt med siffror. -->

---

## Dagens robot heter Actions

Du behöver inget eget bygge-datorrum. **GitHub Actions** är en robot som GitHub lånar ut.

1. Du pushar din kod
2. GitHub startar en **tillfällig dator** (en så kallad *runner*)
3. Datorn hämtar din kod, bygger och kör `dotnet test`
4. Du får en **bock**: ✅ grön eller ❌ röd

Allt styrs av **en textfil** som ligger i ditt repo.

---

## Var ligger filen?

```text
mitt-repo/
├── .github/
│   └── workflows/
│       └── test.yml      <-- roboten läser den här
├── Verkstaden/
├── Verkstaden.Tests/
└── Verkstaden.slnx
```

Mappen **måste** heta `.github/workflows`. Filen får heta vad du vill, men den ska sluta på `.yml`.

![w:340](images/scrumtavla_nissar.png)

---

## Workflow, del 1: när ska roboten köra?

```yaml
name: Tester

on:
  push:
  pull_request:
```

- `name`: namnet du ser i GitHub
- `on`: **vad som startar roboten**
- `push`: varje gång någon pushar
- `pull_request`: varje gång någon öppnar en pull request

Tänk: *"Starta när något händer med koden."*

---

## Workflow, del 2: vem och var?

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    permissions:
      contents: read
```

- `jobs`: ett eller flera jobb. Vi har ett, som heter `test`
- `runs-on`: vilken sorts dator. `ubuntu-latest` är en Linuxdator
- `permissions`: roboten får **bara läsa** koden. Snällt och säkert 🔒

![w:300](images/tomte_product_owner.png)

---

## Workflow, del 3: stegen

```yaml
    steps:
      - name: Hämta koden
        uses: actions/checkout@v7

      - name: Installera .NET
        uses: actions/setup-dotnet@v6
        with:
          dotnet-version: '10.0.x'
```

- `uses`: en **färdig bit** någon annan har skrivit åt oss
- `checkout` hämtar din kod till roboten
- `setup-dotnet` installerar .NET 10

<!-- KÄLLA: versionerna v7 (checkout) och v6 (setup-dotnet) är de som står i actions/setup-dotnet README (Context7, 2026-12-15). Versionsnummer ändras över tid: kolla Marketplace eller repots README när du skriver egen fil. -->

---

## Workflow, del 4: bygg och testa

```yaml
      - name: Återställ paket
        run: dotnet restore

      - name: Bygg
        run: dotnet build --no-restore

      - name: Kör testerna
        run: dotnet test --no-build --verbosity normal
```

- `run`: ett **kommando**, precis som i din terminal
- Misslyckas ett steg stannar roboten och bocken blir **röd**

Samma kommandon som du kör själv. Inget magiskt.

---

## 🌟 Wow: du gör ingenting alls

<!-- WOW-MOMENT: push och bocken blir grön av sig själv. Marcus pushar live, en gul snurra blir en grön bock efter en halv minut. Sedan pushar han en ändring som bryter ett test, och bocken blir röd, utan att någon har tryckt på något. Reservplan: visa skärmbilder om nätet strular. -->

**Så här känns det:**

Du förväntar dig att du måste *göra* något.
Det vanliga: du kör testerna själv, om du kommer ihåg.
Nu höjer vi insatsen: tänk **fem personer, fyrtio pushar om dagen**.

Och nu kommer twisten, live...

![w:320](images/cicd_nissarna_rullband.png)

---

## Demot, steg för steg

1. Marcus pushar koden: en **gul snurra** 🟡 dyker upp
2. Efter en halv minut: en **grön bock** ✅
3. Marcus byter `<=` mot `>=` i lastningskoden och pushar
4. Efter en halv minut: ett **rött kryss** ❌ och ett mejl

**Ingen tryckte på någon knapp.** Roboten gjorde det.

Och det röda är poängen: roboten hittade felet **innan** Tomten stod vid släden. 🎅

---

## Röd bock är värdefull

En röd bock är inte en bestraffning. Den är en **vän som säger ifrån** i tid.

- Röd på fredagskvällen: **billigt**, du fixar det direkt
- Röd på måndag morgon vid släden: **dyrt**

När bygget blir rött: ta ett djupt andetag och, som Taylor Swift sjöng 2014 i *Shake It Off*, skaka av dig det. Sedan läser du felet och lagar det. 💃

<!-- KÄLLA: låttiteln "Shake It Off", Taylor Swift, singel augusti 2014 från albumet 1989 (Wikipedia och Songfacts, kontrollerad med WebSearch 2026-12-15). Endast titeln används: textrader återges inte, eftersom sångtexter är upphovsrättsskyddade och inte kunde verifieras ordagrant. -->

![w:300](images/tomte_shake_it_off.png)

---

## Skrik om du kan svaret: rött eller grönt?

Vad händer med bocken om du...

1. ...skriver ett test som **felar** och pushar?
2. ...glömmer att pusha en **fil** som bygget behöver?
3. ...pushar kod som **inte kompilerar**?
4. ...pushar kod där **alla tester är gröna**?

Fundera först. Svar på nästa bild.

---

## Svar

1. ❌ **Rött.** Testet felar, det är hela poängen
2. ❌ **Rött.** Roboten ser bara det du pushade, och bygget faller. *"Det funkade på min dator"*
3. ❌ **Rött.** Bygget (`dotnet build`) stoppar redan i steg tre
4. ✅ **Grönt.** Det betyder: *"inget av det vi bestämt oss för att kolla har gått sönder."* Det betyder inte "buggfritt"

Grönt är ett löfte, inte en garanti.

![w:300](images/fuskaren.png)

---

## När roboten alltid är sur

Det finns en sorts rött som är **farligt**: det som alltid är rött, så alla slutar titta.

Tänk dig en pipeline som fallerar **varje** dag. Efter en vecka säger teamet *"äh, den är alltid röd"*, och i den stunden **fungerar den inte längre**. Som Taylor Swift sjöng 2012, **We Are Never Ever Getting Back Together**: ett bygge som alltid är rött och en grupp som ignorerar det har gjort slut. 💔

**Regel:** rött fixas **först**, före nya funktioner.

![w:300](images/sabotor.png)

<!-- KÄLLA: låttiteln "We Are Never Ever Getting Back Together", Taylor Swift, singel 13 augusti 2012 från albumet Red (Wikipedia, Songfacts, WebSearch 2026-12-15). Endast titeln används, ingen textrad. -->

---

## Nyckeln hör inte hemma i filen

Din chatbox ska prata med en riktig AI, och det kräver en **nyckel**.

- Skriv **aldrig** nyckeln i `test.yml` eller i koden
- Dina tester använder en **mock** (från onsdag förra veckan), så de **behöver ingen nyckel**
- Ska roboten ändå använda en hemlighet: GitHub har **Secrets**, som skrivs som `${{ secrets.NAMN }}`

Det är därför mockning var viktig: testerna går att köra **överallt**, även på en robot som aldrig fått nyckeln. 🔒

![w:300](images/tomte_vettskramd.png)

---

## Vad bör roboten köra?

| Ska med | Ska inte med |
|---|---|
| Unit tests (snabba) | Tester som ringer en riktig AI |
| Integrationstester (SQLite i minnet) | Tester som bara funkar på en dator |
| Bygget (`dotnet build`) | Tester som beror på klockan eller slumpen |

Roboten ska vara **snabb och pålitlig**. Tar den tio minuter slutar folk vänta på den.

Det du lärde dig i måndags (flaky tests, fake clock) är precis det som gör en pipeline trovärdig.

![w:300](images/flaky_klocka.png)

---

## Från CI till CD

Idag stannar vi vid **CI**: bygg och testa.

Nästa steg (CD) är att roboten också **paketerar** och **skickar ut** koden. Samma idé, fler steg i `steps`:

- bygg ett paket (`dotnet publish`)
- spara det som **artefakt**: en fil som roboten lämnar efter sig
- skicka det till en server eller ett Docker-register

Det hör till senare kurser. Idag räcker det att du vet att det finns. 🚀

![w:300](images/nissar_sprint.png)

---

## Marcus yrkestips

**Lägg upp roboten på dag ett i ett projekt**, inte på dag trettio.

Det tar tio minuter första dagen. Att lägga till den i ett stort projekt som aldrig körts tar en vecka, för då är allt rött.

**Vardagsliknelse:** det är som att smaka på kladdkaksmeten **medan** du bakar, inte när gästerna redan tagit andra tuggan. 🍫

---

## Skriv själv: tre meningar

1. Vad är **CI**?
2. Vad gör `on: push`?
3. Varför är en röd bock **bra**?

Tre minuter, utan att kolla.

Sedan: övningen **Din första workflow-fil**, som du kan göra över jul i ditt eget repo.

![w:320](images/nisse_lon.png)
