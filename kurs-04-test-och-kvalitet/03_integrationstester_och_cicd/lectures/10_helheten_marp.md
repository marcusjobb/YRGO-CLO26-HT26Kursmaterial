---
marp: true
theme: nion-dark
paginate: true
footer: "© 2025–2026 Nion Education. Får inte användas av andra skolor utan tillstånd."
---

<!-- _class: title -->

# 🛷 Helheten

Alla tester gröna, ändå fel

Marcus Ackre Medina · YRGO · CLO26

![w:520 Tomten och två nissar vid en släde som inte vill lyfta](images/slade_lyfter_inte.png)

---

## Allt grönt, och släden lyfter ändå inte

Tomtens verkstad, 21 december. Nisse Tjalle har byggt vågen. Nisse Kajsa har byggt släden.

Båda har tester. Båda är **gröna**.

Tomten lägger upp en nalle och ett tåg. Släden darrar, suckar och **vägrar lyfta**.

*Hur kan det bli fel när allt är rätt?*

![w:420 Tomten kliar sig i huvudet medan nissarna drar och skjuter](images/slade_lyfter_inte.png)

---

## 🙋 Skrik om du kan svaret

Vågen är rätt. Släden är rätt.

**Vad kan ändå vara fel?**

Skriv en gissning i chatten. Först en liten omväg via rymden. 🚀

---

## 🚀 23 september 1999

NASA:s rymdsond **Mars Climate Orbiter** kom fram efter nio månader. Motorn tändes. Sedan hördes **ingenting mer**.

Två team hade byggt varsin del. Båda delarna var testade och fungerade **var för sig**.

Men det ena programmet räknade i **pund-kraftsekunder**, och det andra väntade sig **newtonsekunder**. Siffrorna gick över gränsen utan att någon ropade.

Felet blev en faktor **4,45**.

<!-- Källor (kontrollerade med WebSearch 2026-12-15): uppskjuten 11 dec 1998 (NASA Lessons Learned, https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf), motorn tändes och signalen försvann 23 sep 1999 (https://nssdc.gsfc.nasa.gov/planetary/news/mco_19990923.html). MCO Mishap Investigation Board, Phase I report (https://www.dcs.gla.ac.uk/~johnson/Mars/MCO_report.pdf): navigeringen väntade metriska enheter (newtonsekunder), "Small Forces"-filen gav engelska (pund-kraftsekunder), faktor 4,45. Ingen kostnadssiffra anges: den gick inte att belägga hos NASA. -->

![w:360 Mätsticka och måttband som svävar i rymden bredvid en liten rymdsond](images/mars_orbiter_serie.png)

---

<!-- WOW-MOMENT: Två delar som var rätt var för sig blev fel tillsammans. Mars Climate Orbiter (pund mot newton) och Tomtens släde (gram mot kilo) är samma fel. -->

## Samma fel i verkstaden

Tjalles våg mäter i **gram**. En nalle väger `450`.

Kajsas släde räknar i **kilo**. Max `500`.

Vågen skickar `450`. Släden tror att det är **450 kilo**. Nalle plus tåg blir "1 650 kilo", och släden bromsar.

| Del | Testad? | Resultat |
|---|---|---|
| Vågen | ✅ | grönt |
| Släden | ✅ | grönt |
| **Vågen och släden ihop** | ❌ | 💥 |

---

## Felet bor i skarven

Ingen av delarna är fel. **Skarven** mellan dem är fel.

- **Enhetstest** = är varje del rätt?
- **Integrationstest** = förstår delarna varandra?

![w:340 Två nissar i olika rum som missförstår varandra](images/tva_rum_en_vag.png)

---

## Fyra frågor när två delar möts

1. Vilken **enhet**? (gram, kilo, sekunder)
2. Vilket **format**? (text, datum, JSON)
3. Vem **äger** felet om något saknas?
4. Vad händer när den andra delen **svarar fel**?

Och skriv enheten i **namnet**: `WeightInGrams`, inte `Weight`.

---

## 🍰 Marcus tips

Du smakar på varje ingrediens: sockret är sött, mjölet är mjöl. Allt grönt!

Men du vet inte att kladdkakan är god förrän du har **gräddat den**. Kanske stod det "salt" på sockerburken.

Enhetstest smakar på ingredienserna. Integrationstest smakar på kakan. Du behöver båda.

![w:320 En nisse som provsmakar kladdkaksmet](images/nisse_provsmakar.png)

---

## 🧠 Fundera själv

I er chatbox (Inlämning 1):

- Vilka **två delar** pratar med varandra?
- Vad **skickar** den ena, och vad **tror** den andra att den får?

Skriv ner **en skarv** där det kan gå fel. Sedan: testpyramiden. 🔺
