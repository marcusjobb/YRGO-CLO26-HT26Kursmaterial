# 🟡 Vad är fel med sprinten?

Tomten har en gammal anteckningsbok som heter *"Saker som gick fel i verkstaden"*. Där står åtta berättelser, och varje gång någon läser dem rynkar Tomten pannan och mumlar: *"Hmm. Vad var det egentligen som hände där?"*

Din uppgift är att vara **detektiv**. Du läser en kort berättelse, hittar vad som gått snett i Scrum, och föreslår en fix. Det är lite som att felsöka kod, fast det är ett team som har en bugg. 🔍

Inget fall har ett enda rätt svar. Det som räknas är att du kan peka på **vad** som är fel, **varför** det är ett problem, och **vad man kan prova**.

Bakgrund: [Scrum: roller, ritualer och varför testning trivs där](../notes/scrum_roller_och_ritualer.md) och [🗂️ Scrum: roller och ritualer](../lectures/11_scrum_roller_och_ritualer_marp.md).

---

## Mål

- Du kan känna igen vanliga Scrum-misstag.
- Du kan förklara *varför* de är problem (vilket syfte har ritualen?).
- Du kan föreslå en liten, snäll förbättring.

**Tid:** 40 till 50 minuter. Ta 4 till 5 minuter per fall.

**Format (diskussion):** *tänk själv 1 minut, prata två och två 3 minuter, dela i klassen.* Läraren väljer vilka fall som tas upp, eller slumpar.

---

## Så här gör du per fall

Skriv tre rader för varje fall:

```
Vad är fel:       ...
Varför är det ett problem:   ...
Förslag på fix:   ...
```

Det är *lite* svårare än att bara känna igen. Men det är också där man lär sig.

> **Obs:** De här fallen är inte "regler du måste kunna". De är **mönster** som riktiga team ofta hamnar i, och som man kan lära sig se.

---

## 🟡 Fall 1: Dailyn blir 45 minuter

Varje morgon klockan nio samlas nissarna. Kvist börjar berätta om hur han lagade släden. Sen börjar Pyssel prata om en idé till ett nytt leksakståg. Sen diskuteras en bugg i detalj. Efter 45 minuter är alla trötta, och ingen minns vad som sades.

<details>
<summary>Lösningsförslag</summary>

**Vad är fel:** Dailyn har blivit ett **problemlösningsmöte**. Den är tänkt som en snabb synk, högst 15 minuter.

**Varför det är ett problem:** Folk tappar fokus, de som inte är inblandade i diskussionen slösar tid, och dailyn får dåligt rykte.

**Förslag på fix:**
- Håll **tidsgräns** (Scrum Master tar tiden).
- Använd en "parkeringsplats": om något blir en längre diskussion skriver man upp det och tar det efteråt med de som berörs.
- Stå upp. Det sänker tiden mer än man tror.

**Det här brukar komma upp:** *"Men om en bugg är viktig?"* Då är det bra, men ta det **efter** dailyn med de det berör. Dailyns jobb är att *upptäcka* att något behöver prata om, inte att lösa det.

</details>

---

## 🟡 Fall 2: Product Owner finns aldrig

Tomten är Product Owner, men han är ofta ute med renarna eller sover på dagarna. Nissarna har tre frågor om vad en story egentligen betyder, men ingen svarar. De gissar. När Tomten kommer tillbaka på review säger han: *"Nej, det var inte det jag menade."*

<details>
<summary>Lösningsförslag</summary>

**Vad är fel:** Product Owner är **inte tillgänglig**. Teamet får bygga på gissningar.

**Varför det är ett problem:** Fel saker byggs, tid slösas, och teamet tappar motivation. Product Owner är *kundens röst* i teamet, och utan den blir det en lång väntan eller fel resultat.

**Förslag på fix:**
- Boka **fasta tider** när PO är nåbar, till exempel 15 minuter varje dag.
- Låt PO utse en **ställföreträdare** när hen är borta.
- Skriv **acceptanskriterier** i förväg, så att teamet inte behöver fråga lika ofta.
- Lyft det i retron: *"Vi fick vänta på svar tre gånger den här veckan."*

**Det här brukar komma upp:** *"Kan teamet bara gissa?"* Ibland, för små saker. Men det är bra att komma överens i förväg om *vilka* frågor man får gissa på.

</details>

---

## 🟡 Fall 3: Nissarna lägger till nytt mitt i sprinten

Dag tre i sprinten. Pyssel kommer på en cool idé: *"Vi borde lägga till ett bonusfönster i pepparkakshuset!"* De lägger till det. Dag fyra kommer en annan idé. Dag fem är sprinten överfull, och ingenting blir klart.

<details>
<summary>Lösningsförslag</summary>

**Vad är fel:** **Scope creep**. Nya saker läggs till mitt i sprinten utan att något tas bort.

**Varför det är ett problem:** Sprintmålet blir otydligt, teamet jobbar med för många saker samtidigt, och ingen kan lita på planen.

**Förslag på fix:**
- Nya idéer går **in i backloggen**, inte in i sprinten. De tas upp på nästa Planning.
- Om något är riktigt akut: Product Owner avgör, och **något annat tas bort** i utbyte.
- Skriv ett **sprintmål** som alla kan peka på: *"Bygga ett pepparkakshus som står upp."*

**Det här brukar komma upp:** *"Men om idén är jättebra?"* Då är den lika bra nästa vecka. Man förlorar sällan något på att vänta en sprint.

</details>

---

## 🟡 Fall 4: Ingen testar förrän sista dagen

Teamet bygger och bygger i nio dagar. På dag tio, sprintens sista, kommer någon på att *"Vi borde nog testa det här."* Då visar det sig att hälften av funktionerna inte fungerar tillsammans. Teamet jobbar hela natten.

<details>
<summary>Lösningsförslag</summary>

**Vad är fel:** **Testning ligger sist.** Det är samma fel som ett vattenfall: testet kommer när det är för sent att fixa lugnt.

**Varför det är ett problem:** Buggar upptäcks sent, rättningen är dyr, och sprinten slutar i stress. Det motsäger Scrums idé om att leverera något *färdigt* i varje sprint.

**Förslag på fix:**
- Skriv tester **under hela sprinten**, helst *innan* eller *medan* koden skrivs (tänk TDD från förra veckan).
- Låt "testat" ingå i **Definition of Done**: ett kort är inte klart förrän det är testat.
- Dela upp stories så att de blir **små** och kan testas var för sig.
- Ha **gröna tester varje dag**, inte bara på slutet.

**Det här brukar komma upp:** *"Men om testning tar för lång tid?"* Det gör det, men det tar *längre* tid i slutet. Små tester varje dag är billigare.

</details>

---

## 🟡 Fall 5: Retron ger aldrig förändring

Varje sprint har teamet en retro. Alla säger samma sak: *"Dailyn är för lång."* Alla nickar. Nästa sprint är dailyn lika lång. Nästa retro säger de samma sak igen. Så fortsätter det.

<details>
<summary>Lösningsförslag</summary>

**Vad är fel:** Retron leder inte till **handling**. Man pratar, men ingen gör något.

**Varför det är ett problem:** Teamet förlorar tron på ritualen. Till slut slutar folk ta den på allvar.

**Förslag på fix:**
- Välj **en enda sak** att ändra till nästa sprint (inte tio).
- Skriv den på ett papper och **sätt upp den synligt**.
- Utse en **ansvarig** som följer upp på nästa retro: *"Gjorde vi det vi sa?"*
- Börja varje retro med att titta på förra retrons beslut.

**Det här brukar komma upp:** *"Men om problemet inte beror på oss?"* Då kan Scrum Master ta det vidare. Hindret får ett hem, och det finns ett svar eller en förklaring till nästa retro.

</details>

---

## 🟡 Fall 6: Scrum Master är chef

Scrum Master på Tomtens verkstad kallar sig *"nisschefen"*. Hen bestämmer vem som gör vad, kollar när folk kommer och går, och säger: *"Det här ska ni göra idag."* Teamet slutar föreslå egna idéer.

<details>
<summary>Lösningsförslag</summary>

**Vad är fel:** Scrum Master beter sig som **projektledare/chef**. Rollen är en *tjänande ledare*, inte en befälhavare.

**Varför det är ett problem:** Teamet ska vara **självorganiserat**. När någon utifrån styr tappar de ansvar och motivation, och Scrum fungerar inte som det är tänkt.

**Förslag på fix:**
- Förtydliga rollen: Scrum Master *hjälper* teamet, tar bort hinder och ser till att processen följs.
- Låt teamet själva välja vem som gör vad, i Planning och i Daily.
- Prata om det i retron, helst med Scrum Master själv: *"Vad behöver du från oss för att kunna släppa kontrollen?"*

**Det här brukar komma upp:** *"Vem är då chefen?"* Det finns ingen "Scrum-chef". Team har fortfarande en vanlig linjechef i organisationen, men *i* Scrum är det teamet som avgör hur arbetet görs.

</details>

---

## 🟡 Fall 7: Alla stories är 13 poäng

Vid planeringen estimerar teamet 13 på nästan allt. *"Det är ju svårt allting."* Sprinten rymmer bara två stories, och ingen vet vilken som är viktigast. Efter en vecka är ingen klar.

<details>
<summary>Lösningsförslag</summary>

**Vad är fel:** **Storyn är för stor**, och estimatet 13 används som en gömma för osäkerhet.

**Varför det är ett problem:** 13 är en varning, inte ett normalt estimat. När allt är 13 går det inte att planera, prioritera eller mäta framsteg.

**Förslag på fix:**
- **Dela upp** stories i mindre bitar (se INVEST, bokstaven **S** för Small).
- Lägg tid på att prata igenom vad som är osäkert. Kanske behövs en **spike** (en liten undersökning).
- Använd en **referensstory** så att estimaten är relativa och konkreta.

**Det här brukar komma upp:** *"Kan man inte bara ha stora stories?"* Man kan, men man riskerar att aldrig bli klar i tid. Små stories ger tidigare feedback.

</details>

---

## 🟡 Fall 8: Definition of Done saknas

Pyssel säger att hans story är klar. Kvist öppnar den och märker att den inte har några tester. Tomten tycker att den ser fin ut men har aldrig sett den köras. Renskötaren undrar om det är dokumenterat. Alla har olika uppfattningar om vad *klar* betyder.

<details>
<summary>Lösningsförslag</summary>

**Vad är fel:** Teamet har ingen gemensam **Definition of Done**. Alla har sin egen bild av "klart".

**Varför det är ett problem:** Saker som är *nästan klara* hopar sig. Kvaliteten blir ojämn, och stories kommer tillbaka som buggar efteråt.

**Förslag på fix:**
- Skriv en **Definition of Done** tillsammans, som en lista med 4 till 6 punkter. Till exempel:
  - Koden är skriven och ihopslagen.
  - Alla tester är gröna.
  - Någon annan har läst koden.
  - Product Owner har sett den köra.
- Sätt upp den synligt (på tavlan, i README).
- Uppdatera den i retron när ni lär er mer.

**Det här brukar komma upp:** *"Ska DoD vara lika för alla stories?"* Ja, den gäller för alla. Det som skiljer storys åt är **acceptanskriterierna**.

</details>

---

## 🟡 Övning: Vilket fall känner du igen?

Efter att ni gått igenom fallen: skriv en eller två meningar om **vilket fall du känner igen från ett eget grupparbete eller en tidigare arbetsplats**. Vad hände, och vad hade du velat göra annorlunda? Du behöver inte nämna några namn.

<details>
<summary>Lösningsförslag</summary>

Det finns inget rätt svar. Vanliga svar:

- *Fall 3 (nytt mitt i sprinten)*, eftersom det är lätt att få bra idéer mitt i en uppgift.
- *Fall 4 (testar sist)*, eftersom många grupparbeten slutar i panik dagen före inlämning.
- *Fall 8 (ingen Definition of Done)*, eftersom ingen sagt vad "klart" är.

Poängen är att känna igen mönstret, inte hitta syndabockar.

</details>

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
