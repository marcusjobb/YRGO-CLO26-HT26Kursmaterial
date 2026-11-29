# Repetitionsövning: Kafé Kanelbullen

**Efter övningen har du:** plockat fram allt från kursen en gång till: databaser, designmönster, UML, code smells, refaktorering och Kanban, i ett och samma lilla kafé.

**Hur ni jobbar:** i par. En skriver, en läser högt. Byt roller efter varje uppgift.
Uppgift 1–4 görs utan dator om ni vill. Uppgift 5 är kod.

---

## Kaféet

![Malte vid kassan](images/malte_kassa.png)

Kafé Kanelbullen har ett kassaprogram som ägaren Malte skrev en sen kväll. Det fungerar. Ingen vågar röra det.

```csharp
public class OrderService
{
    public void PlaceOrder(string item, int qty, string payment)
    {
        decimal price = 0;
        if (item == "kanelbulle") price = 32;
        else if (item == "kaffe") price = 28;
        else if (item == "chokladboll") price = 25;

        decimal t = price * qty;
        t = t * 1.12m;

        if (payment == "kort")
        {
            Console.WriteLine($"Drar {t:0.00} kr på kortet");
        }
        else if (payment == "swish")
        {
            Console.WriteLine($"Skickar Swish-förfrågan på {t:0.00} kr");
        }
        else if (payment == "kontant")
        {
            Console.WriteLine($"Ta emot {t:0.00} kr i kontanter");
        }

        Console.WriteLine("Köket: ny beställning");
        Console.WriteLine("Kassan: kvitto skrivs ut");
        Console.WriteLine("Appen: din beställning är mottagen");
    }
}
```

`Program.cs`:

```csharp
var service = new OrderService();
service.PlaceOrder("kanelbulle", 2, "swish");
```

**Output:**
```
Skickar Swish-förfrågan på 71,68 kr
Köket: ny beställning
Kassan: kvitto skrivs ut
Appen: din beställning är mottagen
```

Står det `71.68` hos dig har datorn engelska inställningar. Det gör ingenting.

Så här ser klassdiagrammet ut i dag. En enda ruta som gör allt:

```mermaid
classDiagram
    class OrderService {
        +PlaceOrder(string item, int qty, string payment) void
    }
```

---

## 🟢 Uppgift 1: snabbfrågor

Svara kort, en mening räcker.

1. Kaféet vill spara beställningarna så att de finns kvar när datorn startas om. Räcker en minnesdatabas?
2. Kaféet har bara en dator och inget nätverk i källaren. Vilken sorts databas passar då: fil, minne eller server?
3. Malte öppnar tio kaféer till som ska se samma försäljning. Vilken sorts databas nu?
4. Vad gör EF Core åt dig som du annars hade fått skriva själv i SQL?
5. Vad är skillnaden mellan en `abstract class` och ett `interface`, med en mening?
6. Malte byter namn på `t` till `total`. Är det refaktorering? Varför?
7. Vad betyder DRY, och var i koden ovan skulle det kunna brytas om kaféet får en webbshop?
8. Vilket regexmönster matchar ett pris som `32` eller `128`, alltså bara siffror?

<details markdown="1">
<summary>Lösningsförslag</summary>

1. Nej. En minnesdatabas töms när programmet stängs.
2. En fildatabas, till exempel SQLite. Hela databasen är en fil på datorn.
3. En databasserver, till exempel SQL Server eller MySQL. Alla kaféer kopplar upp sig mot samma server.
4. Den översätter mellan objekt och tabeller (en ORM). Du skriver `context.Orders.Add(order)` i stället för en `INSERT`.
5. En abstract class kan ha färdig kod och fält som ärvs. Ett interface är ett löfte om vilka metoder som finns, och en klass kan lova flera.
6. Ja. Koden gör exakt samma sak, men den blir lättare att läsa.
7. Don't Repeat Yourself: varje kunskap på ett ställe. Om webbshoppen får en egen kopia av priserna eller momsen finns samma regel på två ställen.
8. `^\d+$`

Har ni formulerat er annorlunda men menar samma sak är det helt rätt.

</details>

---

## 🟢 Uppgift 2: Kanban i köket

Kaféets Kanban-tavla har kolumnerna **Backlog**, **Working** (WIP-gräns 2), **Test** och **Done**.

Korten: "Baka kanelbullar", "Brygg kaffe", "Diska", "Beställ mjölk", "Torka borden".

1. "Baka" och "Brygg" ligger i Working. Någon vill dra in "Diska" också. Vad säger tavlan?
2. "Brygg kaffe" blir klart. Vad händer nu?
3. Korten blir liggande i Working hela förmiddagen. Vad kallas det, och vad gör teamet?

<details markdown="1">
<summary>Lösningsförslag</summary>

1. Nej. WIP-gränsen är 2 och Working är full.
2. Kortet flyttas till Test, och sedan till Done när någon har smakat. Nu finns det plats, och någon drar nästa kort från Backlog.
3. En flaskhals. Teamet hjälps åt att få klart det som redan är påbörjat, i stället för att starta nytt.

</details>

---

## 🟡 Uppgift 3: kodgranskning

Ni är granskare. Läs `OrderService` högt för varandra.

1. Hitta minst **fyra** code smells. Skriv vad det är och vad som kan hända om det får vara kvar.
2. Vilket designmönster skulle hjälpa för **betalningen**?
3. Vilket designmönster skulle hjälpa för de tre raderna som **meddelar** kök, kassa och app?
4. Vad händer om någon beställer `"kanelbule"` (felstavat)?

<details markdown="1">
<summary>Lösningsförslag</summary>

1. Till exempel:
   - **Lång metod:** `PlaceOrder` räknar pris, tar betalt och meddelar. Tre jobb i en metod.
   - **Magiskt tal:** `1.12m` säger inte att det är moms. Ändras momsen måste någon hitta talet.
   - **Dåligt namn:** `t` och `qty`. Ett namn som `total` förklarar sig självt.
   - **Lång `if`/`else if`:** varje nytt betalsätt eller ny vara betyder att metoden öppnas igen.
   - **Priser i koden:** en ny vara kräver en ny version av programmet.
2. **Strategy.** Samma uppgift (betala) kan göras på flera sätt.
3. **Observer.** Flera vill veta att något har hänt, och de anmäler sig själva.
4. Priset blir `0`, och kunden får sina kanelbullar gratis. Ingen varning. Ett felstavat betalsätt är ännu värre: kunden får varken betala eller ett felmeddelande, men köket börjar baka.

</details>

---

## 🟡 Uppgift 4: rita den nya designen

Rita ett klassdiagram (Mermaid eller papper) för hur kaféet **borde** se ut:

- ett interface `IPaymentMethod` med metoden `Pay(decimal amount)`
- tre klasser som använder interfacet: `CardPayment`, `SwishPayment`, `CashPayment`
- `OrderService` som har en metod `PlaceOrder(string item, int quantity, IPaymentMethod payment)` och ett event `OrderPlaced`

Tänk på: vilken sorts linje går mellan interfacet och klasserna?

<details markdown="1">
<summary>Lösningsförslag</summary>

```mermaid
classDiagram
    class IPaymentMethod {
        <<interface>>
        +Pay(decimal amount) void
    }
    class CardPayment {
        +Pay(decimal amount) void
    }
    class SwishPayment {
        +Pay(decimal amount) void
    }
    class CashPayment {
        +Pay(decimal amount) void
    }
    class OrderService {
        +event OrderPlaced
        +PlaceOrder(string item, int quantity, IPaymentMethod payment) void
        -CalculateTotal(string item, int quantity) decimal
    }
    IPaymentMethod <|.. CardPayment
    IPaymentMethod <|.. SwishPayment
    IPaymentMethod <|.. CashPayment
    OrderService ..> IPaymentMethod : använder
```

Streckad linje med tom triangel: klassen använder interfacet. Har ni ritat `Menu` som en egen klass också är det ännu bättre.

</details>

---

## 🔴 Uppgift 5: refaktorera

Skapa ett nytt konsolprojekt och skriv om kaféet enligt ert diagram. Klasserna skrivs **efter** koden i `Program.cs`, annars får ni felet CS8803.

1. Flytta betalningen till tre klasser med `IPaymentMethod` (Strategy).
2. Byt `1.12m` mot en konstant med ett namn.
3. Gör en egen metod som räknar fram totalen (Extract Method).
4. Låt kök, kassa och app anmäla sig till eventet `OrderPlaced` (Observer).
5. En vara som inte finns ska ge ett tydligt fel, inte priset 0.

**Kravet:** utskriften ska vara **exakt** densamma som förut. Det är det som gör det till refaktorering.

<details markdown="1">
<summary>Tips</summary>

- Priserna kan ligga i en `Dictionary<string, decimal>`. `TryGetValue` säger om varan finns.
- Ett event: `public event Action? OrderPlaced;` och `OrderPlaced?.Invoke();`
- Anmälan: `service.OrderPlaced += () => Console.WriteLine("Köket: ny beställning");`

</details>

<details markdown="1">
<summary>Lösningsförslag</summary>

```csharp
var service = new OrderService();
service.OrderPlaced += () => Console.WriteLine("Köket: ny beställning");
service.OrderPlaced += () => Console.WriteLine("Kassan: kvitto skrivs ut");
service.OrderPlaced += () => Console.WriteLine("Appen: din beställning är mottagen");

service.PlaceOrder("kanelbulle", 2, new SwishPayment());

public interface IPaymentMethod
{
    void Pay(decimal amount);
}

public class CardPayment : IPaymentMethod
{
    public void Pay(decimal amount) => Console.WriteLine($"Drar {amount:0.00} kr på kortet");
}

public class SwishPayment : IPaymentMethod
{
    public void Pay(decimal amount) => Console.WriteLine($"Skickar Swish-förfrågan på {amount:0.00} kr");
}

public class CashPayment : IPaymentMethod
{
    public void Pay(decimal amount) => Console.WriteLine($"Ta emot {amount:0.00} kr i kontanter");
}

public static class Menu
{
    private static readonly Dictionary<string, decimal> Prices = new()
    {
        ["kanelbulle"] = 32m,
        ["kaffe"] = 28m,
        ["chokladboll"] = 25m
    };

    public static decimal PriceOf(string item)
    {
        if (!Prices.TryGetValue(item, out decimal price))
            throw new ArgumentException($"Finns inte på menyn: {item}");

        return price;
    }
}

public class OrderService
{
    private const decimal VatFactor = 1.12m;

    public event Action? OrderPlaced;

    public void PlaceOrder(string item, int quantity, IPaymentMethod payment)
    {
        decimal total = CalculateTotal(item, quantity);
        payment.Pay(total);
        OrderPlaced?.Invoke();
    }

    private static decimal CalculateTotal(string item, int quantity) =>
        Menu.PriceOf(item) * quantity * VatFactor;
}
```

Lägg märke till:

- Ett nytt betalsätt är en ny klass. `OrderService` behöver aldrig öppnas.
- En ny mottagare (till exempel en skärm i köket) är en ny rad med `+=`.
- `OrderService` vet inte vilka som lyssnar. Den säger bara "nu har det hänt".

Har ni löst det på ett annat sätt och utskriften är densamma, då har ni gjort rätt.

</details>

---

## Summan av kardemumma

Ett litet kassaprogram, och ni har repeterat nästan hela kursen: databastyper, ORM, abstract och interface, DRY, Rename och Extract Method, Strategy, Observer, klassdiagram och Kanban.

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
