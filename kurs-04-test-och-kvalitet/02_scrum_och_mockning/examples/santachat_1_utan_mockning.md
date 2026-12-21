# SantaChat 1 av 8: projektet innan vi kan testa det

> **Serien:** 1 Utan mockning (du är här) · [2 Interface och egna fakes](santachat_2_interface_och_fakes.md) · [3 Testa systemet, inte mocken](santachat_3_testa_systemet_inte_mocken.md) · [4 NSubstitute](santachat_4_nsubstitute.md) · [4b Moq](santachat_4b_moq.md) · [4c FakeItEasy](santachat_4c_fakeiteasy.md) · [5 Rensa och behåll NSubstitute](santachat_5_rensa_och_behall_nsubstitute.md) · [6 Dependency injection med container](santachat_6_di_container.md)

Tomten har byggt en chatbox. Barnen skriver ett brev, en AI svarar som Tomten, och allt sparas i en loggfil. Det fungerar. Det är det *fina* med det.

Det som inte fungerar är att **testa** det. I det här första steget bygger vi programmet precis som många av oss skriver det första gången: `new` här och `File.WriteAllText` där. Sedan tittar vi på tre ställen som får ett test att bli långsamt, dyrt eller omöjligt. I del 2 fixar vi dem, ett i taget.

Du behöver inte skriva några tester i den här delen. Bygg, kör och titta.

## Så ser mapparna ut när vi är klara med del 1

```text
santachat/
├── SantaChat.slnx
└── SantaChat/
    ├── SantaChat.csproj
    ├── Program.cs
    ├── Models/
    │   ├── ChatException.cs
    │   ├── ChatLogEntry.cs
    │   ├── ChatPayload.cs
    │   ├── ChatReply.cs
    │   └── PromptObject.cs
    └── Services/
        ├── ChatLog.cs
        ├── ChatSession.cs
        └── WishList.cs
```

Namnet vid varje kodblock nedan är sökvägen från `santachat/`. Skapa mapparna först, sedan filerna.

## Skapa projektet

Vi börjar med en lösning (solution) och ett konsolprojekt. Testprojektet kommer i del 2.

```bash
mkdir santachat && cd santachat
dotnet new sln -n SantaChat
dotnet new console -n SantaChat -f net10.0
dotnet sln add SantaChat/SantaChat.csproj
```

Med .NET 10 blir lösningsfilen `SantaChat.slnx` (det nya, kortare formatet). Den fungerar precis som den gamla `.sln`.

Programmet läser sin hemliga nyckel via två paket. Lägg till dem:

```bash
dotnet add SantaChat package Microsoft.Extensions.Configuration.EnvironmentVariables --version "10.0.*"
dotnet add SantaChat package Microsoft.Extensions.Configuration.UserSecrets --version "10.0.*"
dotnet user-secrets init --project SantaChat
```

Sista raden lägger in ett `UserSecretsId` i din `.csproj`. Det id:t är ditt eget, så kopiera aldrig någon annans. När du är klar ska filen se ut ungefär så här:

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
    <PackageReference Include="Microsoft.Extensions.Configuration.UserSecrets" Version="10.0.*" />
  </ItemGroup>

</Project>
```

Lägg märke till `Nullable` på `enable`. Det är därför du ser `string?` på vissa ställen och `!` i testerna längre fram.

## Modellerna: små, tråkiga och viktiga

Modellerna är bara datalådor. De har ingen logik, så de är inte svåra att testa och vi rör dem inte mer i serien.

Först det vi *skickar* till AI-tjänsten. `JsonPropertyName` ger de små bokstäver som tjänsten kräver:

📁 `SantaChat/Models/ChatPayload.cs`

```csharp
using System.Text.Json.Serialization;

namespace SantaChat;

/// <summary>Kroppen vi skickar till 1minAI. JsonPropertyName ger de små bokstäverna som API:t kräver.</summary>
public class ChatPayload
{
    [JsonPropertyName("type")]
    public string Type { get; set; } = "";

    [JsonPropertyName("model")]
    public string Model { get; set; } = "";

    [JsonPropertyName("promptObject")]
    public PromptObject PromptObject { get; set; } = new();
}
```

📁 `SantaChat/Models/PromptObject.cs`

```csharp
using System.Text.Json.Serialization;

namespace SantaChat;

/// <summary>Själva frågan till AI:n (promptObject.prompt i JSON-kroppen).</summary>
public class PromptObject
{
    [JsonPropertyName("prompt")]
    public string Prompt { get; set; } = "";
}
```

Sedan det vi får *tillbaka*, förädlat till något som är trevligt att jobba med:

📁 `SantaChat/Models/ChatReply.cs`

```csharp
namespace SantaChat;

/// <summary>Svaret från Tomten: text, modell, tokens och kostnad.</summary>
public class ChatReply
{
    /// <summary>Det Tomten svarade.</summary>
    public string Text { get; set; } = "";

    /// <summary>Varför svaret tog slut, till exempel "stop".</summary>
    public string FinishReason { get; set; } = "";

    public string Model { get; set; } = "";
    public int PromptTokens { get; set; }
    public int OutputTokens { get; set; }
    public int TotalTokens { get; set; }

    /// <summary>Kostnaden i 1minAI-credits (metadata.credit), alltså det som dras från kontot.</summary>
    public int Credits { get; set; }

    public string Summary => $"{Model} | prompt: {PromptTokens} | svar: {OutputTokens} | totalt: {TotalTokens} tokens | kostnad: {Credits} credits";
}
```

En rad i loggfilen, och ett eget fel så att programmet kan visa ett snällt meddelande i stället för att krascha:

📁 `SantaChat/Models/ChatLogEntry.cs`

```csharp
namespace SantaChat;

/// <summary>En rad i chatlog.json: fråga, svar, modell, tokens och kostnad.</summary>
public class ChatLogEntry
{
    public DateTime Time { get; set; }
    public string Question { get; set; } = "";
    public string Answer { get; set; } = "";
    public string Model { get; set; } = "";
    public int PromptTokens { get; set; }
    public int OutputTokens { get; set; }
    public int TotalTokens { get; set; }
    public int Credits { get; set; }
}
```

📁 `SantaChat/Models/ChatException.cs`

```csharp
namespace SantaChat;

/// <summary>Ett tydligt fel från chatten. Programmet visar meddelandet i stället för att krascha.</summary>
public class ChatException : Exception
{
    public ChatException(string message) : base(message)
    {
    }
}
```

## ChatSession: kärnan

Det här är hjärtat. Den tar en fråga, bygger ett anrop, skickar det över internet och plockar ut svaret ur JSON:

📁 `SantaChat/Services/ChatSession.cs`

```csharp
using System.Net.Http.Json;
using System.Text;
using System.Text.Json;

namespace SantaChat;

/// <summary>
/// Kärnan: tar en fråga, bygger anropet, skickar det över nätverket och tolkar JSON-svaret.
/// </summary>
public class ChatSession
{
    private const string Endpoint = "https://api.1min.ai/api/chat-with-ai";
    private const string Model = "gpt-4o-mini";
    private static readonly HttpClient Http = new();
    private readonly string _apiKey;

    public ChatSession(string apiKey)
    {
        _apiKey = apiKey;
    }

    /// <summary>Skickar frågan till 1minAI och plockar ut svarstext, modell och tokens ur JSON-svaret. Kastar <see cref="ChatException"/> om något går fel.</summary>
    public async Task<ChatReply> AskAsync(string userText)
    {
        // Tänk på att lägga till Try Catch
        using var request = BuildRequest(userText);

        var response = await Http.SendAsync(request);
        var body = Encoding.UTF8.GetString(await response.Content.ReadAsByteArrayAsync());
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

Titta noga på två rader. **Raden `private static readonly HttpClient Http = new();`** och **raden `await Http.SendAsync(request)`**. Där tar klassen kontakt med världen utanför, och hon gör det helt själv. Kom ihåg dem.

Se också att `BuildPrompt`, `BuildPayload` och `BuildRequest` är `public` och inte pratar med någon. De går att testa redan nu. Det är värt att minnas: *inte allt är svårt att testa*, bara det som rör världen utanför.

## ChatLog: sparar samtalet

Efter varje svar skriver vi frågan och svaret till `chatlog.json`:

📁 `SantaChat/Services/ChatLog.cs`

```csharp
using System.Text;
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

    private readonly string _path;

    public ChatLog(string path)
    {
        _path = path;
    }

    /// <summary>Lägger till en post sist i en JSON-lista i filen.</summary>
    public void Save(string question, ChatReply reply)
    {
        // Tänk på att lägga till Try Catch
        var entries = new List<ChatLogEntry>();
        if (File.Exists(_path))
        {
            var existing = File.ReadAllText(_path, Encoding.UTF8);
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
        File.WriteAllText(_path, JsonSerializer.Serialize(entries, Options), new UTF8Encoding(false));
    }
}
```

Kom ihåg raderna med `File.Exists`, `File.ReadAllText` och `File.WriteAllText`. Där pratar klassen direkt med hårddisken.

## WishList: önskelistan

En liten klass som håller en lista med önskningar och kan fråga användaren efter en ny:

📁 `SantaChat/Services/WishList.cs`

```csharp
namespace SantaChat;

public class WishList
{
    private readonly List<string> _wishes = new();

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
        Console.WriteLine("Vad vill du ha?");
        var input = Console.ReadLine() ?? "";
        return input;
    }
}
```

Kom ihåg `Console.WriteLine` och `Console.ReadLine` i `AskForAWish`.

## Program.cs: chatt-loopen

Allt kopplas ihop här. Vi läser nyckeln, bygger `ChatSession` och `ChatLog`, och loopar tills någon skriver `sluta`:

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

var service = new ChatSession(apiKey);
var log = new ChatLog("chatlog.json");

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

## Kör Tomten

Lägg in din nyckel (den ligger säkert utanför koden, så den hamnar aldrig i git):

```bash
dotnet user-secrets set "ONEMINAI_API_KEY" "<din nyckel>" --project SantaChat
dotnet run --project SantaChat
```

Skriv något snällt till Tomten. Skriv `sluta` när du är klar. Du har nu en `chatlog.json` bredvid programfilen.

Har du ingen nyckel än? Då ser du meddelandet "Ingen nyckel" och programmet avslutas. Det är helt okej. Allt i del 2 och framåt går att testa *utan* nyckel, och det är hela poängen.

## Varför är det här svårt att testa?

Tänk dig att du ska skriva ett test för varje metod som rör världen utanför. Vad händer?

| Metod | Vad testet skulle behöva | Problemet |
|---|---|---|
| `ChatSession.AskAsync` | Internet, en giltig nyckel och en AI som svarar | Tar sekunder, kostar credits och svaret blir olika varje gång. Ligger nätet nere blir testet rött fast koden är felfri |
| `ChatLog.Save` | En riktig fil på disken | Testet lämnar skräp efter sig. Kör du det två gånger har filen redan innehåll från förra gången |
| `WishList.AskForAWish` | Att någon skriver på tangentbordet | Testet står och väntar på en människa. Ingen sitter där i en automatisk körning |

Gemensamt för alla tre: klassen **bygger eller griper tag i sitt beroende själv**. `new HttpClient()`, `File.*`, `Console.*`. Det finns inget sätt att byta ut det utan att ändra i klassen.

Tänk på en pizzabagare med en ugn som är fastmurad i väggen. Vill du smaka hans pizza utan att tända ugnen? Omöjligt. Låt honom i stället ta emot *vilken ugn som helst* när han börjar jobba, så kan du ge honom en liten testugn.

## Proffsens tips

Det första du gör när du får en gammal kodbas på jobbet är att söka efter `new` och `File.` och `Console.` inne i affärslogiken. Det är kartan över allt som är svårt att testa. Kodbasen som ingen vågar röra är nästan alltid den som har flest `new` på fel ställen. Det är som en kladdkaka där någon har blandat i kartongen: går inte att få bort i efterhand.

**Nästa del:** [2 Interface och egna fakes](santachat_2_interface_och_fakes.md). Där bygger vi om de tre ställena så att vi kan byta ut ugnen.

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
