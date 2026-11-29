---
marp: true
theme: nion-dark
paginate: true
footer: "© 2025–2026 Nion Education. Får inte användas av andra skolor utan tillstånd."
---

<!-- _class: title -->

# Kända algoritmer

**Sju recept som körs i din telefon varje dag**

---

## Innan vi börjar

Inget av det här kommer på tentan. Det är **bra att känna till**: du kommer att höra namnen på jobbet, och nu vet du vad de betyder.

Grunderna (Big O, linjärsökning, binärsökning, Bubble Sort) finns i [Algoritmer och komplexitet](../../01_trygg_start_oop/lectures/algoritmer_marp.md) från vecka 1.

---

## En algoritm är ett recept

Samma recept, olika storlek på kalaset:

- Kladdkaka till fyra: det går fint att röra för hand.
- Kladdkaka till fyrahundra: nu spelar receptet roll.

En algoritm som är snabb nog för tio rader kan vara för långsam för tio miljoner.

---

<!-- WOW-MOMENT: git bisect. 1 000 commits, buggen hittas på 10 försök. Fråga klassen först hur många försök de tror att det tar. -->

## Binärsökning: hitta buggen

Programmet fungerade i fredags. Nu är det trasigt. Det har kommit **1 000 commits** sedan dess.

Hur många commits måste du testa för att hitta den som förstörde allt?

---

## 10.

```
git bisect start
git bisect bad            # nu är det trasigt
git bisect good a1b2c3    # i fredags fungerade det
```

Git hoppar till mitten. Du testar och säger `good` eller `bad`. Halva högen försvinner varje gång.

```
1000 → 500 → 250 → 125 → 63 → 32 → 16 → 8 → 4 → 2 → 1
```

Binärsökning, inbyggd i ett verktyg du redan har.
_Minns du spelet "gissa ett tal mellan 1 och 100"?_

---

## Dijkstra: kortaste vägen

![bg right:40% contain](images/intro_kortaste_vagen.png)

Edsger Dijkstra, Nederländerna, 1956. Han har själv berättat att han kom på algoritmen på ungefär tjugo minuter, på en kaféterrass i Amsterdam, utan papper och penna.

**Problemet:** hitta den kortaste vägen från en plats till alla andra, när vägarna har olika längd.

---

## Dijkstra för hand

```
          8 min
  Hemma ────────── Station
    │                 │
  3 min             2 min
    │                 │
  Kafé ──────────── Skolan
          6 min
```

1. Börja hemma: avståndet är 0.
2. Titta på grannarna: Kafé 3, Station 8.
3. Ta den **närmaste** som inte är klar: Kafé (3). Därifrån till Skolan: 3 + 6 = 9.
4. Nästa närmaste: Station (8). Därifrån till Skolan: 8 + 2 = 10. Sämre än 9.
5. Kortaste vägen till Skolan: via Kafé, 9 minuter.

---

## Dijkstra i verkligheten

- **Internet:** routrar räknar fram vägen för dina paket. Protokollet OSPF bygger på Dijkstra.
- **Kartappar:** bygger på samma idé, med smartare varianter för att klara hela länder.
- **Spel:** fiender som hittar vägen till dig. Där används ofta **A\*** (1968), en Dijkstra som gissar åt vilket håll målet ligger.

---

## Jaccard: hur lika är två saker?

Paul Jaccard var botaniker. År 1901 jämförde han vilka växter som fanns i olika alpdalar.

```
Jaccard = gemensamma / alla tillsammans
```

| | Blommor som växer i dalen |
|---|---|
| Dal 1 | Edelweiss, alpros, fjällsippa |
| Dal 2 | Edelweiss, alpros, taklök |

Gemensamma: 2. Alla tillsammans: 4. **Jaccard = 2 / 4 = 0,5**

---

## Jaccard i verkligheten

- **"Kunder som köpte det här köpte också …"**
- **Dubbletter:** sökmotorer hittar nästan likadana sidor.
- **Plagiatkontroll:** hur många ordgrupper har två texter gemensamt?

```csharp
static double Jaccard(HashSet<string> a, HashSet<string> b)
{
    int common = a.Intersect(b).Count();
    int all = a.Union(b).Count();
    return all == 0 ? 0 : (double)common / all;
}
```

---

## Levenshtein: menade du …?

Vladimir Levenshtein, 1965. Hur många ändringar (lägg till, ta bort, byt) behövs för att gå från ett ord till ett annat?

```
kladdkaka → kladdkakka   1 ändring (en bokstav för mycket)
katt      → hatt         1 ändring (byt k mot h)
```

**I verkligheten:** stavningskontroll, "Menade du …" i sökrutan, sökningar som tål stavfel.

---

## Hashning: därför är Dictionary snabb

```csharp
var stock = new Dictionary<string, int>();
stock["kanelbulle"] = 12;
```

Nyckeln räknas om till ett tal, och talet säger var värdet ligger. Ingen behöver leta igenom listan. **O(1).**

**I verkligheten:** `Dictionary`, databasindex och lösenord. Ett lösenord sparas som en hash, aldrig i klartext.

---

## Quicksort och Array.Sort

Tony Hoare, omkring 1960. Välj ett element, lägg allt mindre till vänster och allt större till höger, och gör om samma sak på varje halva.

- Bubble Sort: O(n²)
- Quicksort: oftast O(n log n)

`Array.Sort` i .NET använder **IntroSort**: Quicksort som byter metod om det börjar gå dåligt. Du behöver aldrig skriva den själv, men nu vet du vad som händer.

---

## PageRank: Googles första idé

Larry Page och Sergey Brin, 1998.

> En sida är viktig om viktiga sidor länkar till den.

Varje länk är en röst. En röst från en sida som själv får många röster väger tyngre.

---

## Sju recept

| Algoritm | Löser | Du har använt den när du … |
|---|---|---|
| Binärsökning | Hitta snabbt i sorterat | … körde `git bisect` |
| Dijkstra | Kortaste vägen | … öppnade en kartapp |
| Jaccard | Hur lika | … fick ett tips på en film |
| Levenshtein | Hur olika två ord är | … fick "Menade du …" |
| Hashning | Slå upp direkt | … använde `Dictionary` |
| Quicksort | Sortera snabbt | … körde `Array.Sort` |
| PageRank | Vad är viktigast | … googlade |

---

## Summan av kardemumma

- Algoritmer är recept. Bra recept spelar roll när kalaset växer.
- Du behöver inte kunna dem utantill. Du ska känna igen problemet och veta att det finns ett färdigt recept.

**Proffsens tips:** innan du skriver en egen sökning eller sortering, kolla om .NET redan har den. Det har den nästan alltid.

---

## Prova själv

![bg right:35% fit](images/qr_algoritmer.png)

Alla sju algoritmerna finns som körbar kod, med kommentarer och testdata:

**github.com/marcusjobb/clo26-algoritmer**

```
git clone https://github.com/marcusjobb/clo26-algoritmer
cd clo26-algoritmer
dotnet run --project Algoritmer
```

- Låt datorn gissa ditt tal mellan 1 och 100.
- Skicka posten till Stockholm en snöig dag.
- Stava fel med flit och se vad Levenshtein föreslår.
