# Vad kan gå fel? En checklista för gränsfall

> Den här texten hör ihop med föreläsningen *Vad kan gå fel?* (`../lectures/12_vad_kan_ga_fel_marp.md`) och koden i `../examples/jultomten_live_kod_och_tester.md`.

En metod som fungerar med "vanliga" värden är inte färdig. Den är färdig när du vet vad som händer med **de ovanliga**. Tomten lär sig det varje julafton: en spindel dyker upp, och den dyker alltid upp i en bil som du inte hade kollat. 🕷️

Frågan du ställer till varje metod är alltid densamma:

> **Vad kan jag skicka in som får den att gå sönder?**

Och sedan: **metod → vad kan gå fel? → rött test → patch → grönt.**

---

## Checklistan

Gå igenom varje parameter, en i taget.

| Typ | Testa alltid |
|---|---|
| `string` | `null`, `""`, `"   "` (bara mellanslag), konstig text |
| array eller lista | `null`, tom lista, för kort lista, index `-1` |
| tal | `0`, negativt, väldigt stort, exakt på en gräns |
| text som ska bli tal | bokstäver, decimaler, tom text, för stort tal |

## Gränsvärden: där regeln slår på

Har metoden en regel som "minst 2 tecken" eller "över 40 timmar" ska du testa **på varje sida om gränsen**:

| Regel | Testa |
|---|---|
| minst 2 tecken | `"X"` (1 tecken) och `"Bo"` (2 tecken) |
| över 40 timmar är övertid | `40` och `41` |
| ålder 0–17 | `-1`, `0`, `17` och `18` |

Det är där `>` byts mot `>=` utan att någon märker det. Tester mitt i intervallet (som `35` eller `38`) fångar ingenting som `0` och `40` inte redan fångar.

## Vakter (guard clauses)

En **vakt** är en `if` allra först i metoden som stoppar dåliga värden innan de gör skada:

```csharp
public static bool IsValidChildName(string? name)
{
    if (string.IsNullOrWhiteSpace(name))
        return false;

    return name.Trim().Length >= 2;
}
```

- `string?` säger ärligt att `null` kan komma in.
- `string.IsNullOrWhiteSpace` fångar `null`, `""` och `"   "` på en gång. (`string.IsNullOrEmpty` fångar inte mellanslag.)
- Vakten kommer **före** `.Trim()`, annars kraschar det på `null`.

## Tre sätt att svara på dåliga värden

| Sätt | När | Exempel |
|---|---|---|
| **Kasta ett tydligt fel** | Anroparen har gjort fel och ska få veta det | `ArgumentOutOfRangeException` när antalet renar är `0` |
| **Returnera ett "nej"** | Dåliga värden är en förväntad sak | `false` från `IsValidChildName` |
| **Returnera `null` eller `int?`** | Texten kanske inte går att göra om till ett tal | `TryParse` som ger `null` om det inte är en ålder |

Det är **du** som bestämmer vilket, och testet skriver ner beslutet. Att kasta ett eget fel *är* att hantera felet: du säger vad som är fel, i stället för att låta koden krascha djupare ner.

## Testa att det blir ett fel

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

`Assert.Throws<T>` är grönt bara om **precis den sortens fel** kastas. Får du `DivideByZeroException` i stället är testet rött, och det är precis tipset du behövde.

## Fem fällor värda att känna igen

1. **`null` som ingen tänkt på:** `name.Length` kraschar. Vakten löser det.
2. **Heltalsdivision:** `10 / 3` ger `3`, resten försvinner tyst. Resten får du med `%`.
3. **Index utanför:** `bag[2]` i en säck med två presenter, eller `bag[-1]`.
4. **Text som inte är ett tal:** `int.Parse("sju")` kraschar. `int.TryParse` kraschar aldrig.
5. **Siffror som är rätt men orimliga:** `-5` år eller `-3` renar. Koden räknar glatt, men verkligheten håller inte med.

## Ett exempel från början till slut

Så här kan det se ut när du jagar fällor i en liten metod:

```csharp
public static string FirstLetterOfWish(string wish)
{
    return wish[0].ToString().ToUpper();
}
```

1. **Vad kan gå fel?** `null` ger `NullReferenceException`. `""` ger `IndexOutOfRangeException`.
2. **Rött test:** skriv ett test som skickar in `null` och förväntar sig `""`. Det blir rött.
3. **Patch:**

   ```csharp
   public static string FirstLetterOfWish(string? wish)
   {
       if (string.IsNullOrWhiteSpace(wish))
           return "";

       return wish.Trim()[0].ToString().ToUpper();
   }
   ```

4. **Grönt.** Kör alla tester, så att du ser att inget annat gick sönder.

## Öva själv

- Torsdag: 🥨 *Pepparkaksbageriet* (`../exercises/tdd_pepparkaksbageriet.md`), där du tränar gränsvärden i TDD.
- Fredag: 🕵️ *Gissa metoden, sida 3* (`../exercises/gissa_metoden_3.md`), där fällorna är knepigare.

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
