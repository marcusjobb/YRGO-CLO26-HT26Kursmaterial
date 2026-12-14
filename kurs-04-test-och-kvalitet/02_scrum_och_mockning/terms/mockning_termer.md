# Programmeringstermer: Interface, mockning och DI

> Läs igenom en gång. Du behöver inte kunna något utantill, men orden ska kännas igen när de dyker upp på lektionen, i övningarna och på tentan. 🎅

---

## Interface · Gränssnitt

Ett **kontrakt** som säger *vad* en klass ska kunna göra, utan att säga *hur*. Alla klasser som skriver under kontraktet måste kunna det som står i det.

```csharp
public interface IChatClient
{
    Task<string> AskAsync(string prompt);
}
```

*Tänk på det som ett eluttag: väggen bryr sig inte om du sätter i en lampa eller en kaffebryggare, bara att kontakten passar.*

## Beroende · Dependency

Något en klass behöver för att kunna göra sitt jobb. `SantaChatService` behöver en `IChatClient`. Då är `IChatClient` ett beroende.

## Dependency Injection · DI

**Beroendeinjektion.** Att ta emot det du behöver utifrån (oftast i konstruktorn) i stället för att bygga det själv med `new`. Det gör att du kan byta ut beroendet, till exempel mot en låtsas-version i ett test.

## Konstruktorinjektion · Constructor injection

DI där beroendet kommer in via konstruktorn.

```csharp
public class SantaChatService(IChatClient client) { ... }
```

## Composition root

Den **enda platsen** där du sätter ihop programmet och skriver `new` på de riktiga klasserna. Oftast `Program.cs`. Resten av koden pratar bara med interface.

## DI-container

Ett verktyg som bygger ihop beroendena åt dig, till exempel i ASP.NET (`builder.Services.AddScoped<IChatClient, RealChatClient>()`). Principen är samma som att göra det för hand i composition root.

## Testbarhet · Testability

Hur lätt det är att testa en bit kod för sig. Kod som bygger sina egna beroenden med `new` är svår att testa. Kod som tar emot dem är lätt.

---

## Test double

Samlingsnamn för **allt låtsas** som du använder i ett test i stället för det riktiga: fake, stub, mock och spy. De används ofta om varandra i vardagen.

## Fake

En enkel, **fungerande** låtsasversion som du skriver själv. Den gör det minsta som behövs. `FakeChatClient` i övningen är en fake.

## Stub

Ett låtsas-objekt som svarar med **färdiga svar**, så att testet kan gå vidare. Du säger vad det ska svara, du bryr dig inte om hur ofta det anropas.

```csharp
client.AskAsync(Arg.Any<string>()).Returns("Ho ho ho!");
```

## Mock

Ett låtsas-objekt där du **kollar att det blev anropat**, och hur. Poängen är anropet, inte svaret.

```csharp
await client.Received(1).AskAsync(Arg.Any<string>());
```

## Spy

Ett objekt som **skriver upp** vad det fått, så att du kan titta efteråt. `LastPrompt` i vår handskrivna fake gör den jobbet.

## Mocka · Att mocka

I vardagsprat: att byta ut ett riktigt beroende mot en test double. Folk säger "mocka" om fake, stub och mock allihop, och det är okej.

## SUT · System Under Test

Det du testar just nu. I våra tester är `SantaChatService` SUT:en, och `IChatClient` är det vi låtsas.

---

## NSubstitute

Ett bibliotek som bygger låtsas-objekt åt dig. Installeras med `dotnet add package NSubstitute`. Vi använder det i kursen.

## Moq

Ett annat vanligt mock-bibliotek. Gör samma jobb med annan syntax (`new Mock<T>()` och `.Setup(...)`).

## Substitute.For&lt;T&gt;()

Skapar ett låtsas-objekt av interfacet `T`.

```csharp
var client = Substitute.For<IChatClient>();
```

## Returns

Säger vad ett låtsas-objekts metod ska svara.

```csharp
client.AskAsync(Arg.Any<string>()).Returns("Ho ho ho!");
```

## Throws · ThrowsAsync

Får ett låtsas-objekt att **kasta ett fel** när metoden anropas. Du framkallar fel på beställning. Kräver `using NSubstitute.ExceptionExtensions;`.

```csharp
client.AskAsync(Arg.Any<string>()).ThrowsAsync(new HttpRequestException("nätet är nere"));
```

## Arg.Any&lt;T&gt;()

"Vilket värde av typen `T` som helst." Används när just värdet inte är poängen med testet.

## Arg.Is&lt;T&gt;(villkor)

"Ett värde av typen `T` som uppfyller villkoret." Används när du vill matcha på en del av värdet, till exempel `Arg.Is<string>(p => p.Contains("renar"))`.

## Received

Kollar att en metod **anropades**, och hur många gånger. `Received(1)` är "exakt en gång". Utan siffra betyder det "minst en gång".

## DidNotReceive

Kollar att en metod **aldrig** anropades.

```csharp
store.DidNotReceive().Save(Arg.Any<string>(), Arg.Any<string>());
```

---

## Bonus: orden i chatboxen

### HTTP 200

Statuskoden som betyder "OK, det gick bra". Men en tjänst kan ändå skicka fel i själva texten, till exempel `FAILURE: slut på krediter`. Därför kollar vi innehållet också, inte bara statuskoden.

### ChatFailedException

Vårt eget fel som kastas när AI-tjänsten svarar med `FAILURE`. Ett eget felslag gör att den som anropar kan fånga *just det felet*.

```csharp
public class ChatFailedException(string message) : Exception(message);
```

### Assert.ThrowsAsync&lt;T&gt;

Kollar att en `async`-metod kastar felet `T`. Du skickar in anropet som en lambda, och får tillbaka felet så att du kan titta på meddelandet.

```csharp
var ex = await Assert.ThrowsAsync<ChatFailedException>(() => service.ReplyAsync("Hej!"));
```

### Prompt

Texten du skickar till en AI för att tala om vad den ska göra. I Tomtens chatbox börjar den med "Du är Tomten, svara snällt på svenska".

### AAA · Arrange, Act, Assert

Testets tre steg: förbered, gör, kontrollera. Gäller också för tester med mockar.

---

## Tentan

Du ska kunna **förklara med egna ord**:

- varför man använder interface för att göra kod testbar
- vad Dependency Injection är, och vad konstruktorinjektion betyder
- skillnaden mellan fake, stub och mock (i stora drag)
- varför man mockar nätverk, databas och klocka men inte vanliga små klasser
- vad `Returns` och `Received` gör i NSubstitute

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
