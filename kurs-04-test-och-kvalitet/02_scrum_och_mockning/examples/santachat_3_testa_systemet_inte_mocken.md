# SantaChat 3 av 8: vi testar systemet, inte mocken

> **Serien:** [1 Utan mockning](santachat_1_utan_mockning.md) · [2 Interface och egna fakes](santachat_2_interface_och_fakes.md) · 3 Testa systemet, inte mocken (du är här) · [4 NSubstitute](santachat_4_nsubstitute.md) · [4b Moq](santachat_4b_moq.md) · [4c FakeItEasy](santachat_4c_fakeiteasy.md) · [5 Rensa och behåll NSubstitute](santachat_5_rensa_och_behall_nsubstitute.md) · [6 Dependency injection med container](santachat_6_di_container.md)

Nu har vi tre låtsasklasser (`FakeChatClient`, `FakeFileStore`, `TestConsole`) och kod som tar emot dem. Dags att skriva testerna.

Men först en sak som många missar, och som du kommer att få nytta av på varje jobb:

> **Vi testar systemet. Vi testar inte mocken.**

Tänk på en teaterpjäs. Skådespelarna är det vi testar: sitter replikerna, kommer de in i rätt ögonblick? Kulissen (trädet av papp, tårtan av frigolit) finns bara för att pjäsen ska gå att spela. Ingen i publiken köper biljett för att se att kulissen står. Och om kulissen faller ihop är det inte skådespelarnas fel.

I vårt projekt:

| Rollen | Vem | Vad som gäller |
|---|---|---|
| **Systemet vi testar** (skådespelaren) | `ChatSession`, `ChatLog`, `WishList` | Det är *deras* beteende som ska bevisas |
| **Låtsasdelen** (kulissen) | `FakeChatClient`, `FakeFileStore`, `TestConsole` | Står bara där så att systemet kan spelas utan internet, disk och tangentbord |

Varje gång du skriver ett test: fråga dig *vilken klass är det jag egentligen testar?* Svaret ska aldrig vara "låtsasklassen".

## Så ser mapparna ut efter del 3

Nu fyller vi på med testfiler. Allt annat är som i del 2.

```text
santachat/
└── SantaChat_Tests/
    ├── SantaChat_Tests.csproj
    ├── ChatLogTests.cs               NY
    ├── ChatSessionTests.cs           NY
    ├── WishListTests.cs              NY
    └── Mocks/
        ├── FakeChatClient.cs
        ├── FakeFileStore.cs
        └── TestConsole.cs
```

## Test 1: ChatSession (systemet) med FakeChatClient (kulissen)

Varje test följer Arrange, Act, Assert, som vanligt. Titta på vilken rad som är *systemet* och vilken som är *kulissen*:

📁 `SantaChat_Tests/ChatSessionTests.cs`

```csharp
namespace SantaChat_Tests;
using SantaChat;

/// <summary>Tester av ChatSession. FakeChatClient returnerar en färdig JSON, så inget nätverk behövs.</summary>
public class ChatSessionTests
{
    [Fact]
    public async Task AskAsync_ParsesTextModelAndTokens_FromJson()
    {
        // Arrange
        var service = new ChatSession("test-key", new FakeChatClient());

        // Act
        var result = await service.AskAsync("Hej Tomten!");

        // Assert
        Assert.Equal(FakeChatClient.AnswerText, result.Text);
        Assert.Equal("gpt-4o-mini", result.Model);
        Assert.Equal("stop", result.FinishReason);
        Assert.Equal(120, result.PromptTokens);
        Assert.Equal(74, result.OutputTokens);
        Assert.Equal(194, result.TotalTokens);
        Assert.Equal(187, result.Credits);
    }

    [Fact]
    public async Task AskAsync_Throws_WhenJsonHasNoAiRecord()
    {
        // Arrange
        var service = new ChatSession("test-key", new FakeChatClient("""{"errorCode":"UNSUPPORTED_MODEL"}"""));

        // Act + Assert
        await Assert.ThrowsAsync<ChatException>(() => service.AskAsync("Hej!"));
    }

    [Fact]
    public void BuildPayload_HasTypeModelAndTomtePrompt()
    {
        // Arrange
        var service = new ChatSession("test-key", new FakeChatClient());

        // Act
        var payload = service.BuildPayload("Hej Tomten!");

        // Assert
        Assert.Equal("UNIFY_CHAT_WITH_AI", payload.Type);
        Assert.Equal("gpt-4o-mini", payload.Model);
        Assert.Equal(service.BuildPrompt("Hej Tomten!"), payload.PromptObject.Prompt);
    }

    [Fact]
    public void BuildPrompt_HasInstructionFirstAndQuestionLast()
    {
        // Arrange
        var service = new ChatSession("test-key", new FakeChatClient());

        // Act
        var prompt = service.BuildPrompt("Hej Tomten!");

        // Assert
        Assert.StartsWith("Du är Tomten, svara snällt på svenska.", prompt);
        Assert.EndsWith("Fråga: Hej Tomten!", prompt);
    }

    [Fact]
    public async Task BuildRequest_HasPostUrlApiKeyAndJsonBody()
    {
        // Arrange
        var service = new ChatSession("test-key", new FakeChatClient());

        // Act
        using var request = service.BuildRequest("Hej Tomten!");
        // ! betyder "jag vet att det här inte är null, sluta varna" (lite som !important i CSS, men för null-varningar).
        var body = await request.Content!.ReadAsStringAsync();

        // Assert
        Assert.Equal(HttpMethod.Post, request.Method);
        Assert.Equal("https://api.1min.ai/api/chat-with-ai", request.RequestUri!.ToString());
        Assert.Equal("test-key", request.Headers.GetValues("API-KEY").Single());
        Assert.Contains("\"promptObject\"", body); // små bokstäver, som API:t kräver
        Assert.Contains("Hej Tomten!", body);
    }
}
```

Läs det första testet, `AskAsync_ParsesTextModelAndTokens_FromJson`:

- `new FakeChatClient()` är kulissen. Den lämnar en färdig JSON.
- `service.AskAsync(...)` är *systemet* som arbetar. Den bygger ett anrop, "skickar" det och tolkar JSON.
- Alla `Assert` kontrollerar vad **`ChatSession`** kom fram till: text, modell, tokens. Ingen `Assert` frågar efter något om `FakeChatClient`.

Det andra testet, `AskAsync_Throws_WhenJsonHasNoAiRecord`, använder samma klass med ett annat läge. Kulissen låtsas att tjänsten svarade med ett fel, och vi kontrollerar att **systemet** reagerar rätt: det kastar `ChatException`.

De tre sista testerna (`BuildPayload`, `BuildPrompt`, `BuildRequest`) behöver faktiskt ingen klient alls. Den skickas bara med eftersom konstruktorn kräver en. Det är helt normalt: kulissen står i bakgrunden och gör ingenting.

## Test 2: ChatLog (systemet) med FakeFileStore (kulissen)

📁 `SantaChat_Tests/ChatLogTests.cs`

```csharp
namespace SantaChat_Tests;
using SantaChat;

/// <summary>Tester av loggen. FakeFileStore gör att ingen fil skrivs på disk.</summary>
public class ChatLogTests
{
    [Fact]
    public void ChatLog_SavesTokensAndCredits_AsJson()
    {
        // Arrange
        var files = new FakeFileStore();
        var log = new ChatLog(files, "chatlog.json");
        var reply = new ChatReply { Text = "Hej på dig, älskade tomte!", Model = "gpt-4o-mini", PromptTokens = 120, OutputTokens = 74, TotalTokens = 194, Credits = 187 };

        // Act
        log.Save("Hej Tomten!", reply);

        // Assert
        // ! betyder "jag vet att det här inte är null, sluta varna" (lite som !important i CSS, men för null-varningar).
        var json = files.Content!;
        Assert.Contains("\"Credits\": 187", json);
        Assert.Contains("\"TotalTokens\": 194", json);
        Assert.Contains("Hej på dig, älskade tomte!", json); // riktiga tecken, inte \u00E5
    }

    [Fact]
    public void ChatLog_AppendsToExistingEntries()
    {
        // Arrange
        var files = new FakeFileStore();
        var log = new ChatLog(files, "chatlog.json");
        var reply = new ChatReply { Text = "Svar", Model = "gpt-4o-mini" };

        // Act
        log.Save("Fråga 1", reply);
        log.Save("Fråga 2", reply);

        // Assert
        var json = files.Content!;
        Assert.Contains("Fråga 1", json);
        Assert.Contains("Fråga 2", json);
    }

    [Fact]
    public void ChatLog_HandlesEmptyFile()
    {
        // Arrange
        var files = new FakeFileStore(""); // filen finns men är tom
        var log = new ChatLog(files, "chatlog.json");

        // Act
        log.Save("Hej", new ChatReply { Text = "Svar", Model = "gpt-4o-mini" });

        // Assert
        Assert.Contains("Hej", files.Content!);
    }
}
```

Här har kulissen en extra uppgift: den *minns* det som skrevs i `Content`. Då kan testet titta efteråt och se vad **`ChatLog`** skrev. Se på `ChatLog_AppendsToExistingEntries`: vi anropar `Save` två gånger och kontrollerar att båda frågorna finns kvar. Det är loggens ansvar att lägga till och inte skriva över. Det är det vi testar.

Och `!` efter `files.Content!`? Det betyder "jag vet att det här inte är null, sluta varna". Lite som `!important` i CSS, fast för null-varningar.

## Test 3: WishList (systemet) med TestConsole (kulissen)

📁 `SantaChat_Tests/WishListTests.cs`

```csharp
namespace SantaChat_Tests;
using SantaChat;

/// <summary>Tester av önskelistan, med en låtsaskonsol.</summary>
public class WishListTests
{
    [Fact]
    public void Zero_When_Empty()
    {
        // Arrange
        var wishlist = new WishList(new TestConsole());
        var expected = 0;
        // Act
        var items = wishlist.Count();
        // Assert
        Assert.Equal(expected, items);
    }

    [Fact]
    public void Correct_amount_of_wishes()
    {
        // Arrange
        var wishlist = new WishList(new TestConsole());
        var expected = 3;
        wishlist.Add("Cykel");
        wishlist.Add("Kattunge");
        wishlist.Add("Laptop");

        // Act
        var items = wishlist.Count();

        // Assert
        Assert.Equal(expected, items);
    }

    [Fact]
    public void GetWishFromUser()
    {
        // Arrange
        var wishlist = new WishList(new TestConsole());

        // Act
        string wish = wishlist.AskForAWish();

        // Assert
        Assert.NotEmpty(wish);
    }
}
```

Konstigt att `Zero_When_Empty` och `Correct_amount_of_wishes` skickar in en konsol som aldrig används? Nej. `Add` och `Count` pratar aldrig med konsolen, men konstruktorn kräver en. Kulissen står bara där.

I `GetWishFromUser` används däremot `TestConsole`. Den svarar alltid "Kattunge", så testet kan bara kontrollera att svaret inte är tomt (`NotEmpty`). Det är ett ganska svagt test. Vi kan inte be den svara något annat, och vi kan inte se att frågan ställdes. Kom ihåg den svagheten till del 4.

## Kör dem

```bash
dotnet test
```

Du ska få 11 gröna tester (`Failed: 0, Passed: 11`).

## Så ser ett dåligt test ut (testa aldrig det här)

Det är lätt att råka skriva ett test som testar kulissen. Det ser ut så här:

```csharp
[Fact]
public async Task FakeChatClient_ReturnsTheJson()
{
    var fake = new FakeChatClient();

    var body = await fake.SendAsync(new HttpRequestMessage());

    Assert.Equal(FakeChatClient.Ok1MinAIJson, body);
}
```

Testet är grönt. Det är *alltid* grönt. Det bevisar att `FakeChatClient` returnerar det vi själva stoppade in i den, och det vet vi redan. Inte en enda rad i `SantaChat` har körts. Du har 100 procent grönt och noll procent trygghet.

Känner du igen mönstret: *"Assert på det jag själv har ställt in"*? Då testar du mocken.

<!-- WOW-MOMENT: sabotera systemet och se testet bli rött, sabotera ingenting och se att mock-testet ändå är grönt -->

## Prova själv: bryt systemet och se vad som händer

Det bästa sättet att veta om ett test är värt något är att sabotera koden det ska skydda. Om testet inte blir rött var det inget skydd.

Öppna `SantaChat/Services/ChatSession.cs`, hitta metoden `Parse` och byt en rad så att vi läser fel fält. Byt `inputToken` mot `outputToken`:

```csharp
PromptTokens = meta.GetProperty("outputToken").GetInt32(),   // var: "inputToken"
```

Kör `dotnet test` igen:

```text
Failed SantaChat_Tests.ChatSessionTests.AskAsync_ParsesTextModelAndTokens_FromJson
  Assert.Equal() Failure: Values differ
  Expected: 120
  Actual:   74
```

Ett rött test, precis på rätt ställe. **Så ska ett bra test bete sig:** när systemet gör fel blir det rött.

Ångra ändringen (Ctrl+Z) och kör igen. Grönt. Nu en sabotering till: ändra raden i `ChatSession.BuildRequest` som sätter rubriken, så att den heter `X-KEY` i stället för `API-KEY`. Vilket test faller? (Det är `BuildRequest_HasPostUrlApiKeyAndJsonBody`, som letar efter rubriken `API-KEY`.)

Gör till sist samma övning med det dåliga testet ovan. Lägg in det, sabotera sedan vad du vill i `ChatSession`: det blir aldrig rött, för det bryr sig bara om kulissen. Det är skillnaden mellan ett test och en dekoration.

## En ärlig varning: kulissen kan ljuga

En fake är bara så bra som den är lik verkligheten. Vår `FakeChatClient` returnerar en JSON som vi kopierade från ett *riktigt* svar från tjänsten (provkört 2026-12-16). Om tjänsten ändrar sitt format nästa månad är alla våra tester fortfarande gröna, men programmet krockar mot verkligheten.

Det här kan inte ett unit test upptäcka. Det är det som **integrationstester** är till för, och dem tar vi i nästa vecka. Tills dess: vet vilken sorts fel ditt test kan fånga, och vilken sort det inte kan.

## Kontrollfrågor innan du skriver ett test

1. Vilken klass är det jag testar? (Det ska vara en av *våra*, inte en låtsasklass.)
2. Vad bevisar mina `Assert`? Handlar de om vad **systemet** gjorde?
3. Om jag saboterar systemets kod, blir testet rött?
4. Om jag byter ut kulissen mot en annan som beter sig likadant, är testet fortfarande grönt?

## Proffsens tips

På jobbet kommer någon förr eller senare att visa en rapport med "98 procents kodtäckning" och vara stolt. Fråga då: *täcker testerna systemet, eller bara kulissen?* En bra kodgranskare öppnar ett test och letar efter assert-raderna. Handlar de om mocken är det som att betala ett byggföretag för att mäta ställningen i stället för huset.

**Nästa del:** [4 NSubstitute](santachat_4_nsubstitute.md). Samma tester, men utan att skriva en enda egen låtsasklass.

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
