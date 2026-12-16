# 🤖 Din första workflow-fil

Nisse Knut lärde sig den hårda vägen. Nu ska du bygga **roboten** som hade räddat honom: en workflow som bygger och testar din kod varje gång du pushar.

Det här är en **julövning**. Ingen deadline, ingen som kollar, och du kan göra den när det passar dig under ledigheten. Den bäst använda tiden är kvällen då du ändå ska pusha din chatbox.

> 🟢 **Nivå:** börjar grön. Du behöver ett **GitHub-konto** och ett repo. Du behöver ha läst `cicd_och_github_actions.md` eller sett föreläsning 21.

**Ej provkört på en riktig GitHub-server:** startprojektet och kommandona nedan är provkörda lokalt (bygge utan fel, testerna gröna). Att roboten sedan startar hos GitHub får du se själv. Strular något: läs felutskriften i fliken **Actions**, den är alltid tydlig.

---

## Förberedelser: ett litet projekt

Har du redan ett repo med en lösning och ett testprojekt (till exempel din chatbox)? Använd det och hoppa till Varv 1.

Annars gör du ett pyttelitet:

```bash
mkdir tomtens-robot
cd tomtens-robot
git init
dotnet new gitignore
dotnet new classlib -n Tomtens -f net10.0
dotnet new xunit -n Tomtens.Tests -f net10.0
dotnet new sln -n Tomtens
dotnet sln add Tomtens Tomtens.Tests
dotnet add Tomtens.Tests reference Tomtens
dotnet test
```

Det sista kommandot ska ge **Passed**. Du har nu ett test som inte testar något, men det räcker för att öva roboten.

Skapa ett tomt repo på GitHub och följ GitHubs egna instruktioner för att koppla ihop det med din mapp (`git remote add origin ...`, sedan `git push`). Använd **ditt eget konto**, inget skolkonto behövs.

---

## 🟢 Varv 1: Skapa filen och få en grön bock

1. Skapa mappen `.github/workflows` i roten av ditt repo
2. Skapa filen `test.yml` i den mappen
3. Klistra in workflown från exemplet `github_actions_workflow.md` (längst ned, under *Hela koden*)
4. `git add`, `git commit`, `git push`
5. Gå till ditt repo på GitHub och klicka på fliken **Actions**

**Förutsäg:** efter push, vad ser du i fliken Actions inom en minut? (En körning med din commit-text, först gul snurra, sedan grön bock.)

<details>
<summary>Lösningsförslag</summary>

Filen ska ligga exakt här i repot:

```text
.github/workflows/test.yml
```

Ser du ingen körning alls: kontrollera att mappen heter `workflows` (flertal) och att den ligger direkt under `.github`. Det vanligaste felet är ett skrivfel i mappnamnet, och då ser roboten inte filen.

Ser du ett **rött kryss** på första försöket är det också okej: klicka på körningen och läs vilket steg som felade. Är det `dotnet restore` som klagar att den hittar flera lösningsfiler (eller ingen): kontrollera att det finns **en enda** `.slnx` eller `.sln` i rotmappen.

</details>

---

## 🟢 Varv 2: Gör den röd med flit

En robot du aldrig sett bli röd har du aldrig sett fungera. Det är samma regel som i TDD.

1. Öppna testfilen `UnitTest1.cs` och ändra testet så att det **felar** med flit:

   ```csharp
   [Fact]
   public void Test1()
   {
       Assert.Equal(1, 2);
   }
   ```

2. Pusha
3. Titta i **Actions**: vilket steg blev rött, och vad stod det?

**Förutsäg:** blir *bygget* rött eller blir *testerna* röda?

<details>
<summary>Lösningsförslag</summary>

**Testerna** blir röda. Koden kompilerar utmärkt, så stegen *Återställ paket* och *Bygg* är gröna. Det är steget *Kör testerna* som blir rött, och loggen säger ungefär:

```text
Assert.Equal() Failure
Expected: 1
Actual:   2
```

Ändra tillbaka till `Assert.Equal(1, 1);`, pusha, och bocken blir grön igen. Du har nu sett båda färgerna med egna ögon.

</details>

---

## 🟡 Varv 3: Ett märke i din README

Många projekt visar roboten överst i `README.md`, så att alla ser direkt om bygget är grönt. Det kallas ett **badge** (ett märke).

Lägg den här raden överst i din `README.md` (byt ut `ANVÄNDARE` och `REPO`):

```markdown
![Tester](https://github.com/ANVÄNDARE/REPO/actions/workflows/test.yml/badge.svg)
```

Pusha och titta på ditt repos förstasida.

**Förutsäg:** vad står det i märket, och vad händer med det när du gör ett test rött?

<details>
<summary>Lösningsförslag</summary>

Märket visar namnet på workflown (`Tester`) och status: **passing** (grönt) eller **failing** (rött). Det uppdateras av sig självt vid nästa körning. Syns inget märke alls: kontrollera att filnamnet i adressen (`test.yml`) stämmer med din fil, och att repot är publikt. Du kan också låta GitHub göra raden åt dig: i fliken **Actions**, välj din workflow och leta efter *Create status badge*, så får du färdig markdown att kopiera. GitHubs dokumentation heter *Adding a workflow status badge*.

</details>

---

## 🔴 Varv 4: Testa på två operativsystem

Ditt team kör Windows, Mac och Linux. Ska roboten bara testa på Linux? Låt den köra på **både** Linux och Windows med en `matrix`.

Ändra början av `jobs` i din `test.yml` så att den ser ut så här:

```yaml
jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest]
    permissions:
      contents: read
```

Resten av filen (stegen) är oförändrad. Pusha.

**Förutsäg:** hur många körningar får du i fliken Actions, och kan det bli grönt på det ena systemet och rött på det andra?

<details>
<summary>Lösningsförslag</summary>

Du får **två** körningar (ett jobb per operativsystem), och ja: det kan bli grönt på det ena och rött på det andra. Det är hela poängen. Typiska skäl är versaler och gemener i filnamn (Windows bryr sig inte, Linux gör det) och olika radslut. Ett test som är grönt på din Windowsdator kan vara rött på Linux, och roboten säger det innan din kollega gör det.

Det finns fler sätt att göra detta på (till exempel flera .NET-versioner i samma matris). Löser du det på ett annat sätt är det inte fel, huvudsaken är att du kan förklara vad du gjort.

</details>

---

## Klart?

Du har nu en riktig pipeline. Du vet vad en grön och en röd bock betyder, och du har sett roboten fånga ett fel åt dig.

Tänk på den på måndag 4 januari: kan du lägga den i chatboxens repo innan presentationen? Det är **ingen krav**, men det tar tio minuter och ser proffsigt ut. 🎅

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
