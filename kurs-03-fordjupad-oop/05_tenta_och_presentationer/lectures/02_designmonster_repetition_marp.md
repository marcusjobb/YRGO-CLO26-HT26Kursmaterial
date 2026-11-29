---
marp: true
theme: nion-dark
paginate: true
footer: "© 2025–2026 Nion Education. Får inte användas av andra skolor utan tillstånd."
---

<!-- _class: title -->

# Designmönster och UML

**Repetition**

---

## Mönster är snälla verktyg

![bg right:40%](images/koncept_verktygslada.png)

Ett designmönster är en lösning som många har använt på samma sorts problem.

- Det är inte en regel.
- Du behöver inte kunna koden utantill.
- Du ska känna igen **problemet** och veta vilket verktyg som passar.

---

## Fem mönster, fem problem

| Mönster | Problemet | Mira-exemplet |
|---|---|---|
| **Strategy** | Samma uppgift, flera sätt | Svärd eller pilbåge |
| **Factory** | `new` överallt | Monster skapas på ett ställe |
| **Observer** | Flera vill veta att något hänt | Hälsostapel, ljud och logg när Mira tar skada |
| **Builder** | Ett objekt med många valfria delar | En karaktär, en mening i taget |
| **Repository** | Logiken ska inte bry sig om databasen | `IHeroRepository` med `GetAll()` och `Add()` |

---

## Strategy

```csharp
public interface IAttackStrategy
{
    string Attack(string attackerName);
}

public class Hero(string name, IAttackStrategy weapon)
{
    public IAttackStrategy Weapon { get; set; } = weapon;
    public string Attack() => Weapon.Attack(name);
}
```

**Känn igen det:** ett fält av en interfacetyp som går att byta.
**Signalen i koden:** en lång `if`/`else if` om *hur* något ska göras.

---

## Factory

```csharp
public static class MonsterFactory
{
    public static Monster Create(string type) => type switch
    {
        "troll" => new Troll(),
        "drake" => new Dragon(),
        _ => throw new ArgumentException($"Okänt monster: {type}")
    };
}
```

**Känn igen det:** en metod som returnerar basklassen eller interfacet, och väljer vilken klass som skapas.

---

## Observer

```csharp
public class Hero
{
    public event Action<int>? Damaged;

    public void TakeDamage(int amount) => Damaged?.Invoke(amount);
}

mira.Damaged += hp => Console.WriteLine($"Aj! {hp} skada");
```

**Känn igen det:** någon *anmäler sig* (`+=`) och blir meddelad när något händer.
Du har sett det förut: `button.Click += ...` i Windows Forms.

---

## Builder

```csharp
var villain = new CharacterBuilder()
    .Named("Morgana")
    .WithWeapon("stav")
    .IsEvil()
    .Build();
```

**Känn igen det:** metoder som returnerar byggaren själv, så att de kan kedjas, och ett `Build()` sist.

---

## Repository

```csharp
public interface IHeroRepository
{
    List<Hero> GetAll();
    void Add(Hero hero);
}
```

Programmet pratar med interfacet. Bakom det kan det ligga EF Core, MongoDB eller en lista i minnet.

**Känn igen det:** en klass vars enda jobb är att spara och hämta en sorts objekt.

---

## Vilket mönster? (2 min, prata med grannen)

1. En webbshop där kunden väljer kort, Swish eller faktura.
2. När ett paket skickas ska kunden få sms, mejl och en notis i appen.
3. En pizza med valfri botten, sås, ost och upp till tio toppingar.
4. Spelet läser en nivåfil och ska skapa rätt fiende för varje bokstav.
5. Samma app ska kunna spara i SQLite i dag och i SQL Server nästa år.

Svar på nästa bild.

---

## Svar

1. **Strategy:** samma uppgift (betala), flera sätt.
2. **Observer:** flera vill veta att något hänt.
3. **Builder:** många valfria delar.
4. **Factory:** objekten skapas på ett ställe utifrån en typ.
5. **Repository:** logiken bryr sig inte om var datan ligger.

---

## UML: klassdiagram

```mermaid
classDiagram
    class Hero {
        +string Name
        +IAttackStrategy Weapon
        +Attack() string
    }
    class IAttackStrategy {
        <<interface>>
        +Attack(string attackerName) string
    }
    class SwordAttack
    class BowAttack
    IAttackStrategy <|.. SwordAttack
    IAttackStrategy <|.. BowAttack
    Hero --> IAttackStrategy
```

---

## Läsa ett klassdiagram

| Det du ser | Det betyder |
|---|---|
| En ruta | En klass (eller ett interface med `<<interface>>`) |
| `+` framför | `public` |
| `-` framför | `private` |
| Heldragen linje med tom triangel | Arv (`class Troll : Monster`) |
| Streckad linje med tom triangel | Klassen använder ett interface |
| `"1" -- "*"` | En har många (en hjälte, många uppdrag) |

**Klassdiagram eller ERD?** ERD ritar tabeller och främmande nycklar. Klassdiagram ritar klasser, listor och metoder.

---

## Summan av kardemumma

- Lär dig **problemet** varje mönster löser, inte koden.
- Strategy byter sätt. Factory skapar. Observer meddelar. Builder bygger i steg. Repository sparar och hämtar.
- I ett klassdiagram är streckad linje = interface, heldragen = arv.

**Proffsens tips:** på jobbet säger ingen "nu ska vi använda Observer". Någon säger "det här blev rörigt", och då känner du igen problemet.
