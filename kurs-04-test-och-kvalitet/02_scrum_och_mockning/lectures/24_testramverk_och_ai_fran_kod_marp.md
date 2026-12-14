---
marp: true
theme: nion-dark
paginate: true
footer: "© 2025–2026 Nion Education. Får inte användas av andra skolor utan tillstånd."
---

<!-- _class: title -->

# 🧰 Testramverken och AI från kod

xUnit, NUnit, MSTest och hur man pratar med en AI utan att skriva nyckeln i koden

Marcus Ackre Medina · YRGO · CLO26

![w:520](images/tomte_product_owner.png)

---

## Två saker idag

1. 🧰 **Verktygslådan:** vilka testramverk finns, och vilket använder vi?
2. 🤖 **AI från kod:** hur ser det riktiga anropet ut, och var gömmer vi nyckeln?

Båda hör ihop med inlämningen.

---

## Tre ramverk, samma idé

Alla tre kör dina tester. De gör **samma sak** men med lite olika ord.

| Jag vill... | xUnit | NUnit | MSTest |
|---|---|---|---|
| markera ett test | `[Fact]` | `[Test]` | `[TestMethod]` |
| samma test, flera värden | `[Theory]` + `[InlineData]` | `[TestCase]` | `[DataRow]` |
| jämföra | `Assert.Equal(a, b)` | `Assert.That(a, Is.EqualTo(b))` | `Assert.AreEqual(a, b)` |
| klass med tester | ingen markering | `[TestFixture]` | `[TestClass]` |
| städa före varje test | konstruktorn | `[SetUp]` | `[TestInitialize]` |

---

## Så kan du läsa tre olika test

```csharp
// xUnit
[Fact]
public void Add_TwoPlusTwo_IsFour() => Assert.Equal(4, Calc.Add(2, 2));

// NUnit
[Test]
public void Add_TwoPlusTwo_IsFour() => Assert.That(Calc.Add(2, 2), Is.EqualTo(4));

// MSTest
[TestMethod]
public void Add_TwoPlusTwo_IsFour() => Assert.AreEqual(4, Calc.Add(2, 2));
```

Lär du dig ett, kan du läsa alla. Första dagen på jobbet kan du hamna i vilket som helst.

---

## Vilket använder vi?

**xUnit.**

- Det som **.NET:s egna** mallar skapar (`dotnet new xunit`)
- Nytt test-objekt för **varje** test: tester påverkar inte varandra
- Mest använt i nya .NET-projekt
- Fungerar på alla IDE: Visual Studio, Rider, VS Code

Du kommer möta de andra två på företag med äldre kod. Då vet du redan vad du letar efter.

---

## Och NSubstitute då?

Det är **inget** testramverk. Det är ett **mock-bibliotek**.

| Typ | Vad det gör | Exempel |
|---|---|---|
| **Testramverk** | kör testerna, ger `Assert` | xUnit, NUnit, MSTest |
| **Mock-bibliotek** | bygger låtsasdelar | NSubstitute, Moq, FakeItEasy |

Du använder **ett av varje** ihop: xUnit + NSubstitute.

Moq är större på internet men har haft en stökig historia. NSubstitute har enklare syntax, och det är därför vi väljer den.

---

<!-- _class: lead -->

# 🤖 Nu: prata med en AI

Hittills har vi mockat den. Hur ser **den riktiga** ut?

Den lever bakom samma interface:

```csharp
public interface IChatClient
{
    Task<string> AskAsync(string prompt);
}
```

Ingen annan kod vet om att den pratar med internet.

---

## Den riktiga klienten

```csharp
namespace SantaChat;

public class OpenRouterChatClient(HttpClient http, string apiKey) : IChatClient
{
    public async Task<string> AskAsync(string prompt)
    {
        // Tänk på att lägga till Try Catch
        var body = JsonSerializer.Serialize(new
        {
            model = "openai/gpt-4o-mini",
            messages = new[] { new { role = "user", content = prompt } }
        });

        var request = new HttpRequestMessage(HttpMethod.Post,
            "https://openrouter.ai/api/v1/chat/completions")
        {
            Content = new StringContent(body, Encoding.UTF8, "application/json")
        };
        request.Headers.Authorization = new("Bearer", apiKey);

        var response = await http.SendAsync(request);
        var json = await response.Content.ReadAsStringAsync();
        // Tänk på att lägga till Try Catch (JSON kan vara fel)
        using var doc = JsonDocument.Parse(json);
        return doc.RootElement.GetProperty("choices")[0]
                  .GetProperty("message").GetProperty("content").GetString() ?? "";
    }
}
```

Det är **den enda** klassen som ringer. Allt annat är interface.

---

## Ollama: samma sak, lokalt

Vill du slippa betala och inte skicka något ut från datorn? **Ollama** kör en AI på din egen maskin.

Samma interface, en ny klass:

```csharp
public class OllamaChatClient(HttpClient http) : IChatClient
{
    public async Task<string> AskAsync(string prompt)
    {
        // Tänk på att lägga till Try Catch
        // POST till http://localhost:11434/api/generate
        // ...
    }
}
```

Tjänsten `SantaChatService` ändras **inte** en enda rad. Det är hela poängen med interfacet.

---

## 🔑 Nyckeln hör inte hemma i koden

```csharp
var client = new OpenRouterChatClient(http, "sk-or-v1-abc123...");   // 🚫 ALDRIG
```

Läggs nyckeln i koden hamnar den i **Git**. Bots söker på GitHub efter nycklar dygnet runt. Din nyckel är stulen inom minuter, och **du** betalar.

Det är samma sak som att skriva sin PIN-kod på kortet.

---

## Två sätt att hålla nyckeln utanför

**1. Miljövariabel** (bra, fungerar överallt):

```csharp
var apiKey = Environment.GetEnvironmentVariable("OPENROUTER_API_KEY")
    ?? throw new InvalidOperationException("Sätt OPENROUTER_API_KEY först.");
```

**2. User secrets** (bra när du utvecklar, ligger utanför projektmappen):

```bash
dotnet user-secrets init
dotnet user-secrets set "OpenRouter:ApiKey" "din-nyckel-här"
```

Och lägg alltid `.env` i `.gitignore` om du använder en sådan fil.

Visa **aldrig** innehållet i `.env` för någon, inte heller i en skärmdelning.

---

## 🧪 Och testerna?

Testerna ringer **aldrig** den riktiga klienten.

- Inga nycklar behövs för att köra testerna
- Alla i gruppen kan köra dem, även utan konto
- CI-bygget i GitHub Actions kan köra dem utan hemligheter
- Testerna är snabba, gratis och stabila

Den riktiga klienten provar du för hand, **en gång**, med nyckeln i en miljövariabel. Resten är mocks.

---

## Kedjan, hela vägen

```text
Program.cs
   läser nyckeln från miljövariabel
   skapar OpenRouterChatClient(http, apiKey)
   skapar SantaChatService(client)

Testet
   Substitute.For<IChatClient>()
   skapar SantaChatService(låtsasklient)
```

Samma tjänst, två vägar in. Det är det vi byggt idag. 🎉

---

## 🧠 Fundera själv

1. Vilket testramverk använder vi, och vilket attribut markerar ett test?
2. Är NSubstitute ett testramverk? Varför, eller varför inte?
3. Var får nyckeln **aldrig** stå?
4. Varför ringer testerna aldrig den riktiga AI:n?

Svar: xUnit, `[Fact]`. Nej, det är ett mock-bibliotek. Aldrig i koden eller i Git. För att de ska vara snabba, gratis och stabila.

---

<!-- Bildplatser som saknas (beställ med bildgen.py, --stil-forval intro):
     1. Tre nissar med var sin verktygslåda märkt med en bokstav (x, N, MS) utan text (ramverken)
     2. Tomte som låser in en nyckel i ett kassaskåp (nyckelhantering)
     3. Nisse som viskar i en tratt som leder till ett moln (AI i molnet)
-->
