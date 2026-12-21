---
marp: true
theme: nion-dark
paginate: true
footer: "© 2025–2026 Nion Education. Får inte användas av andra skolor utan tillstånd."
---

<!-- _class: title -->

# 🧸 Varför mocka?

Interface gör koden testbar

Marcus Ackre Medina · YRGO · CLO26

![w:520](images/tomte_fel_present.png)

---

<!-- _class: lead -->

# 🎅 Tomtens problem

Tomtens chatbox ska svara barn på julaftons morgon. Den ska prata med en **riktig AI** på internet.

Nissarna har skrivit klassen. Nu ska den testas.

Vad kan gå fel? 😬

---

## Klassen som nissarna skrev

```csharp
namespace SantaChat;

public class SantaChatService
{
    public async Task<string> ReplyAsync(string userText)
    {
        // Tänk på att lägga till Try Catch
        var http = new HttpClient();
        var prompt = "Du är Tomten, svara snällt på svenska. " + userText;
        var response = await http.PostAsync("https://ai.example/chat", new StringContent(prompt));
        return await response.Content.ReadAsStringAsync();
    }
}
```

Ser det oskyldigt ut? Titta på **rad 8**. `new HttpClient()` mitt inne i klassen.

### 🤔 Vad händer när vi skriver ett test för den här?

---

## Fyra problem på en gång

Testet ringer den **riktiga** AI:n:

1. 🐌 **Långsamt.** Ett nätverksanrop tar sekunder, inte millisekunder. Hundra tester blir minuter.
2. 💸 **Dyrt.** Varje anrop kostar pengar. Din testkörning kostar.
3. 🎲 **Slumpmässigt.** AI:n svarar olika varje gång. Hur skriver du `Assert.Equal` på det?
4. 📴 **Sårbart.** Är internet nere eller AI:n överbelastad? Då blir testet rött fast **din kod är rätt**.

Ett test som blir rött av fel orsak är värre än inget test. Du slutar lita på det.

---

![Tomten stirrar på en lång önskelista med skräckslagen blick w:760](images/tomte_last_fel.png)

*Tomten när testerna blev röda på julafton, och felet inte ens fanns i hans kod.*

---

## Liknelsen: kladdkakan

Du vill veta om **receptet** till kladdkakan är bra.

Då bakar du inte kakan med riktig choklad för 300 kronor varje gång du vill prova en ny mängd socker.

Du provar med **en liten bit** hemma i köket. Du vill testa **receptet**, inte affären.

På samma sätt: vi vill testa **tomtens kod**, inte internet.

---

## Lösningen: byt ut det som är utanför

Vi flyttar ut anropet till AI:n bakom ett **interface**.

Ett interface är ett **kontrakt**: "den som är en `IChatClient` kan svara på en fråga". Det säger *vad*, inte *hur*.

```csharp
namespace SantaChat;

public interface IChatClient
{
    Task<string> AskAsync(string prompt);
}
```

Tre rader. Det är hela knepet.

---

## Nu kan klassen bero på kontraktet

```csharp
namespace SantaChat;

public class SantaChatService(IChatClient client)
{
    public async Task<string> ReplyAsync(string userText)
    {
        // Tänk på att lägga till Try Catch
        var prompt = "Du är Tomten, svara snällt på svenska. " + userText;
        var answer = await client.AskAsync(prompt);

        if (answer.StartsWith("FAILURE"))
            throw new ChatFailedException(answer);

        return answer;
    }
}
```

Ingen `new HttpClient()` längre. Klassen **vet inte** vem som svarar. Den vet bara att någon **kan** svara.

---

## Hur såg det ut i testet?

Vi skriver en liten **låtsas-AI** för hand:

```csharp
public class FakeChatClient : IChatClient
{
    public Task<string> AskAsync(string prompt)
        => Task.FromResult("Ho ho ho! God jul!");
}
```

--- 

Och testet, AAA som vanligt:

```csharp
[Fact]
public async Task ReplyAsync_ReturnsAnswerFromClient()
{
    // Arrange
    var service = new SantaChatService(new FakeChatClient());

    // Act
    var result = await service.ReplyAsync("Hej Tomten!");

    // Assert
    Assert.Equal("Ho ho ho! God jul!", result);
}
```

---

<!-- WOW-MOMENT: testet körs på ~2 ms utan nätverk, mot ett test på flera sekunder och ett slumpsvar mot den riktiga AI:n -->

<!-- _class: lead -->

# ⚡ Tryck på kör

Vi kör **båda** versionerna:

1. Testet mot **riktiga AI:n**. Vi väntar. Och väntar.
2. Testet mot **låtsas-AI:n**.

Titta på tiden i testfönstret.

---

## Resultatet

| Test | Tid | Kostnad | Samma svar varje gång? |
|---|---|---|---|
| Mot riktiga AI:n | flera sekunder | pengar | nej |
| Mot låtsas-AI:n | **ca 2 ms** | 0 kr | **ja** |

Hundra tester mot låtsas-AI:n tar **en blinkning**.

💡 **Det är det här som kallas att göra koden testbar.** Inte mer magi än så.

---

## Vad vi lärde oss

- `new` på något som pratar med omvärlden (nätverk, fil, databas, klocka) **låser fast** din kod
- Ett **interface** är ett kontrakt som låter dig byta ut delen
- I produktion sitter den **riktiga** delen där. I testet sitter en **låtsasdel**.
- Då testar du **din** kod, inte internet

Nästa föreläsning: vi slipper skriva `FakeChatClient` för hand. 🎭

---

## 🧠 Fundera själv

Vilka saker i din egen kod ligger bakom ett `new` som du **inte** vill testa på riktigt?

- Skickar mejl?
- Läser en fil?
- Frågar vad klockan är?
- Anropar en annan tjänst?

Skriv ner tre. De är kandidater för ett interface.

---

<!-- Bildplatser som saknas (beställ med bildgen.py, --stil-forval intro):
     1. Nisse som står i snöstorm och ropar i telefon, ingen svarar (AI:n är nere)
     2. Nisse som provsmakar en liten kladdkakebit i köket (liknelsen)
     3. Stoppur som visar 2 ms bredvid ett stoppur som visar flera sekunder (wow-momentet)
-->
