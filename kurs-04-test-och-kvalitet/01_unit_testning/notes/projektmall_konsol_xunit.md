# Genväg: en färdig projektmall med konsolapp och xUnit

Förra gången kopplade du in xUnit själv, steg för steg. Det var övningen, och nu kan du det. 💪

Nu får du en **genväg**: en mall som gör jobbet åt dig. Du väljer ett namn, och så får du två projekt med allt på plats.

```mermaid
flowchart LR
    Mall["Mallen<br/>Konsolapp + xUnit"] --> App["MinApp<br/>(din kod)"]
    Mall --> Tests["MinApp.Tests<br/>(xUnit)"]
    Tests -->|referens| App
```

Tänk på det som en IKEA-låda där alla skruvar redan ligger i rätt påse. Du bygger fortfarande själv, men du slipper leta.

## Det här behöver du

- **.NET 11 SDK** installerat. Kolla i en terminal: `dotnet --version` ska börja med `11`.
- Visual Studio **eller** Rider. Välj ditt verktyg nedan och öppna bara den rutan.

Du får två filer:

| Fil | Till |
|-----|------|
| `KonsolXUnit-VisualStudio.zip` | Visual Studio |
| `KonsolXUnit-Rider.zip` | Rider (och terminalen) |

<details>
<summary><strong>Visual Studio</strong></summary>

**1. Lägg zippen på rätt plats**

Packa **inte** upp zippen. Kopiera hela `KonsolXUnit-VisualStudio.zip` till mallmappen:

- Visual Studio 2022: `Dokument\Visual Studio 2022\Templates\ProjectTemplates`
- Visual Studio 2026: `Dokument\Visual Studio 18\Templates\ProjectTemplates`

Ligger din Dokument-mapp i OneDrive? Då är det den mappen som gäller. Det enklaste sättet att hitta rätt är att klistra in sökvägen i Utforskaren.

**2. Starta om Visual Studio**

Stäng det helt och öppna det igen.

**3. Skapa projektet**

1. **Create a new project**.
2. Sök på `Konsolapp + xUnit-tester` och välj den.
3. Ge den ett namn, till exempel `Tomtens`. Klicka **Create**.

Klart! Öppna `GreeterTests.cs` och kör **Test → Run All Tests**. Du ska se en grön bock. ✅

</details>

<details>
<summary><strong>JetBrains Rider</strong></summary>

**1. Packa upp zippen**

Packa upp `KonsolXUnit-Rider.zip` någonstans du hittar den igen. Du får en mapp som heter `konsol-xunit`.

**2. Installera mallen (en gång)**

Öppna en terminal i Rider (**Alt+F12**) och skriv, med din egen sökväg:

```
dotnet new install C:\Sökväg\till\konsol-xunit
```

Du ska se `Konsolapp + xUnit-tester` i listan som kommer ut.

**3. Skapa projektet**

1. **New Solution**.
2. Hitta `Konsolapp + xUnit-tester` bland mallarna. Startar du om Rider om den inte syns direkt brukar den dyka upp.
3. Ge den ett namn, till exempel `Tomtens`. Klicka **Create**.

Du kan också skapa projektet direkt i terminalen:

```
dotnet new konsol-xunit -n Tomtens
```

Öppna sedan `GreeterTests.cs` och klicka på den gröna ikonen bredvid testet. Du ska se en grön bock. ✅

</details>

## Det här får du

- `Tomtens`: en konsolapp med en liten `Greeter`-klass som går att testa.
- `Tomtens.Tests`: ett xUnit-projekt som **redan refererar** till appen, med ett färdigt exempeltest.

Pilen går åt ett håll: testerna känner till koden, men koden vet ingenting om testerna. Samma som du ritade sist.

## Vill du byta ut exemplet?

Ta bort `Greeter` och `GreeterTests` och skriv din egen kod. Börja med ett test som misslyckas. Det är hela poängen med TDD. 🔴 → 🟢 → 🔵

## Fastnar du?

- **Mallen syns inte i Visual Studio:** kontrollera att zippen ligger i rätt versionsmapp och att du startat om helt.
- **`dotnet` hittas inte eller fel version:** kolla `dotnet --version`. Behöver du .NET 11 SDK? Fråga i Classroom.
- **Något annat:** skriv i Classroom eller ta det på fredagens handledning.

Ingen fråga är för liten. Du klarar det här. 💛

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
