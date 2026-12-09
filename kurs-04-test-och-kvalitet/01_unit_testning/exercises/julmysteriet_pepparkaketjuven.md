# Julmysteriet: vem tog pepparkakorna?

🕵️ **Det är den 23 december. Tomtens pepparkaksburk är tom.**

Burken var full i går kväll. Nu finns bara smulor kvar. Tomten har samlat sju misstänkta och skrivit ner fem ledtrådar i sin anteckningsbok. Men Tomten är tomte och inte detektiv, och han har precis lärt sig att man ska **bevisa** saker.

Därför vill han att du löser fallet på ett särskilt sätt: med **testerna först**. Du skriver ett test för en ledtråd i taget, och när alla fem är med ska koden själv peka ut tjuven.

Du kan lösa gåtan med papper och penna på två minuter. Men det är inte poängen. Poängen är att få **koden** att lösa den, och att kunna bevisa varje regel. 😉

> 🟡 **Nivå:** mellan. Du behöver kunna `bool`, `&&`, `!` och grunderna i xUnit. Har du gjort [TDD-tänket](../notes/tdd_tankandet_aldersgranser.md) har du allt du behöver.

## När du gjort den här övningen ska du kunna

- Skriva ett test per villkor och bygga ihop dem med `&&`.
- Testa booleans genom att **ändra en sak i taget** från ett känt utgångsläge.
- Förstå varför kombinationer av booleans måste testas, inte bara varje för sig.
- Använda `with` för att kopiera ett objekt och ändra en enda egenskap.

---

## Tomtens anteckningsbok

Det här är ledtrådarna. Läs dem noga. Ett av dem är klurigare än det ser ut.

| # | Ledtråd | Vad det betyder för tjuven |
|---|---------|----------------------------|
| 1 | *"Burken stod i köket."* | Tjuven **var i köket**. |
| 2 | *"Det låg smulor på golvet."* | Tjuven **har smulor** på sig. |
| 3 | *"Pepparkakor smakar ingefära."* | Tjuven är **inte allergisk** mot ingefära. |
| 4 | *"Alla med alibi var på julshowen."* | Tjuven har **inget alibi**. |
| 5 | *"Burken stod högst upp på översta hyllan. Tjuven nådde den antingen genom att vara **lång**, eller genom att ha med sig en **stege**. Men aldrig både och."* | Tjuven är **lång eller har stege, men inte båda**. |

Läs rad 5 en gång till. *Antingen … eller … men aldrig både och.* Vad händer om någon är både lång **och** har en stege? Och vad händer om någon är **varken** eller? Hmm. 🤔

---

## Startkoden

Du får en färdig klass för en misstänkt, och en lista med alla sju. Lägg den i ditt konsolprojekt, `Mystery.cs`:

```cs
public record Suspect(
    string Name,
    bool WasInKitchen,
    bool HasCrumbs,
    bool AllergicToGinger,
    bool HasAlibi,
    bool IsTall,
    bool HasLadder);

public static class Suspects
{
    public static readonly IReadOnlyList<Suspect> All =
    [
        new("Tomten",    WasInKitchen: true,  HasCrumbs: true,  AllergicToGinger: false, HasAlibi: true,  IsTall: false, HasLadder: true),
        new("Tomtemor",  WasInKitchen: true,  HasCrumbs: true,  AllergicToGinger: false, HasAlibi: false, IsTall: true,  HasLadder: true),
        new("Rudolf",    WasInKitchen: true,  HasCrumbs: true,  AllergicToGinger: true,  HasAlibi: false, IsTall: true,  HasLadder: false),
        new("Nisse",     WasInKitchen: true,  HasCrumbs: true,  AllergicToGinger: false, HasAlibi: false, IsTall: false, HasLadder: true),
        new("Gråtomten", WasInKitchen: false, HasCrumbs: true,  AllergicToGinger: false, HasAlibi: false, IsTall: true,  HasLadder: false),
        new("Snögubben", WasInKitchen: true,  HasCrumbs: false, AllergicToGinger: false, HasAlibi: false, IsTall: true,  HasLadder: false),
        new("Elfen",     WasInKitchen: true,  HasCrumbs: true,  AllergicToGinger: false, HasAlibi: false, IsTall: false, HasLadder: false),
    ];
}
```

Ett `record` är en klass för ren data. Den ger dig bland annat `with`, som vi ska använda strax.

Koden som du ska skriva är den här, och bara den:

```cs
public static class Detective
{
    public static bool IsTheThief(Suspect suspect)
    {
        // Det här är ditt jobb. 🕵️
    }
}
```

> ⚠️ **Fuska inte och räkna ut tjuven i huvudet först.** Eller gör det, men bevisa det sedan med tester. Det är det som är övningen.

---

## Spelreglerna

Samma rytm som alltid:

1. 🔴 Skriv **ett** test. Kör det. Det ska bli rött.
2. 🟢 Skriv **minsta möjliga kod** som gör det grönt.
3. 🧹 Städa först när allt är grönt.

Och så ett knep som gör booleans mycket enklare att testa. Det är kärnan i övningen.

### Knepet: utgångsläge + ändra en sak

Med sex booleans finns det **64 olika kombinationer**. Du vill inte skriva 64 tester för hand. Gör så här i stället:

1. Skapa **en** person som uppfyller alla ledtrådar. Det är din skyldige.
2. För varje ledtråd: kopiera personen och **ändra bara den ena egenskapen**. Nu ska personen *inte* vara skyldig längre.

Då vet du exakt **vilken** ledtråd som fällde personen. Och det går att skriva på en rad med `with`:

```cs
var innocent = Guilty with { HasAlibi = true };
```

`with` betyder: "gör en kopia av `Guilty`, men sätt `HasAlibi` till `true`". Allt annat är oförändrat. Själva originalet rörs inte.

Här är utgångsläget som alla dina tester ska använda:

```cs
public class DetectiveTests
{
    private static readonly Suspect Guilty = new(
        "Testperson",
        WasInKitchen: true,
        HasCrumbs: true,
        AllergicToGinger: false,
        HasAlibi: false,
        IsTall: false,
        HasLadder: true);
}
```

Kontrollera själv: går den här personen igenom **alla** fem ledtrådarna? Kolla särskilt längd och stege. Är exakt en av dem sann?

---

## Varv 1: den skyldige är skyldig

Det enklaste av allt. En person som uppfyller alla ledtrådar *är* tjuven.

### 🔴 Röd

```cs
[Fact]
public void Suspect_matching_every_clue_is_the_thief()
{
    Assert.True(Detective.IsTheThief(Guilty));
}
```

Det går inte ens att köra än, eftersom metoden saknar `return`. Rött räknas. Fundera sedan: vad är den **allra dummaste** koden som får det här grönt?

<details>
<summary>💡 Tips</summary>

Ja, det är `return true;`. Det känns fånigt, men det är exakt det testet kräver. Testerna som kommer sen tvingar fram resten.

</details>

---

## Varv 2: ledtråd 1, köket

Nu börjar vi fälla folk. Personen var *inte* i köket, och då kan det inte vara tjuven.

Skriv testet själv, med `with`. Hur ser det ut?

<details>
<summary>💡 Tips</summary>

```cs
[Fact]
public void Someone_who_was_not_in_the_kitchen_is_innocent()
{
    var suspect = Guilty with { WasInKitchen = false };

    Assert.False(Detective.IsTheThief(suspect));
}
```

</details>

Kör, rött. Gör det grönt. Kör **alla** tester. Är Varv 1 fortfarande grönt?

> 🧠 **Pausa här.** Titta i listan `Suspects.All`. Hur många misstänkta har *inte* varit i köket? Hur många står kvar?

---

## Varv 3: ledtråd 2, smulorna

Samma knep: ta `Guilty`, ändra `HasCrumbs` till `false`. Skriv testet, gör det rött och sedan grönt.

Lägg märke till att du skriver `&&` mellan villkoren. Du bygger ihop dem, och **alla** måste stämma.

## Varv 4: ledtråd 3, ingefäran

Den här är liten men trixig. Tjuven får **inte** vara allergisk. Det betyder att villkoret ska vara `!` något.

Vilket värde ska du ändra i testet för att personen ska vara oskyldig: `AllergicToGinger = true` eller `false`? Tänk efter, så skriver du testet rätt första gången.

## Varv 5: ledtråd 4, alibit

Samma sak: den som *har* alibi är oskyldig.

---

## Varv 6: ledtråd 5, längd och stege (här blir det klurigt)

Det här är övningens peak. Nu räcker det inte att ändra **en** sak. Ledtråd 5 handlar om en **kombination** av två booleans.

Tjuven är *lång eller har stege, men inte båda*. Det blir fyra möjliga fall:

| `IsTall` | `HasLadder` | Kan det vara tjuven? |
|----------|-------------|----------------------|
| false | true | ✅ ja, stege |
| true | false | ✅ ja, lång |
| true | true | ❌ nej, både och |
| false | false | ❌ nej, varken eller |

Fyra fall, som ett enda test med `[Theory]`:

```cs
[Theory]
[InlineData(false, true, true)]
[InlineData(true, false, true)]
[InlineData(true, true, false)]
[InlineData(false, false, false)]
public void Reaching_the_shelf_needs_tall_or_ladder_but_not_both(
    bool isTall, bool hasLadder, bool expected)
{
    var suspect = Guilty with { IsTall = isTall, HasLadder = hasLadder };

    Assert.Equal(expected, Detective.IsTheThief(suspect));
}
```

Lägg till testet. Kör det. Hur många rader blir röda?

Nu är det *din* tur att få det grönt. Prova först det som känns mest naturligt: skriv villkoret med `||` (eller). Kör.

> 🤔 **Är allt grönt?** Titta noga på vilken rad som fortfarande är röd. Varför funkar `||` inte?

Det är precis här som man lär sig att booleans inte går att testa var för sig. Tänk på `true || true`. Vad är det? Och vad ska det vara enligt ledtråden?

<details>
<summary>💡 Tips: hur säger man "den ena men inte båda"?</summary>

Det finns ett enkelt trick: om två booleans är **olika**, så är exakt en av dem sann. Hur jämför man att två saker är olika i C#?

```cs
isTall != hasLadder
```

Det är en **XOR**, "exclusive or". Den är sann när värdena skiljer sig åt.

</details>

---

## 🧹 Städa

Nu är alla tester gröna, och det är dags att städa. Din metod är nog en ganska lång rad med `&&`. Gör den läsbar. Kan du ge de komplicerade villkoren **egna namn**?

Tänk på det här: en `bool` med ett bra namn är den bästa kommentaren som finns.

---

## Avslöjandet 🎬

Det är dags. Alla ledtrådar är med. Lägg den här i `Program.cs` och kör:

```cs
foreach (var suspect in Suspects.All)
{
    var verdict = Detective.IsTheThief(suspect) ? "TJUVEN!" : "oskyldig";
    Console.WriteLine($"{suspect.Name,-10} {verdict}");
}
```

Vem blev det? Skriv in svaret i ett test, så att det aldrig kan bli fel igen:

```cs
[Fact]
public void Exactly_one_suspect_is_the_thief()
{
    var thief = Assert.Single(Suspects.All, Detective.IsTheThief);

    Assert.Equal("...", thief.Name);   // vem?
}
```

Fyll i namnet själv. Vill du verifiera? Se facit längst ner.

---

## 🔴 Bonus: hur många kombinationer är skyldiga?

Ett test till, och det här är det mest häpnadsväckande.

Sex booleans ger `2 × 2 × 2 × 2 × 2 × 2 = 64` kombinationer. Hur många av dem tror du att din metod pekar ut som skyldiga? Gissa först. Skriv ner din gissning.

Skriv sedan ett test som går igenom **alla 64** och räknar. Tips: tänk på ett heltal från 0 till 63 som sex ettor och nollor. Varje bit är en `bool`. Så här plockar du ut en bit:

```cs
bool isTall = (bits & 16) != 0;
```

<details>
<summary>💡 Klicka här för ett lösningsförslag</summary>

Din lösning kan se annorlunda ut och ändå vara helt korrekt!

```cs
[Fact]
public void Only_two_of_the_64_combinations_are_guilty()
{
    var guilty = 0;

    for (var bits = 0; bits < 64; bits++)
    {
        var suspect = new Suspect(
            "?",
            WasInKitchen:     (bits & 1) != 0,
            HasCrumbs:        (bits & 2) != 0,
            AllergicToGinger: (bits & 4) != 0,
            HasAlibi:         (bits & 8) != 0,
            IsTall:           (bits & 16) != 0,
            HasLadder:        (bits & 32) != 0);

        if (Detective.IsTheThief(suspect))
            guilty++;
    }

    Assert.Equal(2, guilty);
}
```

**Två.** Av 64 möjliga kombinationer är det bara två som är skyldiga. Det är de två där köket, smulorna, ingen allergi och inget alibi stämmer, och där *antingen* längd *eller* stege är sann.

Det kallas en **sanningstabell**, och att testa den fullständigt kallas *uttömmande test*. Det går bara när antalet kombinationer är litet. Med 20 booleans blir det över en miljon. Därför använder vi knepet med utgångsläge och en ändring i taget för det mesta.

</details>

---

## Reflektera

1. Varför skrev vi `return true;` i första varvet, när vi ju visste att det inte var hela svaret?
2. Vad hade hänt om du skrivit alla fem villkoren på en gång och sen bara kört testerna? Hur hade du hittat felet i ledtråd 5?
3. Varför räckte det inte med att testa `IsTall` och `HasLadder` var för sig?
4. Hur många misstänkta fanns kvar efter varje ledtråd? (Räkna i `Suspects.All`.) Vad hände med antalet i sista steget?
5. Vad händer med antalet misstänkta om du använder `||` i stället för `!=` på ledtråd 5? Prova!

---

## Facit: vem är tjuven?

<details>
<summary>🚨 Spoiler: klicka bara när du provat själv</summary>

**Nisse.**

Han var i köket, har smulor, är inte allergisk, har inget alibi, och han är *inte* lång men har en stege. Exakt ett av de två. 🪜

Så här gick det till när vi fällde de andra, ledtråd för ledtråd:

| Efter ledtråd | Misstänkta kvar |
|---------------|-----------------|
| Start | 7 |
| 1. Köket | 6 (Gråtomten fälld) |
| 2. Smulorna | 5 (Snögubben fälld) |
| 3. Ingefäran | 4 (Rudolf fälld) |
| 4. Alibit | 3 (Tomten fälld) |
| 5. Längd/stege | **1**, Nisse (Tomtemor var både lång och med stege, Elfen varken eller) |

Lägg märke till att ledtråd 5 fäller **två** personer på olika sätt: en för att hon har *för mycket* (både och) och en för att han har *för lite* (varken eller). Det är därför man måste testa kombinationerna.

Ett vanligt fel är att skriva `||` på ledtråd 5. Då blir Tomtemor också misstänkt, och du får två tjuvar. Det är exakt det testet med `true, true, false` är till för.

Det kompletta facit:

```cs
public static class Detective
{
    public static bool IsTheThief(Suspect suspect)
    {
        var reachedTheShelf = suspect.IsTall != suspect.HasLadder;

        return suspect.WasInKitchen
            && suspect.HasCrumbs
            && !suspect.AllergicToGinger
            && !suspect.HasAlibi
            && reachedTheShelf;
    }
}
```

Lägg märke till `reachedTheShelf`. Villkoret `IsTall != HasLadder` är svårt att läsa rakt av, men namnet säger vad det betyder.

💬 *Din lösning är inte facit. Om den fungerar, är läsbar och alla tester är gröna: bra jobbat.*

</details>

---

## Bygg din egen gåta 🔴

När du har löst Tomtens mysterium är det din tur att bygga ett eget. Hitta på en historia med:

- minst **fem misstänkta**,
- minst **fyra ledtrådar** som är booleans,
- och minst **en ledtråd som kräver en kombination** (som längd och stege).

Byt sedan med ett annat par, och lös varandras mysterier med TDD. Kan ni hitta tjuven? Och hittar ni något i den andras ledtrådar som är tvetydigt? (Det är lika bra träning som att skriva koden.)

---

## Summa kardemumman

- **En ledtråd = ett test = ett villkor.** Precis som alltid.
- **Utgångsläge + en ändring i taget** gör booleans lätta att testa.
- **Kombinationer måste testas**, för `true || true` och `true != true` är olika saker.
- Ett test som visar att din första gissning (`||`) var fel är värt guld.
- En `bool` med ett bra namn slår en kommentar.

Du löste ett mysterium med kod och bevis. Det är ganska coolt. Snyggt jobbat! 💛

*Koda vilt.*

---

Av Marcus Ackre Medina · Nion Education · marcus.medina@nionit.com
