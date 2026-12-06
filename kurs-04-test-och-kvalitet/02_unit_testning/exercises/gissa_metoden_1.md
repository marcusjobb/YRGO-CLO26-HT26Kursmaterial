# 🕵️ Gissa metoden, sida 1

Som leken "vem är jag?" med en lapp i pannan: jag säger **inte** vad metoden ska göra. Jag berättar bara **hur den beter sig**. Din uppgift är att gissa och skriva koden.

Kunden pratar så här:

> Om vi antar att jag **X**, så vill jag att **Y** ska hända när jag **Z**.

Varje övning har tre sådana meningar. Skriv metoden så att alla tre stämmer.

**Så här gör du:**

1. Läs meningarna. Vad är det för metod?
2. Skriv koden. Klicka upp tipsen om du fastnar, ett i taget.
3. Öppna *Testkod* och kör testerna. Gröna? Då gissade du rätt. 🟢
4. Tittar du på *Lösningsförslag* först får du inte samma känsla, så spara det till sist.

Lägg alla metoder i en klass `Workshop` i projektet `TomtensKalender` (se `koppla_in_xunit.md`).

---

## 🟢 Övning 1: Tomtens skratt

Skriv en metod `Shout` som tar ett heltal `times`.

1. Om vi antar att jag ger **3**, så vill jag att jag får **`"Ho Ho Ho"`** när jag anropar `Shout`.
2. Om vi antar att jag ger **1**, så vill jag att jag får **`"Ho"`** när jag anropar `Shout`.
3. Om vi antar att jag ger **0** (eller något negativt), så vill jag att jag får ett **`ArgumentOutOfRangeException`** när jag anropar `Shout`.

<details>
<summary>Tips</summary>

1. Kontrollera indata **innan** du gör något annat. Är talet 0 eller mindre ska du kasta felet direkt.
2. Du kan bygga texten med en loop, eller med `string.Join(" ", ...)`.
3. `Enumerable.Repeat("Ho", times)` ger dig `"Ho"` upprepat `times` gånger, och `string.Join` sätter ett mellanslag mellan.

</details>

<details>
<summary>Testkod (AAA)</summary>

```csharp
public class ShoutTests
{
    [Fact]
    public void Three_gives_three_hos()
    {
        // Arrange
        int times = 3;

        // Act
        var result = Workshop.Shout(times);

        // Assert
        Assert.Equal("Ho Ho Ho", result);
    }

    [Fact]
    public void One_gives_one_ho()
    {
        // Arrange
        int times = 1;

        // Act
        var result = Workshop.Shout(times);

        // Assert
        Assert.Equal("Ho", result);
    }

    [Fact]
    public void Zero_is_refused()
    {
        // Arrange
        int times = 0;

        // Act + Assert
        Assert.Throws<ArgumentOutOfRangeException>(() => Workshop.Shout(times));
    }
}
```

</details>

<details>
<summary>Lösningsförslag</summary>

```csharp
public static string Shout(int times)
{
    if (times <= 0)
        throw new ArgumentOutOfRangeException(nameof(times), "Tomten måste ropa minst en gång.");

    return string.Join(" ", Enumerable.Repeat("Ho", times));
}
```

</details>

---

## 🟢 Övning 2: Paketets volym

Skriv en metod `PackageVolume` som tar tre heltal: `width`, `height` och `depth`.

1. Om vi antar att jag ger **2, 3 och 4**, så vill jag att jag får **`24`** när jag anropar `PackageVolume`.
2. Om vi antar att jag ger **1, 1 och 1**, så vill jag att jag får **`1`** när jag anropar `PackageVolume`.
3. Om vi antar att **något av måtten är 0 eller negativt**, så vill jag att jag får ett **`ArgumentOutOfRangeException`** när jag anropar `PackageVolume`.

<details>
<summary>Tips</summary>

1. Tänk på hur man räknar ut volymen av en låda.
2. Kontrollera alla tre måtten **innan** du räknar.
3. `ArgumentOutOfRangeException.ThrowIfNegativeOrZero(width);` kastar felet åt dig om `width` är 0 eller mindre.

</details>

<details>
<summary>Testkod (AAA)</summary>

```csharp
public class PackageVolumeTests
{
    [Fact]
    public void Two_three_four_gives_24()
    {
        // Arrange
        int width = 2, height = 3, depth = 4;

        // Act
        var volume = Workshop.PackageVolume(width, height, depth);

        // Assert
        Assert.Equal(24, volume);
    }

    [Fact]
    public void One_one_one_gives_1()
    {
        // Arrange
        int width = 1, height = 1, depth = 1;

        // Act
        var volume = Workshop.PackageVolume(width, height, depth);

        // Assert
        Assert.Equal(1, volume);
    }

    [Fact]
    public void A_side_of_zero_is_refused()
    {
        // Arrange
        int width = 2, height = 0, depth = 4;

        // Act + Assert
        Assert.Throws<ArgumentOutOfRangeException>(
            () => Workshop.PackageVolume(width, height, depth));
    }
}
```

</details>

<details>
<summary>Lösningsförslag</summary>

```csharp
public static int PackageVolume(int width, int height, int depth)
{
    ArgumentOutOfRangeException.ThrowIfNegativeOrZero(width);
    ArgumentOutOfRangeException.ThrowIfNegativeOrZero(height);
    ArgumentOutOfRangeException.ThrowIfNegativeOrZero(depth);

    return width * height * depth;
}
```

</details>

---

## 🟡 Övning 3: Namnlappen

Skriv en metod `NameTag` som tar en text `name`.

1. Om vi antar att jag ger **`"tomte"`**, så vill jag att jag får **`"Tomte"`** när jag anropar `NameTag`.
2. Om vi antar att jag ger **`"  bo  "`** (med mellanslag runt), så vill jag att jag får **`"Bo"`** när jag anropar `NameTag`.
3. Om vi antar att jag ger **en tom text eller bara mellanslag**, så vill jag att jag får ett **`ArgumentException`** när jag anropar `NameTag`.

<details>
<summary>Tips</summary>

1. Kontrollera först att texten inte är tom eller bara blanksteg. `string.IsNullOrWhiteSpace` hjälper dig.
2. Ta bort mellanslagen runt texten med `Trim()` *innan* du gör något mer.
3. Första bokstaven blir stor med `char.ToUpper`, och resten av texten med `ToLower()`. Du kan plocka ut resten med `text[1..]`.

</details>

<details>
<summary>Testkod (AAA)</summary>

```csharp
public class NameTagTests
{
    [Fact]
    public void Lowercase_name_gets_a_capital()
    {
        // Arrange
        string name = "tomte";

        // Act
        var tag = Workshop.NameTag(name);

        // Assert
        Assert.Equal("Tomte", tag);
    }

    [Fact]
    public void Spaces_around_the_name_are_removed()
    {
        // Arrange
        string name = "  bo  ";

        // Act
        var tag = Workshop.NameTag(name);

        // Assert
        Assert.Equal("Bo", tag);
    }

    [Fact]
    public void Only_spaces_is_refused()
    {
        // Arrange
        string name = "   ";

        // Act + Assert
        Assert.Throws<ArgumentException>(() => Workshop.NameTag(name));
    }
}
```

</details>

<details>
<summary>Lösningsförslag</summary>

```csharp
public static string NameTag(string name)
{
    if (string.IsNullOrWhiteSpace(name))
        throw new ArgumentException("Namnlappen behöver ett namn.", nameof(name));

    var trimmed = name.Trim();
    return char.ToUpper(trimmed[0]) + trimmed[1..].ToLower();
}
```

</details>

---

## 🤔 Fundera efteråt

Tre exempel räcker inte för att *bevisa* att en metod är rätt. Kan du skriva en **fel** metod som ändå klarar alla tre testerna i någon övning? Prova!

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
