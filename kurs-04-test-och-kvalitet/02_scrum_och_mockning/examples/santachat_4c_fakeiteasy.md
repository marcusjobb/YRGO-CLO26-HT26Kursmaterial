# SantaChat 4c: samma sak med FakeItEasy (bara skillnaden)

> **Serien:** [1](santachat_1_utan_mockning.md) · [2](santachat_2_interface_och_fakes.md) · [3](santachat_3_testa_systemet_inte_mocken.md) · [4 NSubstitute](santachat_4_nsubstitute.md) · [4b Moq](santachat_4b_moq.md) · 4c FakeItEasy (du är här) · [5](santachat_5_rensa_och_behall_nsubstitute.md) · [6](santachat_6_di_container.md)

Det tredje stora biblioteket är **FakeItEasy**. Namnet säger vad det vill vara: lätt att läsa. Precis som i 4b är det ingen ny lektion, bara en översättning av samma tre tester.

> **Obs:** det finns flera saker som heter "FakeIt" på nätet (bland annat ett för C++ och ett för JavaScript). Det vi använder här är **FakeItEasy**, paketet för .NET.

## Mappar

```text
santachat/
└── SantaChat_Tests/
    ├── SantaChat_Tests.csproj                (ändrad: FakeItEasy)
    └── ChatSessionFakeItEasyTests.cs         NY
```

```bash
dotnet add SantaChat_Tests package FakeItEasy
```

## Testerna

📁 `SantaChat_Tests/ChatSessionFakeItEasyTests.cs`

```csharp
namespace SantaChat_Tests;
using FakeItEasy;
using SantaChat;

/// <summary>Samma tre tester som i ChatSessionTests, men med FakeItEasy. Bara skrivsättet skiljer.</summary>
public class ChatSessionFakeItEasyTests
{
    [Fact]
    public async Task AskAsync_ReturnsParsedReply_FromMockedJson()
    {
        // Arrange: A.Fake<T>() ger ett färdigt låtsasobjekt, ingen .Object behövs.
        var client = A.Fake<IChatClient>();
        A.CallTo(() => client.SendAsync(A<HttpRequestMessage>._))
            .Returns(FakeChatClient.Ok1MinAIJson);
        var service = new ChatSession("test-key", client);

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
        var client = A.Fake<IChatClient>();
        A.CallTo(() => client.SendAsync(A<HttpRequestMessage>._))
            .Returns(FakeChatClient.Ok1MinAIJson);
        var service = new ChatSession("test-key", client);

        // Act
        await service.AskAsync("Hej Tomten!");

        // Assert: MustHaveHappenedOnceExactly, och A<T>.That.Matches för villkoret.
        A.CallTo(() => client.SendAsync(A<HttpRequestMessage>.That.Matches(
            r => r.Method == HttpMethod.Post
                 && r.Headers.GetValues("API-KEY").Single() == "test-key")))
            .MustHaveHappenedOnceExactly();
    }

    [Fact]
    public async Task AskAsync_Throws_WhenTheJsonIsAnError()
    {
        // Arrange
        var client = A.Fake<IChatClient>();
        A.CallTo(() => client.SendAsync(A<HttpRequestMessage>._))
            .Returns("""{"errorCode":"UNSUPPORTED_MODEL"}""");
        var service = new ChatSession("test-key", client);

        // Act + Assert
        await Assert.ThrowsAsync<ChatException>(() => service.AskAsync("Hej!"));
    }
}
```

## Det som skiljer

1. **`A.Fake<IChatClient>()`** ger ett färdigt låtsasobjekt, som i NSubstitute. Ingen `.Object`.
2. **`A.CallTo(() => ...)`** är hur man *pratar om ett anrop*. Samma uttryck används både för att bestämma vad det svarar och för att kontrollera att det hände. Det är FakeItEasys signatur.
3. **`A<HttpRequestMessage>._`** betyder "vilket argument som helst" (understrecket läses som "vad som helst"). Vill du ha ett villkor skriver du `A<T>.That.Matches(x => ...)`.
4. **`.MustHaveHappenedOnceExactly()`** kontrollerar att anropet skedde exakt en gång. Det heter `Received(1)` i NSubstitute och `Verify(..., Times.Once)` i Moq.

Och en liten bonus: `.Returns(json)` fungerar direkt på en `Task<string>`. Du behöver inte slå in det i `Task.FromResult`.

## Alla tre i en tabell

Spara den här. Den är nyttig första gången du hamnar i ett projekt som använder "fel" bibliotek.

| Du vill … | NSubstitute | Moq | FakeItEasy |
|---|---|---|---|
| Skapa låtsasobjekt | `Substitute.For<IX>()` | `new Mock<IX>()` | `A.Fake<IX>()` |
| Skicka in det i klassen | `x` | `x.Object` | `x` |
| Svara på ett anrop | `x.M(...).Returns(v)` | `x.Setup(c => c.M(...)).Returns(v)` | `A.CallTo(() => x.M(...)).Returns(v)` |
| Svara på ett async-anrop | `x.M(...).Returns(v)` | `.ReturnsAsync(v)` | `.Returns(v)` |
| Vilket argument som helst | `Arg.Any<T>()` | `It.IsAny<T>()` | `A<T>._` |
| Argument med villkor | `Arg.Is<T>(a => ...)` | `It.Is<T>(a => ...)` | `A<T>.That.Matches(a => ...)` |
| Exakt ett anrop | `x.Received(1).M(...)` | `x.Verify(c => c.M(...), Times.Once)` | `A.CallTo(() => x.M(...)).MustHaveHappenedOnceExactly()` |
| Inget anrop alls | `x.DidNotReceive().M(...)` | `x.Verify(..., Times.Never)` | `A.CallTo(...).MustNotHaveHappened()` |

Alla tre gör samma jobb och alla tre går bra att använda. Det som gör mest skillnad i vardagen är hur du *läser* dem. Kan du NSubstitute kan du läsa de andra två med den här tabellen bredvid dig.

## Proffsens tips

Ingen blir en bra testare av att välja "rätt" bibliotek. De blir det av att skriva tester som är *små, tydliga och skyddar något*. Biblioteket är verktyget, inte hantverket. En bra snickare kan använda tre sorters hammare.

**Nästa:** [5 Rensa bort mock-klasser och behåll bara NSubstitute](santachat_5_rensa_och_behall_nsubstitute.md).

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
