# 🎭 Mocka chatten med NSubstitute

Förra övningen skrev du ett låtsas-postbud för hand. Det fungerade, men tänk dig 30 interface i ett riktigt projekt: 30 fake-klasser att underhålla. Nej tack.

Här låter du **NSubstitute** bygga låtsas-postbudet åt dig, på en enda rad.

> 🟢 **Nivå:** grön. Du behöver ha gjort `tomtens_postbud_interface.md` (samma projekt, samma startkod). Du behöver också ha läst steg 6 i `interface_mockning_och_di.md`.

---

## Förberedelser

Du fortsätter i projektet från förra övningen (`SantaChat` och `SantaChat.Tests`). Lägg till NSubstitute i **testprojektet**:

```bash
dotnet add SantaChat.Tests package NSubstitute
```

Skapa en ny testfil, `SantaChatServiceNSubstituteTests.cs`, med de här raderna överst:

```csharp
using NSubstitute;
using SantaChat;
```

Behöver du hjälp med själva paketet? Det finns på nuget.org under namnet `NSubstitute`.

---

## 🟢 Varv 1: Ett postbud på en rad

*Samma test som förra övningens Varv 2, men utan `FakeChatClient`.*

Skriv `ReplyAsync_NormalAnswer_ReturnsTheAnswer` igen, så här:

```csharp
[Fact]
public async Task ReplyAsync_NormalAnswer_ReturnsTheAnswer()
{
    // Arrange
    var client = Substitute.For<IChatClient>();
    // Din rad här: säg att AskAsync med vilken text som helst ska svara "God jul, vännen!"
    var service = new SantaChatService(client);

    // Act
    string result = await service.ReplyAsync("Hej Tomten!");

    // Assert
    Assert.Equal("God jul, vännen!", result);
}
```

Raden du ska skriva börjar med `client.AskAsync(Arg.Any<string>())` och slutar med `.Returns(...)`.

**Förutsäg:** om du glömmer raden helt, blir testet rött eller grönt? (Rött. En ny låtsas-klient svarar med en tom sträng om du inte sagt något annat. Prova gärna!)

<details>
<summary>Lösningsförslag</summary>

```csharp
client.AskAsync(Arg.Any<string>()).Returns("God jul, vännen!");
```

`Arg.Any<string>()` betyder "vilken text som helst". `Returns` betyder "svara med det här". Det räcker för en `Task<string>`, NSubstitute packar in svaret i en `Task` åt dig.

</details>

---

## 🟢 Varv 2: Olika svar på olika frågor

*Tomten vill att hans låtsas-postbud ska svara olika beroende på vad barnet skrev.*

Du kan bestämma svaret för **en viss text** genom att skriva texten i stället för `Arg.Any`:

```csharp
client.AskAsync("Hej").Returns("Hej själv");
```

Men obs: tjänsten skickar inte bara `"Hej"`, den skickar hela prompten (`"Du är Tomten, svara snällt på svenska.\nHej"`). Då räcker inte en exakt text. Använd `Arg.Is` med ett villkor:

```csharp
client.AskAsync(Arg.Is<string>(p => p.Contains("renar"))).Returns("Renarna mår bra!");
client.AskAsync(Arg.Is<string>(p => p.Contains("paket"))).Returns("Paketen är på väg!");
```

Skriv två tester: ett som frågar efter `"hur mår renarna?"` och väntar sig `"Renarna mår bra!"`, och ett som frågar efter `"var är paketen?"` och väntar sig `"Paketen är på väg!"`.

**Förutsäg:** vad tror du händer om du frågar `"hej"` och inget villkor matchar? (Svaret blir en tom sträng.)

<details>
<summary>Lösningsförslag</summary>

```csharp
[Fact]
public async Task ReplyAsync_AskAboutReindeer_ReturnsReindeerAnswer()
{
    // Arrange
    var client = Substitute.For<IChatClient>();
    client.AskAsync(Arg.Is<string>(p => p.Contains("renar"))).Returns("Renarna mår bra!");
    client.AskAsync(Arg.Is<string>(p => p.Contains("paket"))).Returns("Paketen är på väg!");
    var service = new SantaChatService(client);

    // Act
    string result = await service.ReplyAsync("hur mår renarna?");

    // Assert
    Assert.Equal("Renarna mår bra!", result);
}

[Fact]
public async Task ReplyAsync_AskAboutPackages_ReturnsPackageAnswer()
{
    // Arrange
    var client = Substitute.For<IChatClient>();
    client.AskAsync(Arg.Is<string>(p => p.Contains("renar"))).Returns("Renarna mår bra!");
    client.AskAsync(Arg.Is<string>(p => p.Contains("paket"))).Returns("Paketen är på väg!");
    var service = new SantaChatService(client);

    // Act
    string result = await service.ReplyAsync("var är paketen?");

    // Assert
    Assert.Equal("Paketen är på väg!", result);
}
```

Raderna som sätter upp klienten är lika i båda testerna. Det är okej i ett litet test. I ett större kan du flytta dem till en hjälpmetod `CreateService()`.

</details>

---

## 🟢 Varv 3: Blev postbudet anropat?

*Nu kollar vi att Tomten faktiskt skickade iväg brevet, precis en gång.*

Skriv `ReplyAsync_AnyText_CallsClientExactlyOnce`:

```csharp
await client.Received(1).AskAsync(Arg.Any<string>());
```

`Received(1)` betyder "anropad exakt en gång". Det är det som gör det till en **mock**: du kollar *att* något hände, inte bara vad som kom ut.

Gör också ett andra test, `ReplyAsync_AnyText_SendsTomtePrompt`, där du kollar att prompten innehåller `"Du är Tomten"`:

```csharp
await client.Received(1).AskAsync(Arg.Is<string>(p => p.Contains("Du är Tomten")));
```

**Förutsäg:** ändra `Received(1)` till `Received(2)` och kör. Rött eller grönt? (Rött, och felmeddelandet visar hur många anrop som faktiskt skedde. Läs det, det är vänligt.)

<details>
<summary>Lösningsförslag</summary>

```csharp
[Fact]
public async Task ReplyAsync_AnyText_CallsClientExactlyOnce()
{
    // Arrange
    var client = Substitute.For<IChatClient>();
    client.AskAsync(Arg.Any<string>()).Returns("Ho ho ho!");
    var service = new SantaChatService(client);

    // Act
    await service.ReplyAsync("Hej Tomten!");

    // Assert
    await client.Received(1).AskAsync(Arg.Any<string>());
}

[Fact]
public async Task ReplyAsync_AnyText_SendsTomtePrompt()
{
    // Arrange
    var client = Substitute.For<IChatClient>();
    client.AskAsync(Arg.Any<string>()).Returns("Ho ho ho!");
    var service = new SantaChatService(client);

    // Act
    await service.ReplyAsync("Hej Tomten!");

    // Assert
    await client.Received(1).AskAsync(Arg.Is<string>(p => p.Contains("Du är Tomten")));
}
```

</details>

---

## 🟢 Varv 4: Jämför med din handskrivna fake

Titta på `FakeChatClient` från förra övningen och på dina nya tester. Svara kort:

1. Vad blev **kortare** med NSubstitute?
2. Finns det något som var **enklare** med den handskrivna faken?

<details>
<summary>Lösningsförslag</summary>

1. Du slipper skriva och underhålla en egen klass per interface. En rad ersätter en hel fil.
2. Ibland, ja. En fake som ska bete sig lite smart (till exempel hålla en riktig lista, som en liten minnesdatabas) är lättare att skriva som vanlig klass. Det är därför proffs blandar: NSubstitute för det mesta, en handskriven fake när logiken blir lite större.

Svarade du något helt annat? Det kan också vara rätt. Tänk högt och motivera.

</details>

---

## 🟡 Extra: Vad händer om du glömmer `Arg.Any`?

Det här är **extra**, inte ett krav. Prova att skriva `client.AskAsync("Hej").Returns("Ho ho ho!");` och anropa `service.ReplyAsync("Hej")`.

Blir testet grönt? Varför eller varför inte? Fundera först, kör sedan.

<details>
<summary>Lösningsförslag</summary>

Testet blir rött, eller svaret blir tomt. Tjänsten skickar `"Du är Tomten, svara snällt på svenska.\nHej"`, inte bara `"Hej"`. NSubstitute svarar bara på *exakt* den text du angett, och prompten är en annan text. Då får du en tom sträng tillbaka i stället för `"Ho ho ho!"`.

Lärdomen: ett test som matchar för snävt är spröttigt. Använd `Arg.Any<string>()` när texten inte är poängen med testet, och `Arg.Is<string>(...)` när den är det.

</details>

---

## ✅ Det här har du gjort

- Skapat ett låtsas-objekt med `Substitute.For<T>()`.
- Styrt vad det svarar med `Returns` och `Arg.Any`/`Arg.Is`.
- Kollat att det blev anropat med `Received`.

Nästa övning: `testa_felsvaret.md`. Då låter vi chatten gå sönder med flit. 😈

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
