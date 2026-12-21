# SantaChat 2 av 8: refaktorering och mockning med egna klasser

> **Serien:** [1 Utan mockning](santachat_1_utan_mockning.md) · 2 Interface och egna fakes (du är här) · [3 Testa systemet, inte mocken](santachat_3_testa_systemet_inte_mocken.md) · [4 NSubstitute](santachat_4_nsubstitute.md) · [4b Moq](santachat_4b_moq.md) · [4c FakeItEasy](santachat_4c_fakeiteasy.md) · [5 Rensa och behåll NSubstitute](santachat_5_rensa_och_behall_nsubstitute.md) · [6 Dependency injection med container](santachat_6_di_container.md)

I del 1 hittade vi tre ställen där en klass griper tag i världen utanför helt själv: `HttpClient` i `ChatSession`, `File.*` i `ChatLog` och `Console.*` i `WishList`. Nu byter vi ut dem. Receptet är detsamma alla tre gånger, så lär dig det en gång:

1. **Interface:** skriv ett kontrakt som säger *vad* som ska gå att göra.
2. **Riktig klass:** flytta den gamla koden in i en klass som uppfyller kontraktet.
3. **Konstruktorn:** klassen som använde koden *tar emot* kontraktet i stället för att bygga det.
4. **Låtsasklass:** i testet skriver vi en egen enkel klass som uppfyller samma kontrakt.

Att ta emot det man behöver i konstruktorn heter **konstruktorinjektion**, och det är den enklaste formen av **Dependency Injection** (DI). Det låter stort. Det är bara det här: *be om det du behöver, bygg det inte själv.*

## Så ser mapparna ut när vi är klara med del 2

Nytt eller ändrat är markerat.

```text
santachat/
├── SantaChat.slnx                              (ändrad: testprojektet läggs till)
├── SantaChat/
│   ├── SantaChat.csproj
│   ├── Program.cs                              (ändrad: två rader)
│   ├── Interfaces/                             NY MAPP
│   │   ├── IChatClient.cs                      NY
│   │   ├── IConsole.cs                         NY
│   │   └── IFileStore.cs                       NY
│   ├── Clients/                                NY MAPP
│   │   └── HttpChatClient.cs                   NY
│   ├── Models/                                 (oförändrad)
│   └── Services/
│       ├── ChatLog.cs                          (ändrad)
│       ├── ChatSession.cs                      (ändrad)
│       ├── FileStore.cs                        NY
│       └── WishList.cs                         (ändrad)
└── SantaChat_Tests/                            NY MAPP
    ├── SantaChat_Tests.csproj                  NY
    └── Mocks/
        ├── FakeChatClient.cs                   NY
        ├── FakeFileStore.cs                    NY
        └── TestConsole.cs                      NY
```

## Ugn 1: nätverket (IChatClient)

Vi börjar med kontraktet. Det är väldigt litet: ge mig ett anrop, få tillbaka svarstexten.

📁 `SantaChat/Interfaces/IChatClient.cs`

```csharp
namespace SantaChat;

public interface IChatClient
{
    /// <summary>Skickar anropet och returnerar svarskroppen (JSON) som text.</summary>
    Task<string> SendAsync(HttpRequestMessage request);
}
```

Lägg märke till *var* vi drog gränsen. Interfacet döljer bara nätverket. Det döljer **inte** tolkningen av JSON-svaret. Då kan vi senare testa den tolkningen med riktig JSON. Gränsen ska ligga precis där världen utanför börjar, inte längre in.

Den riktiga klienten är koden vi flyttar ut ur `ChatSession`:

📁 `SantaChat/Clients/HttpChatClient.cs`

```csharp
using System.Text;

namespace SantaChat;

/// <summary>Den riktiga klienten: skickar anropet över nätverket med HttpClient.</summary>
public class HttpChatClient : IChatClient
{
    // En enda HttpClient för hela programmet, inte en ny per anrop.
    private static readonly HttpClient Http = new();

    public async Task<string> SendAsync(HttpRequestMessage request)
    {
        // Tänk på att lägga till Try Catch
        var response = await Http.SendAsync(request);
        return Encoding.UTF8.GetString(await response.Content.ReadAsByteArrayAsync());
    }
}
```

Nu ändrar vi `ChatSession`. Så här såg det ut förut:

```csharp
private static readonly HttpClient Http = new();
private readonly string _apiKey;

public ChatSession(string apiKey)
{
    _apiKey = apiKey;
}

// ... inne i AskAsync:
var response = await Http.SendAsync(request);
var body = Encoding.UTF8.GetString(await response.Content.ReadAsByteArrayAsync());
return Parse(body);
```

Och så här ser det ut nu. Klassen *frågar efter* en `IChatClient` i stället för att bygga en:

```csharp
private readonly IChatClient _client;
private readonly string _apiKey;

public ChatSession(string apiKey, IChatClient client)
{
    _apiKey = apiKey;
    _client = client;
}

// ... inne i AskAsync:
var body = await _client.SendAsync(request);
return Parse(body);
```

`ChatSession` vet inte längre om det är internet eller en test-låtsasklient som svarar. Den bryr sig inte. Hela filen finns längst ner.

## Ugn 2: filen (IFileStore)

Samma recept. Kontraktet:

📁 `SantaChat/Interfaces/IFileStore.cs`

```csharp
namespace SantaChat;

public interface IFileStore
{
    bool Exists(string path);
    string ReadAllText(string path);
    void WriteAllText(string path, string content);
}
```

Den riktiga klassen med anropen vi flyttar ut ur `ChatLog`:

📁 `SantaChat/Services/FileStore.cs`

```csharp
using System.Text;

namespace SantaChat;

/// <summary>Den riktiga filskrivaren: läser och skriver UTF-8 (utan BOM) på disk.</summary>
public class FileStore : IFileStore
{
    public bool Exists(string path) => File.Exists(path);

    public string ReadAllText(string path) => File.ReadAllText(path, Encoding.UTF8);

    public void WriteAllText(string path, string content)
        => File.WriteAllText(path, content, new UTF8Encoding(false));
}
```

I `ChatLog` byter vi `File.Exists(_path)` mot `_files.Exists(_path)`, och likadant för `ReadAllText` och `WriteAllText`. Konstruktorn tar nu emot filhanteraren:

```csharp
private readonly IFileStore _files;
private readonly string _path;

public ChatLog(IFileStore files, string path)
{
    _files = files;
    _path = path;
}
```

## Ugn 3: konsolen (IConsole)

Sist ut är `WishList`, som skrev och läste direkt mot `Console`:

📁 `SantaChat/Interfaces/IConsole.cs`

```csharp
namespace SantaChat;

public interface IConsole
{
    void WriteLine();
    void WriteLine(string line);
    string? ReadLine();
}
```

Och `WishList` tar emot den i konstruktorn. `AskForAWish` anropar `_console` i stället för `Console`:

```csharp
private readonly List<string> _wishes;
private readonly IConsole _console;

public WishList(IConsole console)
{
    _wishes = new();
    _console = console;
}
```

Vi skriver ingen riktig konsolklass än, eftersom `Program.cs` inte använder `WishList`. Den kommer i del 6, när vi faktiskt behöver den.

## Program.cs: två rader ändras

Någon måste ändå skriva `new HttpChatClient()` någonstans. Det stället är `Program.cs`, programmets **composition root**: den enda platsen där allt sätts ihop. Ändra bara de här två raderna:

```csharp
var service = new ChatSession(apiKey, new HttpChatClient());
var log = new ChatLog(new FileStore(), "chatlog.json");
```

Kör `dotnet run --project SantaChat`. Det ska bete sig exakt som i del 1. Det är hela poängen med en refaktorering: **ändra strukturen, inte beteendet.**

## Nu kan vi äntligen göra testprojektet

```bash
dotnet new xunit -n SantaChat_Tests
dotnet sln add SantaChat_Tests/SantaChat_Tests.csproj
dotnet add SantaChat_Tests reference SantaChat/SantaChat.csproj
```

Ta bort `UnitTest1.cs` som mallen skapade. Lägg till en mapp `Mocks/` i `SantaChat_Tests/`. Din `SantaChat_Tests.csproj` ska se ut så här. (NSubstitute behöver vi inte än, men den står med för del 4.)

```xml
<Project Sdk="Microsoft.NET.Sdk">

    <PropertyGroup>
        <TargetFramework>net10.0</TargetFramework>
        <ImplicitUsings>enable</ImplicitUsings>
        <Nullable>enable</Nullable>
        <IsPackable>false</IsPackable>
    </PropertyGroup>

    <ItemGroup>
        <PackageReference Include="coverlet.collector" Version="6.0.4" />
        <PackageReference Include="Microsoft.NET.Test.Sdk" Version="17.14.1" />
        <PackageReference Include="xunit" Version="2.9.3" />
        <PackageReference Include="xunit.runner.visualstudio" Version="3.1.4" />
    </ItemGroup>

    <ItemGroup>
        <Using Include="Xunit" />
    </ItemGroup>

    <ItemGroup>
        <ProjectReference Include="..\SantaChat\SantaChat.csproj" />
    </ItemGroup>

</Project>
```

## Låtsasklasserna: tre egna fakes

En **fake** är en enkel låtsasversion som *du* skriver själv och som uppfyller samma kontrakt som den riktiga. Den gör det minsta som behövs, utan nätverk, disk eller tangentbord.

Först tangentbordet. Den här svarar alltid "Kattunge":

📁 `SantaChat_Tests/Mocks/TestConsole.cs`

```csharp
namespace SantaChat_Tests;
using SantaChat;

public class TestConsole : IConsole
{
    public void WriteLine() { }
    public void WriteLine(string line) { }
    public string? ReadLine() => "Kattunge";
}
```

Sedan hårddisken. Den minns det som skrivs i en variabel, så att testet kan titta efteråt:

📁 `SantaChat_Tests/Mocks/FakeFileStore.cs`

```csharp
namespace SantaChat_Tests;
using SantaChat;

/// <summary>Fake: returnerar bara det innehåll vi ger den. Ingen disk. Det som skrivs sparas i Content.</summary>
public class FakeFileStore : IFileStore
{
    /// <summary>Filens innehåll. null = filen finns inte.</summary>
    public string? Content { get; private set; }

    public FakeFileStore(string? content = null) => Content = content;

    public bool Exists(string path) => Content is not null;

    public string ReadAllText(string path) => Content ?? "";

    public void WriteAllText(string path, string content) => Content = content;
}
```

Och till sist AI-tjänsten. Den returnerar en JSON i exakt samma form som ett riktigt svar, så att vår `Parse` får riktigt material att tolka:

📁 `SantaChat_Tests/Mocks/FakeChatClient.cs`

```csharp
namespace SantaChat_Tests;
using SantaChat;

/// <summary>
/// Fake: returnerar en JSON i samma form som ett riktigt svar från 1minAI (provkört 2026-12-16), utan nätverk.
/// Bara fälten vi läser ur är med: aiRecord.model, status, metadata.*Token, metadata.credit och aiRecordDetail.resultObject.
/// </summary>
public class FakeChatClient : IChatClient
{
    public const string AnswerText =
        "Hej! Vad roligt att du skriver till mig! När det kommer till julklappar, tänk på vad som gör dig glad. " +
        "Kanske en bok du har längtat efter, ett spel att spela med vänner, eller något kreativt som kan inspirera dig? " +
        "Det viktigaste är att det kommer från hjärtat. God jul! 🎄❤️";

    public const string Ok1MinAIJson = """
        {
          "aiRecord": {
            "model": "gpt-4o-mini",
            "type": "UNIFY_CHAT_WITH_AI",
            "status": "SUCCESS",
            "metadata": {
              "inputToken": 120,
              "outputToken": 74,
              "totalToken": 194,
              "credit": 187,
              "promptToken": 29,
              "finishReason": "stop"
            },
            "aiRecordDetail": {
              "resultObject": [
                "Hej! Vad roligt att du skriver till mig! När det kommer till julklappar, tänk på vad som gör dig glad. Kanske en bok du har längtat efter, ett spel att spela med vänner, eller något kreativt som kan inspirera dig? Det viktigaste är att det kommer från hjärtat. God jul! 🎄❤️"
              ],
              "responseObject": {}
            }
          }
        }
        """;

    private readonly string _json;

    public FakeChatClient(string json = Ok1MinAIJson) => _json = json;

    public Task<string> SendAsync(HttpRequestMessage request) => Task.FromResult(_json);
}
```

Se att konstruktorn har ett standardvärde: `new FakeChatClient()` ger ett lyckat svar, och `new FakeChatClient("""{"errorCode":"..."}""")` ger ett felsvar. Samma klass, två lägen.

## Hela koden efter refaktoreringen

Här är de ändrade filerna i sin helhet. Övriga filer (modellerna, `IChatClient`, `HttpChatClient` och så vidare) är oförändrade eller redan visade ovan.

📁 `SantaChat/Services/ChatSession.cs`

```csharp
using System.Net.Http.Json;
using System.Text;
using System.Text.Json;

namespace SantaChat;

/// <summary>
/// Kärnan: tar en fråga, bygger anropet, skickar det via <see cref="IChatClient"/> och tolkar JSON-svaret.
/// Den känner bara till interfacet, så den kan testas utan nätverk.
/// </summary>
public class ChatSession
{
    private const string Endpoint = "https://api.1min.ai/api/chat-with-ai";
    private const string Model = "gpt-4o-mini";
    private readonly IChatClient _client;
    private readonly string _apiKey;

    public ChatSession(string apiKey, IChatClient client)
    {
        _apiKey = apiKey;
        _client = client;
    }

    /// <summary>Skickar frågan till 1minAI och plockar ut svarstext, modell och tokens ur JSON-svaret. Kastar <see cref="ChatException"/> om något går fel.</summary>
    public async Task<ChatReply> AskAsync(string userText)
    {
        // Tänk på att lägga till Try Catch
        using var request = BuildRequest(userText);

        var body = await _client.SendAsync(request);
        return Parse(body);
    }

    /// <summary>Bygger kroppen: vad vi frågar och med vilken modell.</summary>
    public ChatPayload BuildPayload(string userText)
    {
        return new ChatPayload
        {
            Type = "UNIFY_CHAT_WITH_AI",
            Model = Model,
            PromptObject = new PromptObject { Prompt = BuildPrompt(userText) },
        };
    }

    /// <summary>Sätter ihop prompten av delar: instruktion först, frågan sist.</summary>
    public string BuildPrompt(string userText)
    {
        var prompt = new StringBuilder();

        // 1. Instruktionen: vem Tomten är och hur hen ska svara.
        prompt.AppendLine("Du är Tomten, svara snällt på svenska.");
        prompt.AppendLine(); // tom rad

        // 2. Här kan det finnas mer kod men Grinchen har stulit det ;)

        // 3. Senaste frågan kommer sist. (AIn läser alltid så, fakta först, sen frågan)
        prompt.Append($"Fråga: {userText}");

        return prompt.ToString();
    }

    /// <summary>Bygger hela anropet: metod, adress, nyckel-rubrik och JSON-kropp.</summary>
    public HttpRequestMessage BuildRequest(string userText)
    {
        var request = new HttpRequestMessage(HttpMethod.Post, Endpoint)
        {
            Content = JsonContent.Create(BuildPayload(userText)),
        };
        request.Headers.Add("API-KEY", _apiKey);
        // I de flesta APIer kallas det Bearer: <api key>
        return request;
    }

    /// <summary>Plockar ut det vi behöver ur JSON-svaret från 1minAI.</summary>
    private static ChatReply Parse(string body)
    {
        using var doc = JsonDocument.Parse(body);

        // Allt ligger inuti "aiRecord". Saknas den har något gått fel.
        if (!doc.RootElement.TryGetProperty("aiRecord", out var record))
            throw new ChatException($"1minAI svarade med fel: {body}");

        // Själva svarstexten: aiRecord -> aiRecordDetail -> resultObject (en lista med texter).
        var result = record.GetProperty("aiRecordDetail").GetProperty("resultObject");
        if (record.GetProperty("status").GetString() != "SUCCESS" || result.ValueKind != JsonValueKind.Array)
            throw new ChatException($"1minAI misslyckades med att svara: {result}");

        // Tokens och kostnad: aiRecord -> metadata.
        var meta = record.GetProperty("metadata");

        return new ChatReply
        {
            Text = string.Join("\n", result.EnumerateArray().Select(x => x.GetString())),
            FinishReason = meta.GetProperty("finishReason").GetString() ?? "",
            Model = record.GetProperty("model").GetString() ?? "?",
            PromptTokens = meta.GetProperty("inputToken").GetInt32(),
            OutputTokens = meta.GetProperty("outputToken").GetInt32(),
            TotalTokens = meta.GetProperty("totalToken").GetInt32(),
            Credits = meta.GetProperty("credit").GetInt32(),
        };
    }
}
```

📁 `SantaChat/Services/ChatLog.cs`

```csharp
using System.Text.Encodings.Web;
using System.Text.Json;

namespace SantaChat;

public class ChatLog
{
    private static readonly JsonSerializerOptions Options = new()
    {
        WriteIndented = true,
        Encoder = JavaScriptEncoder.UnsafeRelaxedJsonEscaping, // å, ä, ö som tecken, inte ä
    };

    private readonly IFileStore _files;
    private readonly string _path;

    public ChatLog(IFileStore files, string path)
    {
        _files = files;
        _path = path;
    }

    /// <summary>Lägger till en post sist i en JSON-lista i filen.</summary>
    public void Save(string question, ChatReply reply)
    {
        // Tänk på att lägga till Try Catch
        var entries = new List<ChatLogEntry>();
        if (_files.Exists(_path))
        {
            var existing = _files.ReadAllText(_path);
            if (!string.IsNullOrWhiteSpace(existing))
                entries = JsonSerializer.Deserialize<List<ChatLogEntry>>(existing) ?? [];
        }

        entries.Add(new ChatLogEntry
        {
            Time = DateTime.Now,
            Question = question,
            Answer = reply.Text,
            Model = reply.Model,
            PromptTokens = reply.PromptTokens,
            OutputTokens = reply.OutputTokens,
            TotalTokens = reply.TotalTokens,
            Credits = reply.Credits,
        });
        _files.WriteAllText(_path, JsonSerializer.Serialize(entries, Options));
    }
}
```

📁 `SantaChat/Services/WishList.cs`

```csharp
namespace SantaChat;

public class WishList
{
    private readonly List<string> _wishes;
    private readonly IConsole _console;

    public WishList(IConsole console)
    {
        _wishes = new();
        _console = console;
    }

    public bool Add(string wish)
    {
        _wishes.Add(wish);
        return true;
    }

    public bool Remove(string wish)
    {
        _wishes.Remove(wish);
        return true;
    }

    public bool Find(string wish)
    {
        return _wishes.Contains(wish);
    }

    public int Count()
    {
        return _wishes.Count;
    }

    public string AskForAWish()
    {
        _console.WriteLine("Vad vill du ha?");
        var input = _console.ReadLine() ??"";
        return input;
    }
}
```

📁 `SantaChat/Program.cs`

```csharp
using Microsoft.Extensions.Configuration;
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

var service = new ChatSession(apiKey, new HttpChatClient());
var log = new ChatLog(new FileStore(), "chatlog.json");

Console.WriteLine("Tomtens automagiska chatbox. Skriv 'sluta' för att avsluta.");

while (true)
{
    Console.Write("Du: ");
    var question = Console.ReadLine();

    if (question is null || question.Trim().Equals("sluta", StringComparison.OrdinalIgnoreCase))
        break;
    if (string.IsNullOrWhiteSpace(question))
        continue;

    try
    {
        var reply = await service.AskAsync(question);
        Console.WriteLine($"Tomten: {reply.Text}");
        Console.WriteLine(reply.Summary);
        log.Save(question, reply);
    }
    catch (ChatException ex)
    {
        // Ett fel från leverantören ska bli ett meddelande, inte en krasch.
        Console.WriteLine($"Något gick fel: {ex.Message}");
    }
}
```

## Kontrollera

```bash
dotnet build
```

Inga fel? Då är refaktoreringen klar. Ännu inga tester, men nu *går* det att skriva dem.

## Proffsens tips

Gör en refaktorering i små steg och bygg efter varje. Vi gjorde en ugn i taget: nätverket, filen, konsolen. Gör du alla tre på en gång och något går sönder har du ingen aning om vilken ändring som gjorde det. Det är som att byta fyra saker i kladdkakan samtidigt och sedan undra varför den smakar konstigt.

**Nästa del:** [3 Testa systemet, inte mocken](santachat_3_testa_systemet_inte_mocken.md).

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
