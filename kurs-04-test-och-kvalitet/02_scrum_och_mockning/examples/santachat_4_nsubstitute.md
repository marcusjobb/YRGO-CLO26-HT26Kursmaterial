# SantaChat 4 av 8: skippa de egna klasserna och använd NSubstitute

> **Serien:** [1 Utan mockning](santachat_1_utan_mockning.md) · [2 Interface och egna fakes](santachat_2_interface_och_fakes.md) · [3 Testa systemet, inte mocken](santachat_3_testa_systemet_inte_mocken.md) · 4 NSubstitute (du är här) · [4b Moq](santachat_4b_moq.md) · [4c FakeItEasy](santachat_4c_fakeiteasy.md) · [5 Rensa och behåll NSubstitute](santachat_5_rensa_och_behall_nsubstitute.md) · [6 Dependency injection med container](santachat_6_di_container.md)

I del 2 skrev vi tre låtsasklasser för hand. Det funkade, men det blev mycket kod för lite nytta, och varje gång vi ville ha ett nytt beteende ("svara med ett fel", "svara 'Cykel' i stället för 'Kattunge'") fick vi bygga om klassen.

Ett **mock-bibliotek** skriver låtsasklassen åt oss, medan testet körs. Vi säger bara vad den ska svara. I den här serien börjar vi med **NSubstitute**. I 4b och 4c ser du samma tester med Moq och FakeItEasy.

Ord du kommer att höra: *mock*, *stub*, *fake*, *substitute*. På jobbet används de lite hur som helst, och de flesta menar samma sak: **en låtsasversion av ett beroende.** Bli inte nervös om någon säger fel ord.

## Så ser mapparna ut efter del 4

Vi tar inte bort något än. Fakes och NSubstitute ligger sida vid sida, så att du kan jämföra. Det städar vi i del 5.

```text
santachat/
└── SantaChat_Tests/
    ├── SantaChat_Tests.csproj                (ändrad: NSubstitute)
    ├── ChatLogNSubstituteTests.cs            NY
    ├── ChatSessionNSubstituteTests.cs        NY
    ├── WishListNSubstituteTests.cs           NY
    ├── ChatLogTests.cs
    ├── ChatSessionTests.cs
    ├── WishListTests.cs
    └── Mocks/                                (finns kvar, för jämförelsen)
```

## Installera

```bash
dotnet add SantaChat_Tests package NSubstitute
```

Då får din `SantaChat_Tests.csproj` en rad till i `PackageReference`-listan:

```xml
<PackageReference Include="NSubstitute" Version="6.2.0" />
```

Och överst i varje testfil behöver du `using NSubstitute;`.

## Fem saker du behöver kunna

Det är allt som krävs för nästan alla tester du kommer att skriva. Titta på dem en i taget:

| Vad du vill | NSubstitute |
|---|---|
| Skapa ett låtsasobjekt av ett interface | `var client = Substitute.For<IChatClient>();` |
| Bestämma vad en metod svarar | `client.SendAsync(Arg.Any<HttpRequestMessage>()).Returns("json");` |
| Svara olika vid olika anrop i följd | `console.ReadLine().Returns("Hej", "sluta");` |
| Kontrollera att något anropades exakt en gång | `client.Received(1).SendAsync(...);` |
| Kontrollera att något *inte* anropades | `client.DidNotReceive().SendAsync(...);` |

Och två sätt att säga *vilket argument* du menar:

- `Arg.Any<T>()` betyder "vad som helst duger".
- `Arg.Is<T>(x => villkor)` betyder "bara om det här stämmer".

Det är **ingen** klass att skriva, ingen `Mocks/`-mapp och inga `Fake...`-filer.

## Test 1: ChatSession med en mock av IChatClient

Samma tre mock-tester som i del 3. Jämför med `ChatSessionTests.cs`:

📁 `SantaChat_Tests/ChatSessionNSubstituteTests.cs`

```csharp
namespace SantaChat_Tests;
using NSubstitute;
using SantaChat;

/// <summary>Samma tester som i ChatSessionTests, men med en NSubstitute-mock i stället för vår handskrivna FakeChatClient.</summary>
public class ChatSessionNSubstituteTests
{
    [Fact]
    public async Task AskAsync_ReturnsParsedReply_FromMockedJson()
    {
        // Arrange: NSubstitute skapar klienten åt oss, och vi bestämmer vad den returnerar.
        var client = Substitute.For<IChatClient>();
        client.SendAsync(Arg.Any<HttpRequestMessage>()).Returns(FakeChatClient.Ok1MinAIJson);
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
        var client = Substitute.For<IChatClient>();
        client.SendAsync(Arg.Any<HttpRequestMessage>()).Returns(FakeChatClient.Ok1MinAIJson);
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
}
```

Gå igenom `AskAsync_SendsOneRequest_WithTheApiKey`. Det här testet kunde vi **inte** skriva med vår handskrivna `FakeChatClient`. Den tog emot anropet och slängde det. Nu kan vi fråga mocken efteråt: kom det *exakt ett* anrop, med POST och rätt nyckel i rubriken? `Received(1)` med `Arg.Is` svarar på det.

Raden `client.SendAsync(Arg.Any<HttpRequestMessage>()).Returns(FakeChatClient.Ok1MinAIJson)` är den som ersätter hela `FakeChatClient`-klassens logik. Och märk att JSON-texten fortfarande kommer från `FakeChatClient`. Den ska vi flytta i del 5, så att vi kan ta bort klassen.

## Test 2: ChatLog med en mock av IFileStore

📁 `SantaChat_Tests/ChatLogNSubstituteTests.cs`

```csharp
namespace SantaChat_Tests;
using NSubstitute;
using SantaChat;

/// <summary>Samma tester som i ChatLogTests, men med en NSubstitute-mock i stället för vår handskrivna FakeFileStore.</summary>
public class ChatLogNSubstituteTests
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

I `Save_KeepsOldEntries_WhenTheFileAlreadyExists` får mocken *låtsas* att filen redan har en rad i sig:

```csharp
files.Exists("chatlog.json").Returns(true);
files.ReadAllText("chatlog.json").Returns("""[{ "Question": "Gammal fråga" }]""");
```

Med `FakeFileStore` fick vi anropa `Save` två gånger för att få en gammal rad. Nu bestämmer vi läget direkt, och testet blir kortare och tydligare.

## Test 3: WishList med en mock av IConsole

I del 3 sa vi att `GetWishFromUser` var ett svagt test, eftersom `TestConsole` alltid svarade "Kattunge". Titta på vad som blir möjligt nu:

📁 `SantaChat_Tests/WishListNSubstituteTests.cs`

```csharp
namespace SantaChat_Tests;
using NSubstitute;
using SantaChat;

/// <summary>
/// Samma tester som i WishListTests, men med NSubstitute i stället för vår egen TestConsole.
/// Skillnaden: mocken styr själv vad ReadLine ger tillbaka, och vi kan fråga den vad som hände.
/// </summary>
public class WishListNSubstituteTests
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

        // Assert: det här kan TestConsole inte göra, eftersom den bara sväljer anropen.
        console.Received(1).WriteLine("Vad vill du ha?");
        console.Received(1).ReadLine();
    }

    [Fact]
    public void AskForAWish_ReturnsEmptyString_WhenUserTypesNothing()
    {
        // Arrange: ReadLine kan returnera null (t.ex. Ctrl+D). Koden ska då ge "".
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

Tre förbättringar som den handskrivna klassen inte klarade:

- **`GetWishFromUser`** bestämmer själv vad användaren "skriver" och kontrollerar att *exakt det* kommer tillbaka (`Assert.Equal("Kattunge", wish)`). Det är ett starkare test än `NotEmpty`.
- **`AskForAWish_AsksTheQuestion_BeforeReading`** kontrollerar att frågan "Vad vill du ha?" faktiskt skrevs ut.
- **`AskForAWish_ReturnsEmptyString_WhenUserTypesNothing`** låter mocken svara `null`, som när någon trycker Ctrl+D. Då ska koden ge en tom sträng. `TestConsole` kunde aldrig svara null.

Och `Zero_When_Empty` och `Correct_amount_of_wishes` är nästan lika som förut. `Add` och `Count` rör aldrig konsolen, så vi skickar bara in en tom mock för att konstruktorn ska bli nöjd.

## Jämförelsen

| | Egna fakes (del 2–3) | NSubstitute (del 4) |
|---|---|---|
| Kod att skriva per beroende | En klass, 10 till 40 rader | Ingen, en rad i testet |
| Byta svar mellan tester | Ny klass eller ändrad konstruktor | `.Returns(...)` per test |
| Kontrollera att något anropades | Måste skrivas in i klassen själv | `Received(1)` |
| Svara `null` eller kasta fel | Måste skrivas in i klassen | `.Returns((string?)null)`, `.Throws(...)` |
| Fördelen | Det syns exakt vad som händer. Inget "magiskt" | Mindre kod, mer flexibelt |
| Nackdelen | Växer snabbt, blir ett eget projekt | Du måste lära dig biblioteket |

Det finns inget "rätt". På många jobb har man en handskriven fake för det som används överallt (till exempel en databas i minnet), och ett mock-bibliotek för resten.

## Kör allihop

```bash
dotnet test
```

Du ska få 23 gröna tester: 11 från del 3 och 12 nya. Vi har nu **två uppsättningar tester som gör samma sak.** Det är med flit. I del 5 tar vi bort den ena.

## Proffsens tips

Mock-bibliotek är som en blandare: fantastisk, men det går också att blanda ihop en hel kökshylla med det. Mocka bara det som är *långsamt, dyrt eller slumpmässigt* (nätverk, disk, tid, slumptal). Mocka aldrig dina egna små hjälpklasser bara för att du kan. Då har du plötsligt ett test som bara kontrollerar att dina mockar pratar med varandra, och då är vi tillbaka i del 3.

**Nästa:** samma tester med [4b Moq](santachat_4b_moq.md), sedan [4c FakeItEasy](santachat_4c_fakeiteasy.md), och i [del 5](santachat_5_rensa_och_behall_nsubstitute.md) städar vi.

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
