---
marp: true
theme: nion-dark
paginate: true
footer: "© 2025–2026 Nion Education. Får inte användas av andra skolor utan tillstånd."
---

<!-- _class: title -->

# 🎭 NSubstitute

Låtsasdelar på tre rader

Marcus Ackre Medina · YRGO · CLO26

![w:520](images/nisse_planning_poker.png)

---

## Förra gången

Vi skrev en `FakeChatClient` för hand:

```csharp
public class FakeChatClient : IChatClient
{
    public Task<string> AskAsync(string prompt)
        => Task.FromResult("Ho ho ho! God jul!");
}
```

Det funkar. Men tänk dig att du behöver en fake som svarar *olika* i varje test, en som kastar fel, en som räknar hur många gånger den anropades...

Då skriver du **fem klasser** och tröttnar. 😮‍💨

---

## Lösningen: NSubstitute

Ett bibliotek som **bygger låtsasdelen åt dig**, direkt i testet.

Installera i testprojektet:

```bash
dotnet add package NSubstitute
```

Överst i testfilen:

```csharp
using NSubstitute;
using SantaChat;
```

---

## Din första mock: tre rader

```csharp
[Fact]
public async Task ReplyAsync_ReturnsAnswerFromClient()
{
    // Arrange
    var client = Substitute.For<IChatClient>();
    client.AskAsync(Arg.Any<string>()).Returns("Ho ho ho! God jul!");
    var service = new SantaChatService(client);

    // Act
    var result = await service.ReplyAsync("Hej Tomten!");

    // Assert
    Assert.Equal("Ho ho ho! God jul!", result);
}
```

Rad för rad på nästa bild.

---

## Vad gör varje rad?

```csharp
var client = Substitute.For<IChatClient>();
```

*"Bygg mig en låtsas-`IChatClient`."* Ingen klass att skriva.

```csharp
client.AskAsync(Arg.Any<string>()).Returns("Ho ho ho! God jul!");
```

*"När någon anropar `AskAsync` med **vilken text som helst**, svara `Ho ho ho! God jul!`."*

`Arg.Any<string>()` betyder "vad som helst duger".

```csharp
var service = new SantaChatService(client);
```

Vi ger tjänsten vår låtsasdel. Resten är vanlig AAA.

---

## Kolla att den faktiskt anropades

Ibland är det inte svaret som är poängen, utan att **något hände**.

```csharp
[Fact]
public async Task ReplyAsync_AsksTheClientExactlyOnce()
{
    var client = Substitute.For<IChatClient>();
    client.AskAsync(Arg.Any<string>()).Returns("Hej!");
    var service = new SantaChatService(client);

    await service.ReplyAsync("Hej Tomten!");

    await client.Received(1).AskAsync(Arg.Any<string>());
}
```

`Received(1)` betyder: *"AI:n ska ha blivit tillfrågad exakt en gång."* Fick den 0 eller 2 anrop blir testet rött.

---

## Kolla vad som skickades

Tjänsten lägger till en tomteprompt. Stämmer det?

```csharp
await client.Received(1).AskAsync(Arg.Is<string>(p =>
    p.Contains("Du är Tomten") && p.Contains("Hej Tomten!")));
```

`Arg.Is<string>(...)` är som `Arg.Any`, fast med ett **villkor**. Här: prompten ska innehålla både tomteinstruktionen och barnets text.

---

<!-- _class: lead -->

# 🚨 Fällan: HTTP 200 men ändå fel

AI-tjänsten vi använder i inlämningen kan svara **HTTP 200** (alltså "allt gick bra") men med texten `status: FAILURE` i svaret.

Din kod tror att allt är lugnt. Barnet får ett felmeddelande som julklapp. 🎁💥

Det här är **precis** den sortens fel som mockar är bra på att fånga.

---

## Testa felsvaret

Vår tjänst kastar `ChatFailedException` om svaret börjar med `FAILURE`.

```csharp
[Fact]
public async Task ReplyAsync_ThrowsWhenClientAnswersFailure()
{
    var client = Substitute.For<IChatClient>();
    client.AskAsync(Arg.Any<string>()).Returns("FAILURE: model overloaded");
    var service = new SantaChatService(client);

    await Assert.ThrowsAsync<ChatFailedException>(
        () => service.ReplyAsync("Hej Tomten!"));
}
```

Försök få **riktiga** AI:n att svara FAILURE på beställning. Det går inte. Med en mock gör du det på en rad.

---

## Och om klienten själv kastar?

Nätverket kan också falla. Då kastar klienten ett undantag:

```csharp
client.AskAsync(Arg.Any<string>())
      .Returns<string>(_ => throw new HttpRequestException("Ingen kontakt"));
```

Testet kan sedan kolla att tjänsten hanterar det på rätt sätt, till exempel låter felet gå vidare eller ger ett snällt svar.

```csharp
await Assert.ThrowsAsync<HttpRequestException>(
    () => service.ReplyAsync("Hej Tomten!"));
```

// Tänk på att lägga till Try Catch i riktiga tjänsten. Här testar vi *vad som händer*, inte hur vi snyggar till det.

---

## Fusklapp

| Jag vill... | Skriv |
|---|---|
| bygga en låtsasdel | `Substitute.For<IChatClient>()` |
| bestämma svaret | `.Returns("svar")` |
| vilken text som helst | `Arg.Any<string>()` |
| text med villkor | `Arg.Is<string>(p => p.Contains("x"))` |
| kolla att den anropades | `client.Received(1).AskAsync(...)` |
| kolla att den **inte** anropades | `client.DidNotReceive().AskAsync(...)` |
| få den att kasta | `.Returns<string>(_ => throw new ...)` |

---

## En vanlig missuppfattning

**"Om jag mockar allt blir mina tester bättre."**

Nej. Mocka det som är **utanför** din kod: nätverk, fil, databas, klocka.

Mocka du din **egen** logik testar du bara att mocken gör det du sa åt den. Då bevisar du ingenting.

Kladdkaks-regeln: byt ut **affären**, inte **receptet**.

---

## 🧠 Fundera själv

Du har en `IMailSender` med metoden `Send(string to, string text)`.

Vad skriver du för att kolla att ett mejl skickades **exakt en gång** till `tomten@norrpolen.se`?

Svar på nästa bild.

---

## Svar

```csharp
var sender = Substitute.For<IMailSender>();
var service = new OrderService(sender);

service.PlaceOrder("klapp");

sender.Received(1).Send("tomten@norrpolen.se", Arg.Any<string>());
```

Exakt värde för adressen, `Arg.Any` för texten, eftersom texten inte är poängen här.

---

<!-- Bildplatser som saknas (beställ med bildgen.py, --stil-forval intro):
     1. Nisse med en rolig låtsasmask som står bakom ett skynke (mocken)
     2. Tomte som öppnar ett paket med lappen "FAILURE" inuti (felsvaret)
-->
