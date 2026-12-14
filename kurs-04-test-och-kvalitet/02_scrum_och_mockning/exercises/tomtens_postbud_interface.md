# 📮 Tomtens postbud: din första handskrivna fake

Tomten har ett problem. Hans chatbox skickar varje brev med ett **postbud** (`IChatClient`) till en AI långt borta, och AI:n svarar när den har lust. Ibland efter tre sekunder, ibland aldrig. Hur ska Tomten kunna testa sin kod när postbudet är så opålitligt?

Du löser det genom att **anställa ett låtsas-postbud** som alltid svarar direkt, och som skriver upp vad han fick i handen. Det är en **fake**.

> 🟢 **Nivå:** grön. Du behöver ha läst (eller hört föreläsningen om) `interface_mockning_och_di.md`, steg 1 till 5. Ingen NSubstitute än, bara vanlig C#.

---

## Förberedelser

```bash
dotnet new classlib -n SantaChat -f net10.0
dotnet new xunit -n SantaChat.Tests -f net10.0
dotnet add SantaChat.Tests reference SantaChat
```

Ta bort `Class1.cs` och `UnitTest1.cs`. Skapa de här tre filerna i `SantaChat`:

`IChatClient.cs`

```csharp
namespace SantaChat;

public interface IChatClient
{
    Task<string> AskAsync(string prompt);
}
```

`ChatFailedException.cs`

```csharp
namespace SantaChat;

public class ChatFailedException(string message) : Exception(message);
```

`SantaChatService.cs`

```csharp
namespace SantaChat;

public class SantaChatService(IChatClient client)
{
    public async Task<string> ReplyAsync(string userText)
    {
        // Tänk på att lägga till Try Catch
        string prompt = $"Du är Tomten, svara snällt på svenska.\n{userText}";
        string answer = await client.AskAsync(prompt);

        if (answer.StartsWith("FAILURE"))
            throw new ChatFailedException(answer);

        return answer;
    }
}
```

Läs koden en gång. Ser du att `SantaChatService` aldrig säger `new` på något? Den **ber om** sitt postbud i konstruktorn. Det är det som gör att du kan byta ut honom.

Skapa sedan `SantaChatServiceTests.cs` i `SantaChat.Tests`, med `using SantaChat;` överst.

Fastnar du på xUnit: `../../01_unit_testning/notes/koppla_in_xunit.md`.

---

## 🟢 Varv 1: Anställ ett låtsas-postbud

*Postbudet ska bara kunna två saker: svara det vi sagt åt honom att svara, och komma ihåg vad han fick i handen.*

Skapa `FakeChatClient.cs` i **testprojektet** (det är en testhjälpare, den hör inte hemma i produktionskoden):

```csharp
using SantaChat;

public class FakeChatClient : IChatClient
{
    public string Answer { get; set; } = "Ho ho ho!";
    public string? LastPrompt { get; private set; }

    public Task<string> AskAsync(string prompt)
    {
        // Din kod här: kom ihåg prompten, returnera Answer
        throw new NotImplementedException();
    }
}
```

Fyll i metoden. Två rader räcker. Tips: `Task.FromResult(...)` packar in ett vanligt värde i en `Task`.

<details>
<summary>Lösningsförslag</summary>

```csharp
public Task<string> AskAsync(string prompt)
{
    LastPrompt = prompt;
    return Task.FromResult(Answer);
}
```

</details>

---

## 🟢 Varv 2: Svarar Tomten det postbudet kommer med?

*Postbudet kommer tillbaka med "God jul, vännen!". Tomten ska skicka vidare exakt det.*

Skriv ett test: `ReplyAsync_NormalAnswer_ReturnsTheAnswer`. Använd AAA:

1. **Arrange:** skapa en `FakeChatClient` med `Answer = "God jul, vännen!"` och en `SantaChatService` som får den.
2. **Act:** anropa `await service.ReplyAsync("Hej Tomten!")`.
3. **Assert:** `Assert.Equal("God jul, vännen!", result);`

Metoden måste vara `async Task`, inte `void`:

```csharp
[Fact]
public async Task ReplyAsync_NormalAnswer_ReturnsTheAnswer()
{
    // ...
}
```

**Förutsäg:** rött eller grönt? (Grönt direkt, koden finns redan. Bevisa att testet kan bli rött: ändra `"God jul, vännen!"` i `Assert` till något annat, kör, och se det bli rött. Ändra tillbaka.)

<details>
<summary>Lösningsförslag</summary>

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

</details>

---

## 🟢 Varv 3: Vad skickade Tomten iväg?

*Det viktiga är inte bara vad som kommer tillbaka, utan vad Tomten skrev i brevet. Han ska alltid säga åt AI:n att vara Tomten.*

Skriv ett test: `ReplyAsync_AnyText_SendsTomtePromptToClient`.

- Låt `service` svara på `"Hej Tomten!"`.
- Kolla att `fake.LastPrompt` **innehåller** `"Du är Tomten"` (`Assert.Contains`).
- Kolla också att den innehåller användarens text, `"Hej Tomten!"`.

**Förutsäg innan du kör:** blir det grönt? Varför just det?

<details>
<summary>Lösningsförslag</summary>

```csharp
[Fact]
public async Task ReplyAsync_AnyText_SendsTomtePromptToClient()
{
    // Arrange
    var fake = new FakeChatClient();
    var service = new SantaChatService(fake);

    // Act
    await service.ReplyAsync("Hej Tomten!");

    // Assert
    Assert.Contains("Du är Tomten", fake.LastPrompt);
    Assert.Contains("Hej Tomten!", fake.LastPrompt);
}
```

Det här är idén bakom en **mock**: vi kollar inte bara vad som kom ut, utan *vad som skickades in*. Det klarade vi med en handskriven `LastPrompt`. I nästa övning gör NSubstitute det åt dig.

</details>

---

## 🟢 Varv 4: Tänk efter

Svara med egna ord, två till tre meningar per fråga. Det finns inga fel svar, men det finns bra svar.

1. Varför la vi `FakeChatClient` i **testprojektet** och inte i `SantaChat`?
2. Vad hade hänt om `SantaChatService` skrivit `new RealChatClient()` inne i sig själv? Kunde du fortfarande gjort Varv 2?
3. Vad är det som egentligen gör att vi **kan** byta ut postbudet?

<details>
<summary>Lösningsförslag</summary>

1. Fakens enda jobb är att hjälpa tester. Den ska inte följa med när programmet levereras till användarna.
2. Nej. Då hade tjänsten alltid ringt den riktiga AI-tjänsten, och det går inte att byta ut den från testet. Interfacet och konstruktorn är det som öppnar dörren.
3. Två saker tillsammans: att klassen pratar med ett **interface** (`IChatClient`) och att den **tar emot** det i konstruktorn (konstruktorinjektion).

Har du formulerat det annorlunda? Bra. Huvudsaken är att idén finns med.

</details>

---

## ✅ Det här har du gjort

- Skrivit en **fake** för ett interface, för hand.
- Testat en klass utan att nå internet, på några millisekunder.
- Sett att du kan kolla *vad som skickades in*, inte bara vad som kom ut.

Nästa övning: `mocka_chatten_nsubstitute.md`. Då slipper du skriva fake-klassen. 🎅

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
