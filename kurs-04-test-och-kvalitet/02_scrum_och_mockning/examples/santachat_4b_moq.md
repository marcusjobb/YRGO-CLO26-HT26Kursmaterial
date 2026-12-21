# SantaChat 4b: samma sak med Moq (bara skillnaden)

> **Serien:** [1](santachat_1_utan_mockning.md) · [2](santachat_2_interface_och_fakes.md) · [3](santachat_3_testa_systemet_inte_mocken.md) · [4 NSubstitute](santachat_4_nsubstitute.md) · 4b Moq (du är här) · [4c FakeItEasy](santachat_4c_fakeiteasy.md) · [5](santachat_5_rensa_och_behall_nsubstitute.md) · [6](santachat_6_di_container.md)

Det här är ingen ny lektion, bara en översättning. **Moq** är ett av de äldsta och mest använda mock-biblioteken i .NET, och du kommer att möta det i många gamla och nya kodbaser. Tänk "samma pjäs, annan kostym": vi testar samma `ChatSession`, med samma tre tester som i del 4, men skriver mocken på Moqs sätt.

Du behöver inte lära dig Moq utantill. Du ska kunna *läsa* det när du ser det.

## Mappar

Ingen ny mapp. Det är en ny fil bredvid de andra, och ett nytt paket:

```text
santachat/
└── SantaChat_Tests/
    ├── SantaChat_Tests.csproj                (ändrad: Moq)
    └── ChatSessionMoqTests.cs                NY
```

```bash
dotnet add SantaChat_Tests package Moq
```

## Testerna

📁 `SantaChat_Tests/ChatSessionMoqTests.cs`

```csharp
namespace SantaChat_Tests;
using Moq;
using SantaChat;

/// <summary>Samma tre tester som i ChatSessionTests, men med Moq. Bara skrivsättet skiljer.</summary>
public class ChatSessionMoqTests
{
    [Fact]
    public async Task AskAsync_ReturnsParsedReply_FromMockedJson()
    {
        // Arrange: Moq gör en Mock<T>. Själva låtsasobjektet heter .Object.
        var client = new Mock<IChatClient>();
        client.Setup(c => c.SendAsync(It.IsAny<HttpRequestMessage>()))
              .ReturnsAsync(FakeChatClient.Ok1MinAIJson);
        var service = new ChatSession("test-key", client.Object);

        // Act
        var result = await service.AskAsync("Hej Tomten!");

        // Assert
        Assert.Equal(FakeChatClient.AnswerText, result.Text);
        Assert.Equal(194, result.TotalTokens);
    }

    [Fact]
    public async Task AskAsync_SendsOneRequest_WithTheApiKey()
    {
        // Arrange
        var client = new Mock<IChatClient>();
        client.Setup(c => c.SendAsync(It.IsAny<HttpRequestMessage>()))
              .ReturnsAsync(FakeChatClient.Ok1MinAIJson);
        var service = new ChatSession("test-key", client.Object);

        // Act
        await service.AskAsync("Hej Tomten!");

        // Assert: Verify på mocken, med Times.Once.
        client.Verify(c => c.SendAsync(It.Is<HttpRequestMessage>(
            r => r.Method == HttpMethod.Post
                 && r.Headers.GetValues("API-KEY").Single() == "test-key")), Times.Once);
    }

    [Fact]
    public async Task AskAsync_Throws_WhenTheJsonIsAnError()
    {
        // Arrange
        var client = new Mock<IChatClient>();
        client.Setup(c => c.SendAsync(It.IsAny<HttpRequestMessage>()))
              .ReturnsAsync("""{"errorCode":"UNSUPPORTED_MODEL"}""");
        var service = new ChatSession("test-key", client.Object);

        // Act + Assert
        await Assert.ThrowsAsync<ChatException>(() => service.AskAsync("Hej!"));
    }
}
```

## Det som skiljer

Fyra saker, och det är allt:

1. **`new Mock<IChatClient>()` och `.Object`.** I Moq är mocken en *hållare* (`Mock<T>`) runt själva låtsasobjektet. Du ställer in saker på hållaren (`client.Setup(...)`) och skickar in `client.Object` till klassen du testar. NSubstitute har ingen hållare: `Substitute.For<T>()` *är* objektet.
2. **`Setup(...).ReturnsAsync(...)`.** Du säger "när någon anropar det här, svara så här" i två steg: `Setup` med en lambda som beskriver anropet, och sedan vad den svarar.
3. **`It.IsAny<T>()` och `It.Is<T>(...)`** heter `Arg.Any<T>()` och `Arg.Is<T>(...)` i NSubstitute.
4. **`Verify(..., Times.Once)`** är det som heter `Received(1)` i NSubstitute. Det kommer *efter* handlingen, precis som förut.

## Skillnaden sida vid sida

Samma sak, två skrivsätt:

```csharp
// NSubstitute
var client = Substitute.For<IChatClient>();
client.SendAsync(Arg.Any<HttpRequestMessage>()).Returns(json);
var service = new ChatSession("test-key", client);
```

```csharp
// Moq
var client = new Mock<IChatClient>();
client.Setup(c => c.SendAsync(It.IsAny<HttpRequestMessage>())).ReturnsAsync(json);
var service = new ChatSession("test-key", client.Object);
```

Moq är lite mer skrivet (lambdan `c => c.` och `.Object`), men många tycker att det är tydligare vad som är "uppsättning" och vad som är "själva objektet". Det är en smaksak.

## Proffsens tips

Välj det bibliotek som redan finns i kodbasen du jobbar i. Blanda inte två mock-bibliotek i samma projekt, för då måste alla på teamet kunna båda. Börjar du på ett nytt projekt: välj ett, skriv ner varför, och håll er till det.

**Nästa:** [4c FakeItEasy](santachat_4c_fakeiteasy.md).

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
