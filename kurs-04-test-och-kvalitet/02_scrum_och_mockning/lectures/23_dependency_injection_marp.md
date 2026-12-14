---
marp: true
theme: nion-dark
paginate: true
footer: "© 2025–2026 Nion Education. Får inte användas av andra skolor utan tillstånd."
---

<!-- _class: title -->

# 💉 Dependency Injection

Så att man *kan* byta ut delarna

Marcus Ackre Medina · YRGO · CLO26

![w:520](images/scrumtavla_nissar.png)

---

## Där vi är

Vi har ett interface och en mock:

```csharp
var client = Substitute.For<IChatClient>();
var service = new SantaChatService(client);
```

Hörde du det? `new SantaChatService(client)`. Vi **gav** tjänsten sin AI-klient. Vi lät den inte skapa den själv.

Det har ett namn: **Dependency Injection**, förkortat DI.

---

## Svensk översättning

**Dependency** = något klassen behöver för att göra sitt jobb. Här: en `IChatClient`.

**Injection** = vi **stoppar in** det utifrån.

*"Klassen får det den behöver av någon annan, i stället för att skaffa det själv."*

Mer än så är det inte. Ordet låter större än själva idén.

---

## Liknelsen: nissen och verktygslådan

**Utan DI:** nissen går till skogen, fäller ett träd och gör sin egen hammare. Varje gång.

**Med DI:** nissen får en hammare i handen när arbetsdagen börjar.

Vilken hammare? Det bestämmer **verkstadschefen**. Nissen bryr sig inte, bara hammaren slår.

Och på träningsdagen får nissen en **gummihammare**. Samma nisse, annan hammare.

---

## Före: klassen skaffar själv

```csharp
public class SantaChatService
{
    private readonly HttpAiClient _client = new HttpAiClient();   // 😬

    public async Task<string> ReplyAsync(string userText) { ... }
}
```

- Klassen **bestämmer** vilken klient den använder
- Du kan inte byta ut den i ett test
- Klassen är **fastlimmad** vid en konkret klass

---

## Efter: klassen får den utifrån

```csharp
public class SantaChatService(IChatClient client)
{
    public async Task<string> ReplyAsync(string userText) { ... }
}
```

- Klassen vet bara om **interfacet**
- Den som skapar tjänsten **bestämmer** vilken klient som används
- Det kallas **konstruktorinjektion**: delen kommer in via konstruktorn

Det här är det vanligaste och enklaste sättet. Börja alltid där.

---

## Men vem skapar den riktiga då?

Någon **måste** till slut skriva `new` på den riktiga klienten. Frågan är *var*.

Svaret: **på ett enda ställe, längst ut**, där programmet startar. Det kallas **composition root**.

```csharp
// Program.cs
var client = new OpenRouterChatClient(apiKey);      // den riktiga
var service = new SantaChatService(client);

// Tänk på att lägga till Try Catch
var answer = await service.ReplyAsync("Hej Tomten!");
Console.WriteLine(answer);
```

I produktion: `OpenRouterChatClient`. I testet: `Substitute.For<IChatClient>()`. **Samma tjänst.**

---

## Så ser kedjan ut

```text
Program.cs (composition root)
   skapar OpenRouterChatClient
   skapar SantaChatService(client)

Testet
   skapar låtsas-IChatClient
   skapar SantaChatService(låtsasklient)
```

Alla `new` ligger i **utkanten**. Mitt inne i koden finns bara interface.

---

## 🚫 Ingen DI-container än

Du kommer se ord som `AddScoped`, `AddSingleton`, `IServiceCollection`. Det är en **DI-container**, ett verktyg som skriver `new`-raderna åt dig i stora program.

Idag behöver du den **inte**. Skriv `new` för hand i `Program.cs`. Vill du ha containern senare går det lätt, för du har redan gjort jobbet: konstruktorn tar interface.

Först förstå idén. Sedan verktyget.

---

## 💡 DI är inte målet

**Målet är testbarhet.**

DI är bara *sättet* att nå dit. Om du frågar dig "ska jag använda DI här?", fråga hellre:

> "Kan jag byta ut den här delen i ett test?"

Svarar du nej: stoppa in den utifrån. Svarar du ja: du är klar.

Inte allt behöver injiceras. `string.Format` och `Math.Max` behöver du ingen mock för.

---

## Tumregel: vad ska in utifrån?

| Ska injiceras | Behöver inte |
|---|---|
| Nätverk, AI, API | Matematik och `Math.Max` |
| Filer och databas | Strängar och listor |
| Klockan (`DateTime.Now`) | Dina rena hjälpmetoder |
| Slump (`Random`) | Enkla datastrukturer |
| Mejl, SMS | |

Allt som pratar med **världen utanför** eller ger **olika svar varje gång**.

---

## 🧠 Fundera själv

```csharp
public class GreetingService
{
    public string Greet()
    {
        if (DateTime.Now.Month == 12) return "God jul!";
        return "Hej!";
    }
}
```

Hur testar du att den svarar `God jul!` i december, **om det är juni**?

Svar på nästa bild.

---

## Svar

Du kan inte, för klockan är fastlimmad. Lös det med ett interface:

```csharp
public interface IClock { DateTime Now { get; } }

public class GreetingService(IClock clock)
{
    public string Greet() =>
        clock.Now.Month == 12 ? "God jul!" : "Hej!";
}
```

I testet: `clock.Now.Returns(new DateTime(2026, 12, 24))`. Nu är det **alltid** jul.

Samma knep, ny del. 🎄

---

<!-- Bildplatser som saknas (beställ med bildgen.py, --stil-forval intro):
     1. Nisse som får en hammare i handen av en verkstadschef (DI-liknelsen)
     2. Samma nisse med en gummihammare på träningsdagen
-->
