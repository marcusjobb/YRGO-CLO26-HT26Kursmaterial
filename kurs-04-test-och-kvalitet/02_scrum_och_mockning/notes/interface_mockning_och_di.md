# Interface, mockning och DI: så gör du kod som går att testa

> Den här texten hör ihop med onsdagens föreläsningar och övningarna `tomtens_postbud_interface.md`, `mocka_chatten_nsubstitute.md` och `testa_felsvaret.md`. Du kan läsa den utan bildspelet.

Tomten har byggt en chatbox. Barnen skriver ett brev, en AI svarar som Tomten. Det är fint. Men hur testar du den?

Varje gång du kör ett test skulle chatboxen ringa upp en **riktig AI-tjänst** på internet. Det tar sekunder, det kostar pengar, svaret blir olika varje gång, och när nätet ligger nere blir ditt test rött fast din kod är felfri.

Ett bra unit test är **snabbt, gratis och alltid samma sak**. Så hur får vi det?

Svaret är: vi byter ut den riktiga AI-tjänsten mot en **låtsas-AI** i testet. Och för att kunna byta måste koden vara byggd på ett visst sätt. Resten av texten handlar om hur.

---

## Steg 1: problemet, kod som bygger sina egna beroenden

Så här ser koden ut när den är svår att testa:

```csharp
public class SantaChatService
{
    private readonly RealChatClient _client = new RealChatClient();   // klassen bygger sin egen AI-kontakt

    public async Task<string> ReplyAsync(string userText)
    {
        string prompt = $"Du är Tomten, svara snällt på svenska.\n{userText}";
        return await _client.AskAsync(prompt);
    }
}
```

Raden med `new RealChatClient()` är fällan. Klassen har **låst fast** sig vid den riktiga tjänsten. Det finns inget sätt att byta ut den utan att ändra i klassen.

Tänk på en pizzabagare som bara kan baka med sin egen ugn, som står fastmurad i väggen. Vill du smaka hans pizza utan att tända ugnen? Omöjligt. Låt honom i stället ta emot *vilken ugn som helst* när han börjar jobba, så kan du ge honom en liten testugn.

---

## Steg 2: interface, ett kontrakt

Ett **interface** är ett kontrakt: "den som vill vara en chatt-klient måste kunna `AskAsync`". Det säger *vad* som ska gå att göra, inte *hur*.

```csharp
namespace SantaChat;

public interface IChatClient
{
    Task<string> AskAsync(string prompt);
}
```

Den riktiga klienten uppfyller kontraktet:

```csharp
public class RealChatClient : IChatClient
{
    public async Task<string> AskAsync(string prompt)
    {
        // Tänk på att lägga till Try Catch
        // ... här ringer vi den riktiga tjänsten på internet ...
        return "svar från tjänsten";
    }
}
```

Och nu kan **vem som helst** uppfylla samma kontrakt, även en låtsas-klient i ett test. Namnet börjar på `I` av gammal vana i C#: `IChatClient`, `IEnumerable`, `IDisposable`.

---

## Steg 3: konstruktorinjektion, be om beroendet utifrån

Nu ändrar vi klassen så att den **tar emot** sin klient i stället för att bygga den:

```csharp
public class SantaChatService(IChatClient client)
{
    public async Task<string> ReplyAsync(string userText)
    {
        string prompt = $"Du är Tomten, svara snällt på svenska.\n{userText}";
        string answer = await client.AskAsync(prompt);

        if (answer.StartsWith("FAILURE"))
            throw new ChatFailedException(answer);

        return answer;
    }
}
```

Klassen frågar inte längre efter "den riktiga AI-tjänsten". Den frågar efter *något som kan `AskAsync`*. Vem som skickas in bestämmer den som skapar klassen.

Det här kallas **Dependency Injection** (DI, på svenska ungefär "beroendeinjektion"). Låter det stort? Det är bara det här: **ta emot det du behöver i konstruktorn, i stället för att bygga det själv.** När det sker i konstruktorn heter det **konstruktorinjektion**.

Felet vi kastar ligger i en egen klass, så att den som anropar kan fånga *just det felet*:

```csharp
public class ChatFailedException(string message) : Exception(message);
```

---

## Steg 4: vem bygger då allt? Composition root

Någon måste ändå skriva `new RealChatClient()` någonstans. Det stället är **composition root**: den enda platsen där du sätter ihop programmet, oftast `Program.cs`.

```csharp
// Program.cs
IChatClient client = new RealChatClient();
var service = new SantaChatService(client);

Console.WriteLine(await service.ReplyAsync("Hej Tomten!"));
```

Resten av programmet vet inget om `RealChatClient`. I testet bygger vi ihop det på ett annat sätt, med en låtsas-klient. Samma `SantaChatService`, annan klient.

*Senare, i större program, brukar ett ramverk sköta uppsättningen (en så kallad DI-container, till exempel `builder.Services.AddScoped<IChatClient, RealChatClient>()` i ASP.NET). Principen är exakt densamma.*

---

## Steg 5: test med en handskriven fake

En **fake** är en enkel låtsasversion som du skriver själv. Den gör det minsta som behövs.

```csharp
public class FakeChatClient : IChatClient
{
    public string Answer { get; set; } = "Ho ho ho!";
    public string? LastPrompt { get; private set; }

    public Task<string> AskAsync(string prompt)
    {
        LastPrompt = prompt;                 // vi minns vad vi fick
        return Task.FromResult(Answer);      // vi svarar det vi bestämt i förväg
    }
}
```

Och testet, med de tre stegen AAA som vanligt:

```csharp
[Fact]
public async Task ReplyAsync_NormalAnswer_ReturnsTheAnswer()
{
    // Arrange
    var fake = new FakeChatClient { Answer = "God jul, vännen!" };
    var service = new SantaChatService(fake);

    // Act
    string result = await service.ReplyAsync("Hej Tomten!");

    // Assert
    Assert.Equal("God jul, vännen!", result);
}
```

Testet körs på några millisekunder, kostar ingenting och ger alltid samma svar. Ingen AI inblandad. 🎉

Fakens `LastPrompt` låter oss dessutom kolla *vad Tomten skickade iväg*:

```csharp
Assert.Contains("Du är Tomten", fake.LastPrompt);
```

---

## Steg 6: NSubstitute, en fake utan att skriva klassen

Att skriva en `FakeChatClient` för varje interface blir snabbt tjatigt. Därför finns bibliotek som bygger fakes åt dig. Vi använder **NSubstitute** (installeras med `dotnet add package NSubstitute`).

```csharp
using NSubstitute;

var client = Substitute.For<IChatClient>();               // en färdig låtsas-klient
client.AskAsync(Arg.Any<string>()).Returns("Ho ho ho!");  // "vad du än får, svara Ho ho ho!"
```

Läs raden högt: *"När någon anropar `AskAsync` med vilken text som helst, returnera `Ho ho ho!`."* Det är allt.

| Du vill | Du skriver |
|---|---|
| skapa en låtsas-klient | `Substitute.For<IChatClient>()` |
| bestämma vad den svarar | `client.AskAsync(Arg.Any<string>()).Returns("svar")` |
| bestämma svaret för en viss text | `client.AskAsync("Hej").Returns("Hej själv")` |
| kolla att den anropades | `await client.Received(1).AskAsync(Arg.Any<string>())` |
| kolla att den **inte** anropades | `await client.DidNotReceive().AskAsync(Arg.Any<string>())` |
| få den att kasta ett fel | `client.AskAsync(Arg.Any<string>()).ThrowsAsync(new HttpRequestException("nätet är nere"))` (kräver `using NSubstitute.ExceptionExtensions;`) |

Samma test som ovan, nu med NSubstitute:

```csharp
[Fact]
public async Task ReplyAsync_NormalAnswer_ReturnsTheAnswer()
{
    // Arrange
    var client = Substitute.For<IChatClient>();
    client.AskAsync(Arg.Any<string>()).Returns("God jul, vännen!");
    var service = new SantaChatService(client);

    // Act
    string result = await service.ReplyAsync("Hej Tomten!");

    // Assert
    Assert.Equal("God jul, vännen!", result);
}
```

---

## Stub, mock, fake: vad är skillnaden?

Orden används slarvigt, även av proffs. Så här kan du tänka:

| Ord | Vad den gör | Exempel i dag |
|---|---|---|
| **Fake** | En enkel, fungerande låtsasversion | `FakeChatClient` som vi skrev |
| **Stub** | Svarar med färdiga svar, så att testet kan gå vidare | `.Returns("Ho ho ho!")` |
| **Mock** | Vi kollar *att den blev anropad* och hur | `.Received(1).AskAsync(...)` |

I vardagsprat säger folk "att mocka" om allt tre. Det är okej. Tentan frågar efter idén: *byt ut det riktiga mot något låtsas, så att testet blir snabbt och förutsägbart.*

---

## Testa att något gick fel

Tjänsten kan svara `HTTP 200` (allt ok!) men ändå skicka en text som börjar med `FAILURE`. Det är ett fel som ser ut som ett svar. Vi testar att vår kod fångar det:

```csharp
[Fact]
public async Task ReplyAsync_FailureAnswer_ThrowsChatFailedException()
{
    // Arrange
    var client = Substitute.For<IChatClient>();
    client.AskAsync(Arg.Any<string>()).Returns("FAILURE: slut på krediter");
    var service = new SantaChatService(client);

    // Act + Assert
    await Assert.ThrowsAsync<ChatFailedException>(() => service.ReplyAsync("Hej!"));
}
```

Det här är kärnan i *varför* vi mockar: du kan **framkalla fel på beställning**. Försök få en riktig AI-tjänst att skicka `FAILURE` precis när du vill. Det går inte. Med en låtsas-klient tar det en rad.

---

## Tumregler att ta med sig

1. **`new` inne i en klass betyder ofta "svårtestat".** Fråga: borde jag ta emot den här i konstruktorn?
2. **Bygg ihop allt på ett ställe**, i composition root.
3. **Mocka bara det som är långsamt, dyrt eller opålitligt:** nätverk, databas, klocka, filer. Mocka inte vanliga små klasser som `List<string>`.
4. **Ett interface är inte gratis.** Skapa det när du *behöver* byta ut något, inte för varje klass i programmet.
5. **Många mockar i ett test är en varningsklocka.** Då gör klassen för mycket.

*Proffsens tips: ett interface som bara har en enda klass och ingen anledning att någonsin ha två är oftast onödigt. Men en klass som pratar med internet, en databas eller klockan ska nästan alltid ha ett.*

---

## Nästa steg

Gör övningarna i ordning: `tomtens_postbud_interface.md` (🟢 handskriven fake), `mocka_chatten_nsubstitute.md` (🟢 NSubstitute) och `testa_felsvaret.md` (🟢 till 🟡 fel på beställning). Vill du jämföra NSubstitute med andra verktyg finns `testramverk_jamfort.md`.

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
