# SantaChat 6 av 8: dependency injection med container (ninjadelen)

> **Serien:** [1](santachat_1_utan_mockning.md) · [2](santachat_2_interface_och_fakes.md) · [3](santachat_3_testa_systemet_inte_mocken.md) · [4 NSubstitute](santachat_4_nsubstitute.md) · [4b Moq](santachat_4b_moq.md) · [4c FakeItEasy](santachat_4c_fakeiteasy.md) · [5 Rensa och behåll NSubstitute](santachat_5_rensa_och_behall_nsubstitute.md) · 6 Dependency injection med container (du är här)

Det här är bonusen för dig som vill gå ett steg längre. Du behöver den inte för tentan, men du kommer att se den i nästan varje .NET-projekt du jobbar i, och när du har sett den en gång tappar den sin skräck.

## Problemet: kedjan av `new`

I del 2 flyttade vi alla `new` till `Program.cs`, programmets composition root. Det var rätt. Men titta vad som händer när programmet växer. Vi vill också flytta chatt-loopen till en egen klass, `ChatApp`, som behöver tre saker i sin tur. Att bygga ihop allt för hand ser ut så här:

```csharp
var app = new ChatApp(
    new ChatSession(apiKey, new HttpChatClient()),
    new ChatLog(new FileStore(), "chatlog.json"),
    new SystemConsole());
```

Det går. Men tänk dig 30 klasser som behöver varandra i flera led. Då är `Program.cs` en bunt `new` i flera nivåer som ingen vågar röra, och varje gång någon lägger till ett nytt beroende måste du ändra på tio ställen.

## Containern: en kokbok och en kock

En **DI-container** (ibland kallad IoC-container) är ett verktyg som bygger objekten åt dig. Den har två delar:

1. **Kokboken (registreringen):** du skriver ner *en gång* vad som gäller. "Ber någon om `IChatClient`, ge dem en `HttpChatClient`."
2. **Kocken (resolve):** du ber om det du vill ha (`ChatApp`), och containern läser konstruktorn, ser vad den behöver, bygger det i sin tur, och så vidare hela vägen ner. Du får tillbaka ett färdigt objekt.

Du slipper skriva `new` i kedjor. Det är all magi som finns.

Den vi använder heter **Microsoft.Extensions.DependencyInjection**. Den är inbyggd i ASP.NET Core, så det du lär dig här är exakt vad du skriver i en webb-app (`builder.Services.AddSingleton<...>()`). Det finns andra containrar (Autofac, Lamar och fler), men de fungerar enligt samma idé.

## Livslängder: hur länge lever objektet?

När du registrerar något måste du bestämma hur länge det lever. Tre val:

| Livslängd | Betyder | Vardagsbild |
|---|---|---|
| `AddSingleton` | Ett enda objekt för hela programmet | En vattenkokare för hela huset |
| `AddTransient` | Ett nytt objekt varje gång någon ber om det | En ny pappersmugg varje gång |
| `AddScoped` | Ett objekt per "besök" (i en webbapp: per förfrågan) | En bricka per gäst på kaféet |

I vårt konsolprogram använder vi bara de två första. `Scoped` hör hemma i webbappar och är bra att känna till, men vi behöver den inte här. Tumregel: sånt som inte har något minne av sig själv och är dyrt att skapa (som en `HttpClient`) är singleton. Sånt som är litet och har eget tillstånd, som en önskelista, är transient.

## Så ser mapparna ut efter del 6

```text
santachat/
├── SantaChat/
│   ├── SantaChat.csproj                      (ändrad: nytt paket)
│   ├── Program.cs                            (ändrad: kort, bara sätter ihop)
│   ├── Interfaces/
│   │   └── IConsole.cs                       (ändrad: Write tillkommer)
│   ├── Services/
│   │   ├── ChatApp.cs                        NY (loopen flyttad hit)
│   │   └── SystemConsole.cs                  NY (den riktiga konsolen)
│   └── Startup/                              NY MAPP
│       └── ServiceRegistration.cs            NY (kokboken)
└── SantaChat_Tests/
    └── ContainerTests.cs                     NY
```

## Steg 1: paketet

```bash
dotnet add SantaChat package Microsoft.Extensions.DependencyInjection --version "10.0.*"
```

Då får din `SantaChat.csproj` en rad till:

📁 `SantaChat/SantaChat.csproj`

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <UserSecretsId>ditt-eget-id-skapas-av-dotnet-user-secrets-init</UserSecretsId>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.Extensions.Configuration.EnvironmentVariables" Version="10.0.*" />
    <PackageReference Include="Microsoft.Extensions.DependencyInjection" Version="10.0.*" />
    <PackageReference Include="Microsoft.Extensions.Configuration.UserSecrets" Version="10.0.*" />
  </ItemGroup>

</Project>
```

(Raden med `UserSecretsId` är ditt eget id från `dotnet user-secrets init`. Låt den stå kvar som den är hos dig.)

## Steg 2: den riktiga konsolen

I del 2 lämnade vi `IConsole` utan riktig klass. Nu behöver vi den, eftersom chatt-loopen ska prata via `IConsole` i stället för med `Console` direkt. Då går den också att testa. Loopen skriver "Du: " utan radbrytning, så vi lägger till en metod `Write`:

📁 `SantaChat/Interfaces/IConsole.cs`

```csharp
namespace SantaChat;

public interface IConsole
{
    void Write(string text);
    void WriteLine();
    void WriteLine(string line);
    string? ReadLine();
}
```

Och den riktiga klassen, som bara skickar vidare till `System.Console`:

📁 `SantaChat/Services/SystemConsole.cs`

```csharp
namespace SantaChat;

/// <summary>Den riktiga konsolen: skriver och läser via System.Console.</summary>
public class SystemConsole : IConsole
{
    public void Write(string text) => Console.Write(text);

    public void WriteLine() => Console.WriteLine();

    public void WriteLine(string line) => Console.WriteLine(line);

    public string? ReadLine() => Console.ReadLine();
}
```

## Steg 3: ChatApp, loopen får ett eget hem

Allt som låg i `Program.cs` mellan "Tomtens automagiska chatbox" och sista klammern flyttar vi hit. Den enda skillnaden är att den använder `_console` i stället för `Console`, och att allt den behöver kommer in i konstruktorn:

📁 `SantaChat/Services/ChatApp.cs`

```csharp
namespace SantaChat;

/// <summary>Själva chatt-loopen, flyttad ur Program.cs. Allt den behöver får den i konstruktorn.</summary>
public class ChatApp
{
    private readonly ChatSession _session;
    private readonly ChatLog _log;
    private readonly IConsole _console;

    public ChatApp(ChatSession session, ChatLog log, IConsole console)
    {
        _session = session;
        _log = log;
        _console = console;
    }

    public async Task RunAsync()
    {
        _console.WriteLine("Tomtens automagiska chatbox. Skriv 'sluta' för att avsluta.");

        while (true)
        {
            _console.Write("Du: ");
            var question = _console.ReadLine();

            if (question is null || question.Trim().Equals("sluta", StringComparison.OrdinalIgnoreCase))
                break;
            if (string.IsNullOrWhiteSpace(question))
                continue;

            try
            {
                var reply = await _session.AskAsync(question);
                _console.WriteLine($"Tomten: {reply.Text}");
                _console.WriteLine(reply.Summary);
                _log.Save(question, reply);
            }
            catch (ChatException ex)
            {
                // Ett fel från leverantören ska bli ett meddelande, inte en krasch.
                _console.WriteLine($"Något gick fel: {ex.Message}");
            }
        }
    }
}
```

Kolla konstruktorn: `ChatApp(ChatSession session, ChatLog log, IConsole console)`. *Det* är vad containern läser. Den ser att `ChatApp` vill ha tre saker och bygger dem.

## Steg 4: kokboken

Här skriver vi receptet, i en egen fil, så att `Program.cs` och testerna kan dela på det:

📁 `SantaChat/Startup/ServiceRegistration.cs`

```csharp
using Microsoft.Extensions.DependencyInjection;

namespace SantaChat;

/// <summary>Receptet: vem som får vilket. Här och bara här står alla "new"-rader.</summary>
public static class ServiceRegistration
{
    public static IServiceCollection AddSantaChat(this IServiceCollection services, string apiKey)
    {
        services.AddSingleton<IChatClient, HttpChatClient>();
        services.AddSingleton<IFileStore, FileStore>();
        services.AddSingleton<IConsole, SystemConsole>();

        // ChatSession och ChatLog vill ha en vanlig string i konstruktorn. Det kan containern inte gissa,
        // så vi visar den hur: "bygg så här".
        services.AddSingleton(sp => new ChatSession(apiKey, sp.GetRequiredService<IChatClient>()));
        services.AddSingleton(sp => new ChatLog(sp.GetRequiredService<IFileStore>(), "chatlog.json"));

        services.AddTransient<WishList>();
        services.AddTransient<ChatApp>();
        return services;
    }
}
```

Gå igenom raderna:

- **Tre enkla registreringar** (`IChatClient`, `IFileStore`, `IConsole`): "ber någon om kontraktet, ge dem den här klassen".
- **`ChatSession` och `ChatLog`** vill ha en vanlig `string` i konstruktorn (API-nyckeln och filnamnet). Det kan containern inte gissa, för en `string` är inte en tjänst. Därför ger vi den en *fabrik*: `sp => new ChatSession(apiKey, sp.GetRequiredService<IChatClient>())`. Läs det som "bygg så här, och hämta resten ur kokboken". (Ett finare sätt för större program är *options-mönstret*, men det är en annan lektion.)
- **`WishList` och `ChatApp`** har bara tjänster i sina konstruktorer, så de kräver ingen fabrik. Containern klarar dem själv.

## Steg 5: Program.cs blir kort

📁 `SantaChat/Program.cs`

```csharp
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using System.Text;
using SantaChat;

Console.InputEncoding = Encoding.UTF8;
Console.OutputEncoding = Encoding.UTF8;

var config = new ConfigurationBuilder()
    .AddUserSecrets<ChatSession>()
    .AddEnvironmentVariables()
    .Build();

var apiKey = config["ONEMINAI_API_KEY"];
if (string.IsNullOrWhiteSpace(apiKey))
{
    Console.WriteLine("Ingen nyckel. Kör: dotnet user-secrets set \"ONEMINAI_API_KEY\" \"<nyckeln>\" --project SantaChat");
    return;
}

// Composition root: det enda stället där programmet sätts ihop.
var services = new ServiceCollection().AddSantaChat(apiKey);
using var provider = services.BuildServiceProvider();

var app = provider.GetRequiredService<ChatApp>();
await app.RunAsync();
```

Se hur mycket som försvann. Nyckeln läses, receptet skickas in, vi ber om en `ChatApp` och kör den. Resten är containerns jobb. Det här är **composition root** i sin renaste form.

Kör `dotnet run --project SantaChat`. Beteendet är exakt som förut. Det är fortfarande en refaktorering.

## Testerna: kokboken är också kod

En sak kan gå fel som inte går fel i kompilatorn: att du *glömmer att registrera något*. Då kraschar programmet först när någon kör det. Så testa kokboken:

📁 `SantaChat_Tests/ContainerTests.cs`

```csharp
namespace SantaChat_Tests;
using Microsoft.Extensions.DependencyInjection;
using NSubstitute;
using SantaChat;

/// <summary>Tester av receptet (containern) och av ChatApp, som nu går att testa utan riktig konsol.</summary>
public class ContainerTests
{
    [Fact]
    public void Container_CanBuildEverything_FromTheRecipe()
    {
        // Arrange: ValidateOnBuild kontrollerar att varje beroende går att bygga, direkt när containern byggs.
        var services = new ServiceCollection().AddSantaChat("test-key");

        // Act
        using var provider = services.BuildServiceProvider(new ServiceProviderOptions { ValidateOnBuild = true });

        // Assert: containern bygger hela kedjan själv: ChatApp -> ChatSession -> IChatClient -> HttpChatClient.
        Assert.NotNull(provider.GetRequiredService<ChatApp>());
        Assert.NotNull(provider.GetRequiredService<WishList>());
    }

    [Fact]
    public async Task ChatApp_PrintsTheAnswer_AndStopsOnSluta()
    {
        // Arrange: två rader från "användaren", sedan är det slut.
        var console = Substitute.For<IConsole>();
        console.ReadLine().Returns("Hej Tomten!", "sluta");
        var client = Substitute.For<IChatClient>();
        client.SendAsync(Arg.Any<HttpRequestMessage>()).Returns(TestData.Ok1MinAIJson);
        var session = new ChatSession("test-key", client);
        var log = new ChatLog(Substitute.For<IFileStore>(), "chatlog.json");
        var app = new ChatApp(session, log, console);

        // Act
        await app.RunAsync();

        // Assert
        console.Received(1).WriteLine(Arg.Is<string>(s => s.StartsWith("Tomten: ")));
    }
}
```

Det första testet bygger containern från samma recept som programmet använder, och ber om `ChatApp` och `WishList`. Går det att bygga hela kedjan är receptet komplett. `ValidateOnBuild` ger en extra kontroll direkt vid bygget.

Det andra testet är belöningen för hela serien. `ChatApp` har sin konsol, sin klient och sin fil injicerade, så vi kan köra *hela chatt-loopen* utan tangentbord, utan internet och utan disk. `ReadLine().Returns("Hej Tomten!", "sluta")` är manuset: först en fråga, sedan sluta.

<!-- WOW-MOMENT: ta bort en registrering och se testet peka ut exakt vad som saknas -->

## Prova själv: glöm en rad

Kommentera bort raden `services.AddSingleton<IFileStore, FileStore>();` i `ServiceRegistration.cs` och kör `dotnet test`. Du får ett rött test med ett felmeddelande som pekar ut precis vad som saknas:

```text
System.InvalidOperationException : No service for type 'SantaChat.IFileStore' has been registered.
```

Ångra ändringen. Utan det testet hade du fått samma fel först när en användare startade programmet.

## Vanliga fällor

- **Skicka aldrig `IServiceProvider` till dina klasser** för att "slå upp" saker där inne. Då gömmer du beroendena igen, och vi är tillbaka där vi började, fast med fler steg. Containern ska bara användas på ett ställe: i composition root.
- **Registrera interface, inte klasser**, när det finns ett interface. Annars kan du inte byta ut det i testet.
- **Du behöver inte en container för små program.** Den här är ett exempel på att det går, och för SantaChat hade `new` för hand räckt. Containern börjar löna sig när kedjorna blir långa.

## Proffsens tips

Det första du gör i ett nytt .NET-projekt på jobbet är att leta upp filen som heter något i stil med `Program.cs` eller `Startup.cs`. Där ligger kokboken, och den berättar hur hela systemet hänger ihop på två minuter. Det är som att få receptet i stället för att smaka dig fram till vad som är i kladdkakan.

## Det du kan nu

Du har gått hela vägen: från kod som bygger sina egna beroenden (del 1), via interface och egna låtsasklasser (2 och 3), mock-bibliotek (4), städning (5), till en container som bygger hela programmet åt dig (6). Det är precis den resa en riktig kodbas gör, och det är därför du kommer att känna igen dig första dagen på jobbet.

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
