# 😈 Testa felsvaret: låt chatten gå sönder med flit

Nu kommer det bästa med mockning. Du kan **framkalla fel på beställning**.

Tomtens AI-tjänst har ett lömskt beteende: ibland svarar den med `HTTP 200` (det betyder "allt gick bra!"), men texten i svaret börjar med `FAILURE`. Det är som ett paket som är inslaget i fint papper och innehåller en bit kol. Tomten måste öppna paketet och märka det.

I verkligheten kan du inte be en riktig AI-tjänst att misslyckas precis när du vill. Med en låtsas-klient tar det en rad.

> 🟢 **Nivå:** grön, med en 🟡 i slutet. Du behöver ha gjort `mocka_chatten_nsubstitute.md` (samma projekt, samma startkod). Varv 4 är **extra**.

---

## Förberedelser

Samma projekt som förra övningen. Skapa `SantaChatServiceErrorTests.cs` i testprojektet, med de här raderna överst:

```csharp
using NSubstitute;
using NSubstitute.ExceptionExtensions;
using SantaChat;
```

Raden `NSubstitute.ExceptionExtensions` behövs först i Varv 3.

Kolla gärna igen hur `SantaChatService` ser ut. Den här raden är den intressanta:

```csharp
if (answer.StartsWith("FAILURE"))
    throw new ChatFailedException(answer);
```

---

## 🟢 Varv 1: Kastar tjänsten fel när svaret är FAILURE?

*AI:n svarar `"FAILURE: slut på krediter"`. Tomten ska inte skicka det vidare till barnet som om det vore ett vanligt svar.*

Skriv `ReplyAsync_FailureAnswer_ThrowsChatFailedException`:

1. **Arrange:** `Substitute.For<IChatClient>()`, och låt `AskAsync(Arg.Any<string>())` returnera `"FAILURE: slut på krediter"`.
2. **Act + Assert:** när du förväntar dig att något kastas kan du inte först anropa och sedan kolla. Använd i stället `Assert.ThrowsAsync`:

```csharp
await Assert.ThrowsAsync<ChatFailedException>(() => service.ReplyAsync("Hej!"));
```

Det betyder: "anropa metoden, och *jag förväntar mig* att just `ChatFailedException` kastas".

**Förutsäg:** rött eller grönt? Varför? (Grönt, koden är redan skriven. Gör testet rött genom att byta `ChatFailedException` mot `ArgumentException` i testet, kör, och se felmeddelandet. Ändra tillbaka.)

<details>
<summary>Lösningsförslag</summary>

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

</details>

---

## 🟢 Varv 2: Vad står det i felet?

*Ett fel utan förklaring hjälper ingen. Tomten vill att meddelandet ska visa vad tjänsten sa.*

`Assert.ThrowsAsync` ger dig tillbaka felet som kastades. Då kan du kolla vad som står i det:

```csharp
var ex = await Assert.ThrowsAsync<ChatFailedException>(() => service.ReplyAsync("Hej!"));
Assert.Contains("slut på krediter", ex.Message);
```

Skriv `ReplyAsync_FailureAnswer_ErrorMessageContainsReason`. Använd samma uppsättning som i Varv 1.

<details>
<summary>Lösningsförslag</summary>

```csharp
[Fact]
public async Task ReplyAsync_FailureAnswer_ErrorMessageContainsReason()
{
    // Arrange
    var client = Substitute.For<IChatClient>();
    client.AskAsync(Arg.Any<string>()).Returns("FAILURE: slut på krediter");
    var service = new SantaChatService(client);

    // Act
    var ex = await Assert.ThrowsAsync<ChatFailedException>(() => service.ReplyAsync("Hej!"));

    // Assert
    Assert.Contains("slut på krediter", ex.Message);
}
```

</details>

---

## 🟢 Varv 3: Och när svaret är helt okej?

*Ett test som bara kollar felet kan ljuga. Om tjänsten **alltid** kastade fel skulle Varv 1 och 2 vara gröna ändå. Vi behöver ett test som visar att ett vanligt svar **inte** ger fel.*

Skriv `ReplyAsync_NormalAnswer_DoesNotThrow`:

- Klienten svarar `"Ho ho ho!"`.
- Anropa `ReplyAsync`.
- Kolla att resultatet är `"Ho ho ho!"`. Om metoden hade kastat hade testet redan blivit rött.

**Förutsäg:** vad händer om någon ändrar `StartsWith("FAILURE")` till `Contains("o")` i tjänsten? Vilket av dina tester blir rött? (Det här testet, för `"Ho ho ho!"` innehåller ett `o`.)

<details>
<summary>Lösningsförslag</summary>

```csharp
[Fact]
public async Task ReplyAsync_NormalAnswer_DoesNotThrow()
{
    // Arrange
    var client = Substitute.For<IChatClient>();
    client.AskAsync(Arg.Any<string>()).Returns("Ho ho ho!");
    var service = new SantaChatService(client);

    // Act
    string result = await service.ReplyAsync("Hej!");

    // Assert
    Assert.Equal("Ho ho ho!", result);
}
```

Tänk på paret: ett test som visar att fel **fångas**, och ett som visar att friska svar **släpps igenom**. Tillsammans fastnålar de beteendet från båda hållen.

</details>

---

## 🟡 Varv 4 (extra): Nätet ligger nere

Det här är **extra**, inte ett krav. Gör det när du känner dig nyfiken.

Nu går det fel på ett annat sätt: inget svar alls, bara ett fel från nätverket. I NSubstitute får du en klient att kasta ett fel med `ThrowsAsync`:

```csharp
client.AskAsync(Arg.Any<string>()).ThrowsAsync(new HttpRequestException("nätet är nere"));
```

Skriv `ReplyAsync_NetworkDown_ThrowsHttpRequestException`. Låt klienten kasta `HttpRequestException`, och kolla att felet **når fram** genom tjänsten (just nu fångar den inget):

```csharp
await Assert.ThrowsAsync<HttpRequestException>(() => service.ReplyAsync("Hej!"));
```

**Tankenöt (svara med egna ord):** vem borde fånga det här felet, tjänsten eller den som anropar den? Vad hade du valt i ett riktigt projekt, och varför?

<details>
<summary>Lösningsförslag</summary>

```csharp
[Fact]
public async Task ReplyAsync_NetworkDown_ThrowsHttpRequestException()
{
    // Arrange
    var client = Substitute.For<IChatClient>();
    client.AskAsync(Arg.Any<string>()).ThrowsAsync(new HttpRequestException("nätet är nere"));
    var service = new SantaChatService(client);

    // Act + Assert
    await Assert.ThrowsAsync<HttpRequestException>(() => service.ReplyAsync("Hej!"));
}
```

Tankenöten har ingen enda rätt lösning. Ett vanligt val är att låta tjänsten fånga nätverksfelet och kasta sitt egna `ChatFailedException(..., originalFelet)`, så att resten av programmet bara behöver känna till ett felslag. Då skulle testet ovan i stället förvänta sig `ChatFailedException`. Båda vägarna är okej, om du kan motivera din.

</details>

---

## ✅ Det här har du gjort

- Framkallat ett fel på beställning, utan att röra en riktig tjänst.
- Använt `Assert.ThrowsAsync` och läst felets meddelande.
- Skrivit ett *par* av tester: fel fångas, friskt svar släpps igenom.

Det här är precis vad du kommer behöva i **Inlämning 1**: testa chatboxens felhantering med en mock. 🎄

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
