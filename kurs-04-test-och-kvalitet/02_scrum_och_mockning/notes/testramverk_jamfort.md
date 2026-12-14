# Testramverk och mock-bibliotek: en snabb jämförelse

> Kort och praktiskt. Du behöver inte lära dig alla, bara känna igen dem. **Vi använder xUnit och NSubstitute** i kursen.

På jobbet kommer du möta olika verktyg beroende på vad teamet valde för några år sedan. Grundidén är densamma överallt: arrangera, agera, kontrollera (AAA). Det är bara namnen som skiljer.

---

## Del 1: testramverk (kör testerna)

De tre vanliga i C# heter **xUnit**, **NUnit** och **MSTest**.

| Det du gör | xUnit | NUnit | MSTest |
|---|---|---|---|
| markera ett test | `[Fact]` | `[Test]` | `[TestMethod]` |
| test med flera värden | `[Theory]` + `[InlineData(...)]` | `[TestCase(...)]` | `[DataRow(...)]` |
| markera testklassen | behövs inte | `[TestFixture]` (valfri i nyare versioner) | `[TestClass]` |
| kolla likhet | `Assert.Equal(förväntat, faktiskt)` | `Assert.That(faktiskt, Is.EqualTo(förväntat))` | `Assert.AreEqual(förväntat, faktiskt)` |
| kolla att fel kastas | `Assert.Throws<T>(...)` | `Assert.Throws<T>(...)` | `Assert.ThrowsExactly<T>(...)` (äldre versioner: `ThrowsException<T>`) |

Samma test i tre dialekter:

```csharp
// xUnit
[Fact]
public void IsOnNiceList_FiveGoodDeeds_ReturnsTrue()
{
    Assert.True(Helper.IsOnNiceList(5));
}

// NUnit
[Test]
public void IsOnNiceList_FiveGoodDeeds_ReturnsTrue()
{
    Assert.That(Helper.IsOnNiceList(5), Is.True);
}

// MSTest
[TestMethod]
public void IsOnNiceList_FiveGoodDeeds_ReturnsTrue()
{
    Assert.IsTrue(Helper.IsOnNiceList(5));
}
```

**Vilket ska du välja?** För ett nytt .NET-projekt är xUnit ett vanligt val och det är det vi använder, så ni kan följa med i alla övningar. Kan du ett av dem är steget till de andra litet: byt attributen, byt `Assert`-raderna.

*Proffsens tips: går du in i ett befintligt projekt, använd det som redan finns. Ett team med tre testramverk blandat är värre än vilket som helst av dem.*

---

## Del 2: mock-bibliotek (bygger låtsas-objekt)

De två du oftast stöter på heter **NSubstitute** och **Moq**.

| Det du gör | NSubstitute | Moq |
|---|---|---|
| skapa låtsas-objekt | `var c = Substitute.For<IChatClient>();` | `var mock = new Mock<IChatClient>();` |
| bestämma svaret | `c.AskAsync(Arg.Any<string>()).Returns("Ho ho ho!");` | `mock.Setup(x => x.AskAsync(It.IsAny<string>())).ReturnsAsync("Ho ho ho!");` |
| få objektet att använda | `new SantaChatService(c)` | `new SantaChatService(mock.Object)` |
| kolla att det anropades | `await c.Received(1).AskAsync(Arg.Any<string>());` | `mock.Verify(x => x.AskAsync(It.IsAny<string>()), Times.Once);` |

Skillnaden du märker direkt: **NSubstitute läses som vanlig kod** (du anropar metoden och säger vad den ska svara). **Moq använder lambda-uttryck** (`x => x.AskAsync(...)`) och ett extra `.Object`-steg.

Det är en smaksak. Vi valde NSubstitute för att det är kortare att läsa, och för att ni slipper lambdorna när ni just lär er idén.

---

## Så minns du det

| Ord du ser | Betyder |
|---|---|
| `Fact`, `Test`, `TestMethod` | "det här är ett test" |
| `Theory`, `TestCase`, `DataRow` | "kör samma test med flera värden" |
| `Substitute.For<T>()`, `new Mock<T>()` | "gör ett låtsas-objekt av interfacet T" |
| `Returns`, `Setup...Returns` | "säg vad låtsas-objektet ska svara" |
| `Received`, `Verify` | "kolla att det blev anropat" |

Och kom ihåg att ett mock-bibliotek bara kan göra låtsas-objekt av **interface** (och av klasser med `virtual`-metoder). Det är därför vi först gör koden testbar med ett interface, och sedan mockar. Se `interface_mockning_och_di.md`.

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
