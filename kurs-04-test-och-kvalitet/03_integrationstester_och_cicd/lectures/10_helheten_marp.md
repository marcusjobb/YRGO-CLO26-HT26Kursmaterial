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

## Kvällen den 21 december

Verkstaden. Klockan är lite för mycket. Det doftar pepparkaka.

**Tomten:** Nissar! Är testerna gröna?

**Nisse Tjalle** (han har byggt vågen): Gröna som gran, chefen! Varje present vägs rätt.

**Nisse Kajsa** (hon har byggt släden): Gröna som gran! Släden räknar lasten perfekt.

**Tomten:** Då laddar vi släden! 🎅

---

## Lastningen

Tomten lägger upp en **nalle** och ett **tåg**. Två små saker.

Släden darrar. Släden suckar. Släden **vägrar lyfta**.

**Tomten:** Men... allt är ju grönt?!

**Nisse Kajsa:** Jag har testat släden fram och tillbaka!

**Nisse Tjalle:** Och jag har testat vågen!

![w:420 En nisse drar i släden, en annan skjuter, Tomten kliar sig i huvudet](images/slade_lyfter_inte.png)

---

## 🙋 Skrik om du kan svaret

Båda nissarna har **rätt** i sitt eget rum. Testerna är gröna.

Och ändå går det fel.

**Hur kan det vara möjligt?**

Tänk efter en minut. Skriv en gissning i chatten.

*Vi löser det före lunch. Men först ska ni höra om en rymdfarkost.* 🚀

---

## 🚀 23 september 1999

Det berättas om rymdsonden **Mars Climate Orbiter**.

- Uppskjuten i december 1998 av NASA
- Efter nio månader var den framme vid Mars
- Den skulle sätta sig i en bana runt planeten
- Motorn tändes. Sedan hördes **ingenting mer**

![w:420 En liten rymdsond som flyger för lågt förbi en röd planet](images/mars_orbiter_serie.png)

<!-- Källor (kontrollerade med WebSearch 2026-12-15): uppskjuten 11 dec 1998 (NASA Lessons Learned, https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf), motorn tändes och signalen försvann 23 sep 1999 (https://nssdc.gsfc.nasa.gov/planetary/news/mco_19990923.html). "Nio månader" = 11 dec 1998 till 23 sep 1999, räknat av mig. -->

---

## 🔍 Vad hade hänt?

Två team hade byggt varje sin del. Ett i Colorado, ett i Kalifornien.

Båda delarna testades. Båda delarna fungerade **var för sig**.

Ett program räknade ut hur hårt motorerna sköt på. Ett annat program tog emot siffrorna och använde dem för att styra.

**Men de pratade olika enheter.**

*Vad tror ni? Svar på nästa bild.*

<!-- Källa: MCO Mishap Investigation Board, Phase I report, 10 nov 1999 (https://www.dcs.gla.ac.uk/~johnson/Mars/MCO_report.pdf) och NASA:s pressmeddelande (https://nssdc.gsfc.nasa.gov/planetary/text/mco_pr_19991110.txt). Colorado = Lockheed Martin, Kalifornien = JPL:s navigeringsteam (https://www.jpl.nasa.gov/news/mars-climate-orbiter-team-finds-likely-cause-of-loss/). -->

---

<!-- WOW-MOMENT: Två delar som var rätt var för sig blev fel tillsammans. Mars Climate Orbiter (pund-sekunder mot newton-sekunder) och Tomtens släde (gram mot kilo) är samma fel. Berättelsen byggs: förväntan (alla tester gröna), det vanliga (varje del testad), höj insatsen (en rymdsond), twist (enheterna), låt det landa (samma fel i verkstaden). -->

## 💥 Svaret

Ett program räknade i **pund-kraftsekunder** (engelska enheter).

Det andra förväntade sig **newtonsekunder** (metriska enheter).

Siffrorna gick över gränsen utan att någon ropade. Felet blev en faktor **4,45**.

Sonden kom för nära Mars och gick förlorad.

![w:380 Mätsticka och måttband som svävar i rymden bredvid en liten rymdsond](images/mars_orbiter_serie.png)

<!-- Källor: "Small Forces"-filen gav utdata i engelska enheter (pound-force seconds) medan navigeringen väntade metriska (newton-seconds), faktor 4,45 = omräkningsfaktorn mellan pound-force och newton. MCO Phase I report (https://www.dcs.gla.ac.uk/~johnson/Mars/MCO_report.pdf), JPL (https://www.jpl.nasa.gov/news/mars-climate-orbiter-team-finds-likely-cause-of-loss/). Ingen kostnadssiffra anges här: den gick inte att belägga hos NASA. -->

---

## 🛷 Och i Tomtens verkstad?

**Nisse Tjalle:** Min våg mäter i **gram**. En nalle väger 450.

**Nisse Kajsa:** Min släde räknar i **kilo**. Max 500.

Tjalles våg skickar `450`. Kajsas släde tror att det är 450 **kilo**.

Nalle plus tåg blir "1 650 kilo" på ett ögonblick. Släden bromsar.

![w:440 Två nissar i olika rum som skickar ett paket genom en lucka och missförstår varandra](images/tva_rum_en_vag.png)

---

## Varje del är rätt

| Del | Testad? | Resultat |
|---|---|---|
| Vågen (gram) | ✅ ja | grönt |
| Släden (kilo) | ✅ ja | grönt |
| **Vågen + släden tillsammans** | ❌ nej | 💥 |

Felet bor **inte i en del**. Det bor i **skarven**.

Enhetstest = "är varje del rätt?"
**Integrationstest = "förstår delarna varandra?"**

---

## 🎤 Citat för dagen

> **"I Knew You Were Trouble"**
> Taylor Swift, *Red* (2012)

Så säger Tomten om en bugg som sitter i skarven mellan två gröna delar. 😅

![w:360 En spindel som klättrar ner i taket](images/spindel_klattrar_ner.png)

<!-- Källa: låttiteln "I Knew You Were Trouble", Taylor Swift, album Red 2012, singel till radio 27 nov 2012 (kontrollerad med WebSearch, Wikipedia: https://en.wikipedia.org/wiki/I_Knew_You_Were_Trouble). Bara titeln citeras, ingen låttext. -->

---

## Hur hittar man skarvarna?

Fyra frågor att ställa **varje gång två delar möts**:

1. Vilken **enhet** pratar vi? (gram, kilo, sekunder, millisekunder)
2. Vilket **format**? (text, datum, JSON)
3. Vem **äger** felet om något saknas?
4. Vad händer när den andra delen **svarar fel**?

Skriv enheten i **namnet**: `WeightInGrams`, inte `Weight`.

---

## 🍰 Marcus tips

Du smakar på varje ingrediens: sockret är sött, mjölet är mjöl. Allt grönt!

Men du kan **inte** veta att kladdkakan är god förrän du har **gräddat den** och smakat. Kanske stod "salt" på sockerburken.

Ingrediensen var rätt. **Kakan** var fel.

Enhetstesten smakar på ingredienserna. Integrationstestet smakar på kakan. Du behöver båda.

![w:340 En nisse som provsmakar kladdkaksmet](images/nisse_lon.png)

---

## 🧠 Fundera själv

Titta på er egen chatbox (Inlämning 1):

- Vilka **två delar** pratar med varandra?
- Vad skickar den ena? Vad **tror** den andra att den får?
- Skriv ner **en skarv** där det kan gå fel.

Nästa föreläsning: **testpyramiden**. Hur många tester av varje sort behöver vi egentligen? 🔺
