---
marp: true
theme: nion-dark
paginate: true
footer: "© 2025–2026 Nion Education. Får inte användas av andra skolor utan tillstånd."
---

# 🔁 `[Theory]` och listor

Ett test, många värden. Och tomtens önskelista.

Marcus Ackre Medina · YRGO · CLO26

---

## 🔁 Samma test, fem gånger?

Titta på våra fyra lönetester. De är **nästan identiska**: bara siffrorna skiljer.

Copy-paste är inte DRY. Det finns ett bättre sätt:

```csharp
[Theory]
[InlineData(0, 0)]
[InlineData(40, 800)]
[InlineData(41, 830)]
[InlineData(45, 950)]
public void Pays_the_right_amount(decimal hours, decimal expected)
{
    var pay = ElfPayroll.WeeklyPay(hours, 20);

    Assert.Equal(expected, pay);
}
```

- `[Theory]` i stället för `[Fact]`: **ett test, många värden**
- Varje `[InlineData]` är **en rad i facit**: ett eget testfall
- Blir en rad röd ser du **vilken**

---

![Ett test, fem stämplar w:860](images/theory_stampel.png)

---

## `[Fact]` eller `[Theory]`?

| | `[Fact]` | `[Theory]` |
|---|---|---|
| Betyder | ett test, **ett** fall | ett test, **många** fall |
| Bra när | du testar **en** sak | samma regel, olika värden |
| Exempel | felet för `-5` | gränsvärdena `0`, `40`, `41`, `45` |

**Skrik:** vilket passar bäst för tomtens blanka önskningar `null`, `""` och `"   "`? 🎅

---

## 📜 Tomtens önskelista

Tomten sparar önskningar i en **lista** (`List<string>`).

Reglerna, som ni förutsäger tester för:

- Tomma önskningar sparas **inte**
- Samma önskning två gånger räknas **en** gång (även om stor eller liten bokstav skiljer)
- Önskningarna ligger kvar i **den ordning** de kom

```csharp
var list = new WishList();
list.Add("Cykel");
list.Add("  cykel ");   // samma sak?
list.Add("Docka");
```

**Skrik:** hur många önskningar står i listan? Och vilka?

---

![Önskelistan har vuxit w:860](images/onskelista.png)

---

## Så testar du en lista

```csharp
[Fact]
public void Added_wish_ends_up_in_the_list()
{
    // Arrange
    var list = new WishList();

    // Act
    var added = list.Add("Cykel");

    // Assert
    Assert.True(added);
    Assert.Single(list.Wishes);
    Assert.Contains("Cykel", list.Wishes);
}
```

---

## Kontroller för listor

| Assert | Kollar |
|---|---|
| `Assert.Empty(lista)` | att listan är **tom** |
| `Assert.Single(lista)` | att den har **exakt ett** element |
| `Assert.Contains(x, lista)` | att `x` finns **någonstans** i listan |
| `Assert.Equal(förväntad, lista)` | att alla element och **ordningen** stämmer |

---

## 🔴 Listans kanter

| Listan är … | Testa |
|---|---|
| **tom** | `Assert.Empty`: en ny lista har inget i sig |
| **1 element** | `Assert.Single`: första och sista är samma |
| **dubblett** | samma värde två gånger: räknas det en gång? |
| **ordning** | `Assert.Equal(new[] { "Cykel", "Docka" }, list.Wishes)` |
| **null och tom text** | en `[Theory]` med `null`, `""` och `"   "` |

---

## 🔴 Kanten: null och tom text

```csharp
[Theory]
[InlineData(null)]
[InlineData("")]
[InlineData("   ")]
public void Empty_wishes_are_refused(string? wish)
{
    var list = new WishList();

    var added = list.Add(wish);

    Assert.False(added);
    Assert.Empty(list.Wishes);
}
```

---

## 🟢 Listan, patchen

```csharp
public bool Add(string? wish)
{
    if (string.IsNullOrWhiteSpace(wish))
        return false;

    var clean = wish.Trim();

    if (_wishes.Contains(clean, StringComparer.OrdinalIgnoreCase))
        return false;

    _wishes.Add(clean);
    return true;
}
```

- **Vakt** först, som alltid
- `Trim()` städar kanterna, `StringComparer.OrdinalIgnoreCase` struntar i stor eller liten bokstav
- Kör alla tester: 🟢

Samma mönster som före: **tomt, ett, dubblett, nonsens.**
