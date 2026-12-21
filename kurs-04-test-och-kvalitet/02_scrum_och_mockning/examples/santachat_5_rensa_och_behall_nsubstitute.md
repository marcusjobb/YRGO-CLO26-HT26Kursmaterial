# SantaChat 5 av 8: rensa bort mock-klasserna och behåll bara NSubstitute

> **Serien:** [1](santachat_1_utan_mockning.md) · [2](santachat_2_interface_och_fakes.md) · [3](santachat_3_testa_systemet_inte_mocken.md) · [4 NSubstitute](santachat_4_nsubstitute.md) · [4b Moq](santachat_4b_moq.md) · [4c FakeItEasy](santachat_4c_fakeiteasy.md) · 5 Rensa och behåll NSubstitute (du är här) · [6 Dependency injection med container](santachat_6_di_container.md)

Vi har provat fyra sätt att låtsas: egna klasser, NSubstitute, Moq och FakeItEasy. Nu är det städdag. Ett projekt med fyra olika stilar är ett projekt där ingen vet vilken man ska följa.

Vi väljer **NSubstitute** och tar bort resten. Det är inte för att det är "bäst". Det är för att ett projekt ska ha *en* stil.

## Så ser mapparna ut före och efter

Före (efter del 4):

```text
SantaChat_Tests/
├── SantaChat_Tests.csproj                    NSubstitute + Moq + FakeItEasy
├── ChatLogTests.cs                           (fake-versionen)
├── ChatLogNSubstituteTests.cs
├── ChatSessionTests.cs                       (fake-versionen)
├── ChatSessionNSubstituteTests.cs
├── ChatSessionMoqTests.cs
├── ChatSessionFakeItEasyTests.cs
├── WishListTests.cs                          (fake-versionen)
├── WishListNSubstituteTests.cs
└── Mocks/
    ├── FakeChatClient.cs
    ├── FakeFileStore.cs
    └── TestConsole.cs
```

Efter (när vi är klara):

```text
SantaChat_Tests/
├── SantaChat_Tests.csproj                    bara NSubstitute
├── TestData.cs                               NY (JSON-texten flyttar hit)
├── ChatLogTests.cs
├── ChatSessionTests.cs
└── WishListTests.cs
```

Tretton filer blir fem. Och det är fortfarande lika mycket (faktiskt mer) som testas.

## Steg 1: rädda det som inte är en mock

Innan vi raderar `FakeChatClient` finns det en sak i den som vi vill behålla: **JSON-svaret**. Det är inte en låtsasklass, det är *testdata*, en kopia av hur ett riktigt svar ser ut. NSubstitute-testerna lånar det fortfarande.

Skapa en ny fil med bara data:

📁 `SantaChat_Tests/TestData.cs`

```csharp
namespace SantaChat_Tests;

/// <summary>
/// Testdata, inte en mock: en JSON i samma form som ett riktigt svar från 1minAI (provkört 2026-12-16).
/// Bara fälten vi läser ur är med: aiRecord.model, status, metadata.*Token, metadata.credit och aiRecordDetail.resultObject.
/// </summary>
public static class TestData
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
}
```

Skillnaden är viktig: en **mock** är ett beteende ("när någon frågar, svara så här"), medan **testdata** är ett innehåll ("så här ser ett svar ut"). Behåll data i en egen fil så hittar du den, och slipper ha kvar en låtsasklass bara för att den bär en textsträng.

## Steg 2: flytta över testerna

Nu tar vi NSubstitute-versionerna och gör dem till *de* testerna. Det betyder tre saker per fil:

1. Byt namn på klassen och filen: `ChatSessionNSubstituteTests` blir `ChatSessionTests`.
2. Byt `FakeChatClient.Ok1MinAIJson` mot `TestData.Ok1MinAIJson` (och `AnswerText` likadant).
3. Flytta över de tester som tidigare bara fanns i fake-versionen.

Det tredje är det enda som kräver tankearbete. I `ChatSessionTests` fanns tre tester som inte använde klienten, bara skickade in den (`BuildPayload`, `BuildPrompt`, `BuildRequest`). De får nu en tom mock i stället för `new FakeChatClient()`:

```csharp
var service = new ChatSession("test-key", Substitute.For<IChatClient>());
```

Samma tanke i `ChatLogTests`: fake-versionen testade att tokens sparades och att en tom fil fungerar. De testerna skrivs om som mock-tester, med `Arg.Is` som kontrollerar innehållet i det som skrevs.

Så här ser de tre filerna ut när vi är klara. Ersätt hela innehållet i de gamla:

📁 `SantaChat_Tests/ChatSessionTests.cs`

```csharp
namespace SantaChat_Tests;
using NSubstitute;
using SantaChat;

/// <summary>Tester av ChatSession. Klienten är en NSubstitute-mock, så inget nätverk behövs.</summary>
public class ChatSessionTests
{
    [Fact]
    public async Task AskAsync_ParsesTextModelAndTokens_FromJson()
    {
        // Arrange: NSubstitute skapar klienten åt oss, och vi bestämmer vad den returnerar.
        var client = Substitute.For<IChatClient>();
        client.SendAsync(Arg.Any<HttpRequestMessage>()).Returns(TestData.Ok1MinAIJson);
        var service = new ChatSession("test-key", client);

        // Act
        var result = await service.AskAsync("Hej Tomten!");

        // Assert
        Assert.Equal(TestData.AnswerText, result.Text);
        Assert.Equal("gpt-4o-mini", result.Model);
        Assert.Equal("stop", result.FinishReason);
        Assert.Equal(120, result.PromptTokens);
        Assert.Equal(74, result.OutputTokens);
        Assert.Equal(194, result.TotalTokens);
        Assert.Equal(187, result.Credits);
    }

    [Fact]
    public async Task AskAsync_SendsOneRequest_WithTheApiKey()
    {
        // Arrange
        var client = Substitute.For<IChatClient>();
        client.SendAsync(Arg.Any<HttpRequestMessage>()).Returns(TestData.Ok1MinAIJson);
        var service = new ChatSession("test-key", client);

        // Act
        await service.AskAsync("Hej Tomten!");

        // Assert: exakt ett anrop, och det hade rätt nyckel-rubrik.
        await client.Received(1).SendAsync(Arg.Is<HttpRequestMessage>(
            r => r.Method == HttpMethod.Post
                 && r.Headers.GetValues("API-KEY").Single() == "test-key"));
    }

    [Fact]
    public async Task AskAsync_Throws_WhenTheJsonIsAnError()
    {
        // Arrange
        var client = Substitute.For<IChatClient>();
        client.SendAsync(Arg.Any<HttpRequestMessage>()).Returns("""{"errorCode":"UNSUPPORTED_MODEL"}""");
        var service = new ChatSession("test-key", client);

        // Act + Assert
        await Assert.ThrowsAsync<ChatException>(() => service.AskAsync("Hej!"));
    }

    [Fact]
    public void BuildPayload_HasTypeModelAndTomtePrompt()
    {
        // Arrange: klienten används inte här, men konstruktorn kräver en.
        var service = new ChatSession("test-key", Substitute.For<IChatClient>());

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
        var service = new ChatSession("test-key", Substitute.For<IChatClient>());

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
        var service = new ChatSession("test-key", Substitute.For<IChatClient>());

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

📁 `SantaChat_Tests/ChatLogTests.cs`

```csharp
namespace SantaChat_Tests;
using NSubstitute;
using SantaChat;

/// <summary>Tester av loggen. IFileStore är en mock, så ingen fil skrivs på disk.</summary>
public class ChatLogTests
{
    [Fact]
    public void Save_WritesTheQuestionToTheFile()
    {
        // Arrange: filen finns inte från början.
        var files = Substitute.For<IFileStore>();
        files.Exists("chatlog.json").Returns(false);
        var log = new ChatLog(files, "chatlog.json");
        var reply = new ChatReply { Text = "Hej!", Model = "gpt-4o-mini" };

        // Act
        log.Save("Hej Tomten!", reply);

        // Assert: exakt en skrivning, till rätt fil, och texten innehåller frågan.
        files.Received(1).WriteAllText("chatlog.json", Arg.Is<string>(json => json.Contains("Hej Tomten!")));
    }

    [Fact]
    public void Save_KeepsOldEntries_WhenTheFileAlreadyExists()
    {
        // Arrange: mocken låtsas att filen redan har en rad i sig.
        var files = Substitute.For<IFileStore>();
        files.Exists("chatlog.json").Returns(true);
        files.ReadAllText("chatlog.json").Returns("""[{ "Question": "Gammal fråga" }]""");
        var log = new ChatLog(files, "chatlog.json");

        // Act
        log.Save("Ny fråga", new ChatReply { Text = "Svar" });

        // Assert: både den gamla och den nya frågan skrivs tillbaka.
        files.Received(1).WriteAllText("chatlog.json",
            Arg.Is<string>(json => json.Contains("Gammal fråga") && json.Contains("Ny fråga")));
    }

    [Fact]
    public void Save_WritesTokensAndCredits_AsJson()
    {
        // Arrange
        var files = Substitute.For<IFileStore>();
        var log = new ChatLog(files, "chatlog.json");
        var reply = new ChatReply { Text = "Hej på dig, älskade tomte!", Model = "gpt-4o-mini", PromptTokens = 120, OutputTokens = 74, TotalTokens = 194, Credits = 187 };

        // Act
        log.Save("Hej Tomten!", reply);

        // Assert: Arg.Is kontrollerar innehållet i det som skrevs.
        files.Received(1).WriteAllText("chatlog.json", Arg.Is<string>(json =>
            json.Contains("\"Credits\": 187")
            && json.Contains("\"TotalTokens\": 194")
            && json.Contains("Hej på dig, älskade tomte!"))); // riktiga tecken, inte å
    }

    [Fact]
    public void Save_HandlesAnEmptyFile()
    {
        // Arrange: filen finns men är tom.
        var files = Substitute.For<IFileStore>();
        files.Exists("chatlog.json").Returns(true);
        files.ReadAllText("chatlog.json").Returns("");
        var log = new ChatLog(files, "chatlog.json");

        // Act
        log.Save("Hej", new ChatReply { Text = "Svar", Model = "gpt-4o-mini" });

        // Assert
        files.Received(1).WriteAllText("chatlog.json", Arg.Is<string>(json => json.Contains("Hej")));
    }
}
```

📁 `SantaChat_Tests/WishListTests.cs`

```csharp
namespace SantaChat_Tests;
using NSubstitute;
using SantaChat;

/// <summary>
/// Tester av önskelistan. IConsole är en NSubstitute-mock: den styr vad ReadLine ger tillbaka,
/// och vi kan fråga den vad som hände.
/// </summary>
public class WishListTests
{
    [Fact]
    public void Zero_When_Empty()
    {
        // Arrange: konsolen används inte här, men WishList kräver en.
        var console = Substitute.For<IConsole>();
        var wishlist = new WishList(console);

        // Act
        var items = wishlist.Count();

        // Assert
        Assert.Equal(0, items);
    }

    [Fact]
    public void Correct_amount_of_wishes()
    {
        // Arrange
        var wishlist = new WishList(Substitute.For<IConsole>());
        wishlist.Add("Cykel");
        wishlist.Add("Kattunge");
        wishlist.Add("Laptop");

        // Act
        var items = wishlist.Count();

        // Assert
        Assert.Equal(3, items);
    }

    [Fact]
    public void GetWishFromUser()
    {
        // Arrange: mocken svarar "Kattunge" när någon anropar ReadLine.
        var console = Substitute.For<IConsole>();
        console.ReadLine().Returns("Kattunge");
        var wishlist = new WishList(console);

        // Act
        string wish = wishlist.AskForAWish();

        // Assert: vi får exakt det mocken lovade (starkare än NotEmpty).
        Assert.Equal("Kattunge", wish);
    }

    [Fact]
    public void AskForAWish_AsksTheQuestion_BeforeReading()
    {
        // Arrange
        var console = Substitute.For<IConsole>();
        console.ReadLine().Returns("Cykel");
        var wishlist = new WishList(console);

        // Act
        wishlist.AskForAWish();

        // Assert: vi kontrollerar att frågan ställdes innan svaret lästes.
        console.Received(1).WriteLine("Vad vill du ha?");
        console.Received(1).ReadLine();
    }

    [Fact]
    public void AskForAWish_ReturnsEmptyString_WhenUserTypesNothing()
    {
        // Arrange: ReadLine kan returnera null (till exempel Ctrl+D). Koden ska då ge "".
        var console = Substitute.For<IConsole>();
        console.ReadLine().Returns((string?)null);
        var wishlist = new WishList(console);

        // Act
        var wish = wishlist.AskForAWish();

        // Assert
        Assert.Equal("", wish);
    }
}
```

## Steg 3: ta bort allt som inte längre behövs

Nu kan vi radera. Stå i `santachat/`-mappen:

```bash
rm -r SantaChat_Tests/Mocks
rm SantaChat_Tests/ChatLogNSubstituteTests.cs
rm SantaChat_Tests/ChatSessionNSubstituteTests.cs
rm SantaChat_Tests/WishListNSubstituteTests.cs
rm SantaChat_Tests/ChatSessionMoqTests.cs
rm SantaChat_Tests/ChatSessionFakeItEasyTests.cs
dotnet remove SantaChat_Tests package Moq
dotnet remove SantaChat_Tests package FakeItEasy
```

Använder du Windows och PowerShell? Skriv `Remove-Item -Recurse` i stället för `rm -r`, eller radera i filutforskaren eller i Rider/Visual Studio. Resultatet är detsamma.

Din `SantaChat_Tests.csproj` ska nu ha NSubstitute men varken Moq eller FakeItEasy:

```xml
<ItemGroup>
    <PackageReference Include="coverlet.collector" Version="6.0.4" />
    <PackageReference Include="Microsoft.NET.Test.Sdk" Version="17.14.1" />
    <PackageReference Include="NSubstitute" Version="6.2.0" />
    <PackageReference Include="xunit" Version="2.9.3" />
    <PackageReference Include="xunit.runner.visualstudio" Version="3.1.4" />
</ItemGroup>
```

## Steg 4: kör

```bash
dotnet test
```

Du ska få 15 gröna tester. Vi började med 11 och har fått fler, fast vi har tagit bort tre klasser. Skriver du ett eget test till nu är det en rad `Substitute.For<...>()` och en `.Returns(...)`, inte en ny klass.

## Vad vi vann, och vad vi lärde oss

- **Mindre kod att underhålla.** Tre låtsasklasser borta. När `IFileStore` får en ny metod behöver ingen skriva om en fake.
- **Tydligare tester.** Allt om ett test står i testet, inte i en klass tre mappar bort.
- **Data och beteende ligger isär.** JSON-texten bor i `TestData`, och mockarna bor i testerna.
- **Mer testat, inte mindre.** Det som fake-versionen bevisade är fortfarande bevisat, och vi fick till exempel testet för `null` från konsolen på köpet.

## Proffsens tips

Städa tidigt. Dagen du lämnar en "tillfällig" fake kvar i en `Mocks/`-mapp är dagen någon annan ärver den och tror att den är med flit. Det är som en halvfärdig kladdkaka i kylen: alla antar att någon annan vet vad den ska bli.

**Nästa del:** [6 Dependency injection med en container](santachat_6_di_container.md). Det är ninjadelen.

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
