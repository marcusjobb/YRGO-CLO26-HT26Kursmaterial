---
marp: true
theme: nion-dark
paginate: true
footer: "© 2025–2026 Nion Education. Får inte användas av andra skolor utan tillstånd."
---

# 🔴🟢🔵 Röd, grön, blå live

Vi bygger nissarnas lönemaskin, ett test i taget

Marcus Ackre Medina · YRGO · CLO26

---

<!-- _class: lead -->

# 🎬 Live: vi bygger lönemaskinen

Ni förutsäger. Jag trycker.

---

![Röd, grön och blå w:860](images/rod_gron_bla.png)

---

## 🔴 Test 1: Pelle

```csharp
[Fact]
public void Pays_800_for_40_hours_at_20()
{
    // Arrange
    decimal hours = 40, rate = 20;

    // Act
    var pay = ElfPayroll.WeeklyPay(hours, rate);

    // Assert
    Assert.Equal(800m, pay);
}
```

Metoden finns inte än. Vad ska vi skriva i den?

---

## 🔴 Metoden som ger fel svar

Vi skriver den så att den **ger fel svar**:

```csharp
public static decimal WeeklyPay(decimal hours, decimal hourlyRate)
{
    return 0;
}
```

Förutsäg: **rött eller grönt?**

---

## Rött av rätt skäl

```
Expected: 800
Actual:   0
```

Testet säger **vad som är fel**. Det kraschar inte.

Därför `return 0;` och inte `throw new NotImplementedException();`.

> Ett test du aldrig sett rött har du aldrig sett fungera.

---

## 🟢 Grönt: så lite som möjligt

```csharp
public static decimal WeeklyPay(decimal hours, decimal hourlyRate)
{
    return hours * hourlyRate;
}
```

Kör: 🟢

Ful? Lite fusk? **Ja.** Det är meningen. Vi har bara **ett** test än.

---

## 🔴 Test 2: Bosse (övertid)

```csharp
[Fact]
public void Pays_950_for_45_hours_at_20()
{
    Assert.Equal(950m, ElfPayroll.WeeklyPay(45, 20));
}
```

Förutsäg: **vad står det efter `Actual:`?**

<details>
<summary>Svar</summary>

`Actual: 900`. Vi har glömt övertiden. Samma fälla som på bandet. 🔴

</details>

---

## 🟢 Grönt igen

```csharp
public static decimal WeeklyPay(decimal hours, decimal hourlyRate)
{
    var overtime = hours > 40 ? hours - 40 : 0;
    var regular = hours - overtime;

    return regular * hourlyRate + overtime * hourlyRate * 1.5m;
}
```

Kör **alla** tester: 🟢🟢

Nu faller inget som gick förut. Det är hela poängen med att behålla testerna.

---

## 🔴 Tre testfall till: kanterna

| Test | Förväntat | Varför |
|---|---|---|
| Tjalle: `0` timmar | `0` | det **tomma** fallet |
| `41` timmar | `830` | **första** övertidstimmen |
| `-5` timmar | `ArgumentOutOfRangeException` | **nonsens** |

> "Buggar bor vid kanterna", säger Beck: där en regel slår på, där indata är tom, och där indata är nonsens.

Vilken av dem blir **röd** med koden vi har? Förutsäg!

---

## 🟢 Vakten

```csharp
if (hours < 0)
    throw new ArgumentOutOfRangeException(
        nameof(hours), "Ingen kan jobba minus timmar.");
```

Testet för `-5`:

```csharp
Assert.Throws<ArgumentOutOfRangeException>(
    () => ElfPayroll.WeeklyPay(-5, 20));
```

Fem tester, alla 🟢.

---

## 🔵 Blå fas: städa

```csharp
private const decimal RegularHours = 40m;
private const decimal OvertimeFactor = 1.5m;

public static decimal WeeklyPay(decimal hours, decimal hourlyRate)
{
    if (hours < 0)
        throw new ArgumentOutOfRangeException(
            nameof(hours), "Ingen kan jobba minus timmar.");

    var regular = Math.Min(hours, RegularHours);
    var overtime = Math.Max(hours - RegularHours, 0m);

    return regular * hourlyRate + overtime * hourlyRate * OvertimeFactor;
}
```

Magiska tal blev **namn**. Kör testerna: 🟢🟢🟢🟢🟢

Vågade vi städa? **Ja**, för testerna håller koll.

---

<!-- _class: lead -->

# 😈 Sabotören

---

![Sabotören smyger w:860](images/sabotor.png)

---

## Era roller

Två och två. **3 minuter.**

- **Sabotören:** ändra **en enda sak** i `ElfPayroll` när kompisen blundar. Byt en siffra, ett tecken eller en rad.
- **Detektiven:** kör testerna. Vilket test blir 🔴? **Vilken rad har ändrats?**

Byt roller.

Poäng: 1 för varje sabotage som **bara ett** test fångar. 2 om **inget** test fångar det. 🏆

---

## Idéer till sabotören

- `RegularHours = 40m` → `41m`
- `OvertimeFactor = 1.5m` → `1.0m`
- `hours < 0` → `hours <= 0`
- `Math.Max(…, 0m)` → `Math.Max(…, 1m)`

Blir något sabotage **grönt**? Då saknas ett test. Skriv det! 🕵️

> Det här är ett test för dina tester. Ett test som aldrig kan bli rött är bara dekoration.

---

## 🃏 Fuskaren

Tomtens avlönade nisse hade en idé:

```csharp
public static decimal WeeklyPay(decimal hours, decimal hourlyRate)
{
    if (hours == 45) return 950;
    return hours * hourlyRate;
}
```

Test 2 (Bosse, 45 timmar): 🟢

Men maskinen är **fel**. Vilket test avslöjar fuskaren?

<details>
<summary>Svar</summary>

`41` timmar ger `820` i stället för `830`. Ett grönt test bevisar **inte** att koden är rätt, bara att den klarar **det testet**. Fler fall = mer bevis.

</details>

---

![Fuskaren med sin lilla lapp w:860](images/fuskaren.png)

---

## Vad vi lärde oss nu

1. 🔴 **Rött av rätt skäl.** Testet ska säga *"förväntade 950, fick 900"*.
2. 🟢 **Så lite kod som möjligt.** Fusk är tillåtet en stund.
3. 🔵 **Städa med trygghet.** Testerna är ditt skyddsnät.
4. **Testa kanterna.** Där buggar bor.
5. **Ett grönt test bevisar inte rätt kod.** Ett rött test kan bevisa fel.

Efter lunch: **`[Theory]`** och **listor**. 🎅
