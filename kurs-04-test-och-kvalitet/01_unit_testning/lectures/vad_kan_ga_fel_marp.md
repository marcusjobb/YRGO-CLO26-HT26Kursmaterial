---
marp: true
theme: nion-dark
paginate: true
footer: "© 2025–2026 Nion Education. Får inte användas av andra skolor utan tillstånd."
---

# 🎅 Vad kan gå fel?

Tomtens verkstad har fyra små metoder.
Alla fungerar … tills någon skickar in fel sak.
Och fel sak är oftast en spindel. 🕷️

Marcus Ackre Medina · YRGO · CLO26

---

## Det här går vi igenom

1. 📝 **Tomtens snälla lista:** ett namn som kollas på längden
2. 🎁 **Tomtens säck:** en present på en viss plats, med en indexer
3. 🍪 **Kakburken:** kakor delade mellan renarna
4. 👶 **Barnregistret:** en ålder som kommer in som text

För varje metod:

**metod** → *vad kan gå fel?* → **svar** → **test** → **patch**

---

## Så här gör vi

1. Du ser en metod. **Den kompilerar.** Den fungerar med "vanliga" värden.
2. Fundera i 1 minut: **vad kan man skicka in som får den att gå sönder?**
3. **Skrik ut** vad som kan gå fel, precis som tomten när spindeln dök upp! 🕷️ Alla får ropa, inga svar är fel.
4. Sedan visar vi svaret, testet och lagningen.

> Ett test är en fråga du ställer till koden *innan* tomten gör det på julafton.

---

<!-- _class: lead -->

# 1. 📝 Tomtens snälla lista

---

## Metoden

Ett namn på den snälla listan måste vara minst 2 tecken.

```csharp
public static bool IsValidChildName(string name)
{
    return name.Length >= 2;
}
```

```csharp
NiceList.IsValidChildName("Bo");   // true
NiceList.IsValidChildName("X");    // false
```

### 🤔 Vad kan gå fel?

---

## Svar: det här går fel

| Vi skickar in | Det händer |
|---|---|
| `null` | 💥 `NullReferenceException`: `null` har ingen `.Length` |
| `"   "` (tre mellanslag) | `true` 😬 Tre mellanslag räknas som ett namn. Ett ganska tystlåtet barn. |
| `""` | `false`, det är rätt |

**Lärdomen:** en `string` kan vara `null`. Och ett "tomt" namn kan bestå av tecken.

---

## Testet (AAA)

```csharp
[Fact]
public void Null_is_not_a_valid_name()
{
    // Arrange
    string? name = null;

    // Act
    var result = NiceList.IsValidChildName(name);

    // Assert
    Assert.False(result);
}
```

Kör mot gamla metoden: 🔴 `NullReferenceException`.

---

## Patchen

```csharp
public static bool IsValidChildName(string? name)
{
    if (string.IsNullOrWhiteSpace(name))
        return false;

    return name.Trim().Length >= 2;
}
```

- `string?` säger ärligt att `null` kan komma in.
- `IsNullOrWhiteSpace` tar `null`, `""` och `"   "` på en gång.
- Kör testet igen: 🟢

---

## Vem gör vad?

Ingen av dem **städar**. De bara **frågar**. Det är `Trim()` som städar.

| Metod | Vad den gör | `"   "` | `"  x"` |
|---|---|---|---|
| `string.IsNullOrEmpty(s)` | Är den `null` eller `""`? | `false` | `false` |
| `string.IsNullOrWhiteSpace(s)` | Är den `null`, `""` eller bara blanktecken? | `true` | `false` |
| `s.Trim()` | Ger en **ny** sträng utan blanktecken i kanterna | `""` | `"x"` |

- **Vakten** stoppar `null` innan vi anropar `.Trim()`. Annars kraschar det.
- **`Trim()`** gör att `.Length` räknar det som faktiskt är ett namn.
- `Trim()` rör bara kanterna: `"a    b"` förblir `"a    b"`.

### 🤔 Och mellanrummen mitt i?

---

## 🟡 Bonus: flera mellanslag mitt i

Vi vill att `"Jason     Voorhees"` ska bli `"Jason Voorhees"`.

Första idén:

```csharp
name = name.Replace("  ", " ");   // två mellanslag blir ett
```

Men fem mellanslag blir **tre**. Ett varv räcker inte. 🤔

---

## Idé 2: en loop

```csharp
while (name.Contains("  "))
    name = name.Replace("  ", " ");
```

- Den fortsätter tills inga dubbla mellanslag finns kvar.
- Det funkar, men det är mycket text för en liten sak.

Kan regex göra det kortare?

---

## Idé 3: regex

```csharp
using System.Text.RegularExpressions;

name = Regex.Replace(name.Trim(), @"\s+", " ");
```

- `\s+` betyder "ett eller flera blanktecken", oavsett hur många.
- Ett enda anrop, ingen loop. Tabb räknas också med.
- Skriv testet först: `"Jason     Voorhees"` ska ge `"Jason Voorhees"`. 🔴 → 🟢

---

<!-- _class: lead -->

# 2. 🎁 Tomtens säck

---

## Klassen

Tomtens säck är en klass. Du tittar i den med **hakparenteser**, som i en array.

```csharp
public class GiftBag
{
    private readonly string[] _gifts;

    public GiftBag(string[] gifts)
    {
        _gifts = gifts;
    }

    public string this[int position]
    {
        get { return _gifts[position]; }
    }
}
```

`this[int position]` är en **indexer**: den gör att objektet kan läsas med `[ ]`.

---

## Använda säcken

```csharp
var bag = new GiftBag(["Docka", "Bil", "Pussel"]);
bag[1];   // "Bil"
```

### 🤔 Vad kan gå fel?

---

## Svar: det här går fel

| Vi gör | Det händer |
|---|---|
| `new GiftBag(null)` och sedan `bag[0]` | 💥 `NullReferenceException`, först när vi tittar i säcken |
| tom säck `[]`, `bag[0]` | 💥 `IndexOutOfRangeException` |
| `["Docka", "Bil"]`, `bag[2]` | 💥 `IndexOutOfRangeException`: säcken är för kort |
| `bag[-1]` | 💥 `IndexOutOfRangeException` |

**Lärdomen:** felet kommer långt efter att säcken skapades. Och det är *du* som bestämmer vad indexern ska göra, till exempel att kasta ett tydligt fel som `List<T>` gör.

---

## 🎁 Bonusfråga

Är "första presenten" plats `0` eller plats `1`?

Det är inte koden som bestämmer det, det är *ni*.

---

## Testet (AAA)

```csharp
[Fact]
public void Position_outside_the_bag_is_refused()
{
    // Arrange
    var bag = new GiftBag(["Docka", "Bil"]);

    // Act + Assert
    Assert.Throws<ArgumentOutOfRangeException>(() => bag[2]);
}
```

Kör mot gamla klassen: 🔴 fel sorts exception (`IndexOutOfRangeException`).

---

## Patchen

```csharp
public GiftBag(string[] gifts)
{
    ArgumentNullException.ThrowIfNull(gifts);
    _gifts = gifts;
}

public string this[int position]
{
    get
    {
        if (position < 0 || position >= _gifts.Length)
            throw new ArgumentOutOfRangeException(
                nameof(position), "Så många presenter finns inte i säcken.");

        return _gifts[position];
    }
}
```

- **Vakt i konstruktorn:** en säck utan innehåll får aldrig skapas.
- **Vakt i indexern:** stoppa konstiga platser innan vi rör arrayen.
- Kör testet igen: 🟢

---

<!-- _class: lead -->

# 3. 🍪 Kakburken

---

## Metoden

Hur många kakor får varje ren?

```csharp
public static int CookiesPerReindeer(int cookies, int reindeer)
{
    return cookies / reindeer;
}
```

```csharp
CookieJar.CookiesPerReindeer(9, 3);   // 3
```

### 🤔 Vad kan gå fel?

---

## Svar: det här går fel

| Vi skickar in | Det händer |
|---|---|
| `10` kakor, `0` renar | 💥 `DivideByZeroException` |
| `10` kakor, `3` renar | `3`. Vart tog den tionde kakan vägen? 🍪 Huvudmisstänkt: tomten. |
| `-5` renar | `-2` kakor per ren 🤨 |

**Lärdomen:** `int / int` blir ett heltal. Resten försvinner tyst. Och noll renar är inte ett "vanligt" värde, men det kommer att hända.

---

## Testet (AAA)

```csharp
[Fact]
public void Zero_reindeer_is_refused()
{
    // Arrange
    int cookies = 10;
    int reindeer = 0;

    // Act + Assert
    Assert.Throws<ArgumentOutOfRangeException>(
        () => CookieJar.CookiesPerReindeer(cookies, reindeer));
}
```

Här **vill** vi ha ett fel, men ett *tydligt* fel, inte en krasch mitt i julafton.
Kör mot gamla metoden: 🔴 fel sorts exception (`DivideByZeroException`).

---

## Patchen

```csharp
public static int CookiesPerReindeer(int cookies, int reindeer)
{
    if (reindeer <= 0)
        throw new ArgumentOutOfRangeException(nameof(reindeer), "Tomten behöver minst en ren.");

    return cookies / reindeer;
}
```

- Att kasta ett eget fel **är** att hantera felet: vi säger *vad* som är fel.
- Resten av kakorna? `cookies % reindeer`. De får tomtemor. 🍪
- Kör testet igen: 🟢

---

<!-- _class: lead -->

# 4. 👶 Barnregistret

---

## Metoden

Åldern kommer från ett formulär, alltså som text.

```csharp
public static int ParseChildAge(string input)
{
    return int.Parse(input);
}
```

```csharp
ChildRegistry.ParseChildAge("7");   // 7
```

### 🤔 Vad kan gå fel?

---

## Svar: det här går fel

| Vi skickar in | Det händer |
|---|---|
| `null` | 💥 `ArgumentNullException` |
| `"sju"` | 💥 `FormatException` |
| `""` | 💥 `FormatException` |
| `"7.5"` | 💥 `FormatException` |
| `"99999999999"` | 💥 `OverflowException`: får inte plats i en `int` |
| `"-5"` | `-5` 😬 Ett barn som är minus fem år. Tomten har inte hunnit träffa det än. |

**Lärdomen:** text från en människa kan vara *vad som helst*.

---

> "A common mistake that people make when trying to design something completely foolproof is to underestimate the ingenuity of complete fools."

― Douglas Adams, *Mostly Harmless*

---

## Testet (AAA)

```csharp
[Fact]
public void Text_is_not_an_age()
{
    // Arrange
    string input = "sju";

    // Act
    var age = ChildRegistry.ParseChildAge(input);

    // Assert
    Assert.Null(age);
}
```

Kör mot gamla metoden: 🔴 `FormatException`.

---

## Patchen

```csharp
public static int? ParseChildAge(string? input)
{
    if (!int.TryParse(input, out int age))
        return null;

    if (age < 0 || age > 17)
        return null;

    return age;
}
```

- `TryParse` kraschar aldrig. Den svarar `true` eller `false`.
- Sedan en regel från verkligheten: tomten besöker barn, 0–17 år.
- Kör testet igen: 🟢

---

## Mönstret du tar med dig

För varje parameter, fråga:

| Typ | Testa alltid |
|---|---|
| `string` | `null`, `""`, `"   "`, konstig text |
| array / lista | `null`, tom, för kort, index `-1` |
| tal | `0`, negativt, väldigt stort |
| text som ska bli tal | bokstäver, decimaler, för stort |

**metod** → *vad kan gå fel?* → **test som går rött** → **patch** → 🟢

> Spindeln i bilen är alltid `null`. Du ser den aldrig komma. 🕷️

---

## 🟢 Din tur

Vad kan gå fel här? Skriv ett test i AAA-format som går rött, och laga sedan metoden.

```csharp
public static string FirstLetterOfWish(string wish)
{
    return wish[0].ToString().ToUpper();
}
```

<details>
<summary>Lösningsförslag</summary>

`null` ger `NullReferenceException`, och `""` ger `IndexOutOfRangeException`.

```csharp
public static string FirstLetterOfWish(string? wish)
{
    if (string.IsNullOrWhiteSpace(wish))
        return "";

    return wish.Trim()[0].ToString().ToUpper();
}
```

</details>
