# 🟢 Diskussionsämnen: Scrum, stories, Gherkin och estimering

Tomtens verkstad har fått ett nytt problem. Nissarna jobbar hårt, men ingen vet längre vem som bestämmer vad, när något är klart eller varför renarna blev utan hö i tisdags. Tomten har ropat ihop alla vid pepparkaksbordet och säger: *"Vi pratar om det. Ingen svarar fel, men alla svarar något."* 🎅

Det här är en **samling** med 36 diskussionsämnen. Läraren (eller du själv) kan slumpa ett ämne i taget, så att vi aldrig fastnar i samma samtal två gånger. Det finns inga rätta svar. Det finns bara bra argument och sämre argument, och det är att lära sig skilja på dem som är poängen.

Bakgrund hittar du i [Scrum: roller, ritualer och varför testning trivs där](../notes/scrum_roller_och_ritualer.md), [User stories, use cases och Gherkin: från önskan till test](../notes/user_stories_use_cases_gherkin.md) och [Estimering och planning poker: gissa tillsammans, bli klokare](../notes/estimering_planning_poker.md). Du behöver inte ha läst dem för att prata, men det hjälper att ha dem i närheten.

---

## Så kör vi ett ämne

Varje ämne tar **ungefär 8 minuter** och följer samma tre steg:

1. **Tänk själv, 1 minut.** Skriv en mening på ett papper. Prata inte än.
2. **Prata två och två, 3 minuter.** Jämför era meningar. Håller ni med varandra? Varför, eller varför inte?
3. **Dela i klassen, resten.** Läraren frågar två eller tre par vad de kom fram till, och ställer **följdfrågan** som står under ämnet.

Så här slumpar du: tärning, `Random.Shared.Next(1, 37)` i en liten konsol, eller bara blunda och peka. Hoppa över ett ämne om det inte funkar för dagen. Det är helt okej.

Nivåer: 🟢 lätt att hoppa in i, 🟡 kräver lite eftertanke, 🔴 het. Börja gärna med gröna och jobba mot de röda när gruppen är varm.

> Små regler för samtalet: Lyssna klart. Säg "jag tänker att" i stället för "du har fel". Ingen behöver ha rätt, och ingen behöver ha åsikt om allt.

---

## Grupp A: Scrum och roller

**1. 🟢 Vem är kunden när du bygger en app till dig själv?**
Tomten skriver en app för sin egen önskelista. Är han då både kund, Product Owner och utvecklare?
*Följdfråga:* Vad händer med appen om samma person alltid får säga både "det här vill jag ha" och "det här är klart"?

**2. 🟢 Behöver ett team med tre personer en Scrum Master?**
Tre nissar bygger leksaker. Räcker det inte att alla "hjälps åt"?
*Följdfråga:* Vem tar tag i problemen som ingen har tid att ta tag i?

**3. 🟡 Ska en Scrum Master få vara med och koda?**
Nissen som är Scrum Master är också jättebra på att svetsa tåg. Ska hen få hjälpa till?
*Följdfråga:* Vad händer med rollen när sprinten är försenad och allt annat känns viktigare?

**4. 🟡 Är Product Owner en chef?**
Tomten bestämmer vad som är viktigast, men inte *hur* nissarna bygger. Är det en chef?
*Följdfråga:* Vem får säga nej till Tomten när han vill ha tre nya saker mitt i veckan?

**5. 🔴 Behöver man alla tre rollerna, eller är det bara pjäs?**
Plocka bort Product Owner, Scrum Master eller utvecklingsteamet. Vilken saknas minst, och vilken märker ni först att ni saknar?
*Följdfråga:* Kan en person fylla två roller? Vilka två går sämst ihop?

---

## Grupp B: Ritualer

**6. 🟢 Varför pratar man om gårdagen på en daily?**
Dagens fråga är "vad gjorde du igår?". Är det verkligen det viktiga, eller är det "vad står i vägen?"
*Följdfråga:* Hur skulle du själv vilja berätta om att du fastnat, utan att det känns pinsamt?

**7. 🟡 Är daily ett möte eller ett kontrollverktyg?**
Tomten står vid dörren med klocka och anteckningsblock. Var går gränsen mellan "vi synkar" och "jag övervakar dig"?
*Följdfråga:* Vem borde prata mest på en daily? Vem borde prata minst?

**8. 🟢 Vad är poängen med en sprint review?**
Nissarna visar upp det de byggt för Tomten. Varför inte bara skicka en fil?
*Följdfråga:* Vad är skillnaden mellan att *visa* något och att *rapportera* något?

**9. 🟡 Retro: vågar man säga vad man tycker?**
Nissen Kvist tycker att Tomten är för snabb med att ändra sig. Hur får man in det i retron utan att någon blir sårad?
*Följdfråga:* Vad gör ett team för att det ska kännas tryggt att säga något obekvämt?

**10. 🔴 Är sprintplaneringen ett löfte eller en gissning?**
Teamet lovar sex stories och klarar fyra. Svek de, eller var planen bara en kvalificerad gissning?
*Följdfråga:* Hur ska en Product Owner reagera för att nästa sprint ska bli *ärligare*, inte försiktigare?

---

## Grupp C: User stories

**11. 🟢 Vad är en bra user story?**
"Som barn vill jag skriva ett brev till Tomten så att jag får det jag önskar." Vad gör den bra, eller sämre?
*Följdfråga:* Vilken del av meningen kan man utelämna utan att historien blir obegriplig?

**12. 🟡 Hur testar man en user story som "Som användare vill jag att appen är snabb"?**
Vad betyder "snabb"? För vem? När?
*Följdfråga:* Hur skulle du skriva om den så att en tester faktiskt kunde säga ja eller nej?

**13. 🟡 Är en user story en kravspecifikation?**
Man säger att en story är "en inbjudan till ett samtal". Är det rimligt, eller är det en ursäkt för slarv?
*Följdfråga:* När är det *bra* att en story är kort, och när blir det farligt?

**14. 🔴 Vem får skriva stories: kunden, teamet, båda?**
Om bara Tomten skriver blir de lätt för tekniska i hans öron. Om nissarna skriver blir de lätt för tekniska i deras.
*Följdfråga:* Vad förlorar man om ingen utvecklare får vara med och skriva?

---

## Grupp D: Use cases

**15. 🟢 Berätta en vardagshändelse som ett use case.**
Beställa pizza, köpa biljett, boka tvättstugan. Vem är aktören och vad vill hen uppnå?
*Följdfråga:* Vad händer om något går fel på vägen? Hur många alternativa flöden hittar ni på en minut?

**16. 🟡 När är en user story för lite?**
En enkel story räcker för "lägg till i varukorgen". Men för "betala med faktura", med kreditkontroll och fel på tre ställen?
*Följdfråga:* Hur märker man att man borde ha skrivit ett use case i stället?

**17. 🔴 Är use cases gammaldags?**
Många säger att use cases hör till 1990-talet. Är det sant, eller används de bara under andra namn?
*Följdfråga:* Vilka delar av ett use case lever kvar i dagens team, även om ingen kallar dem så?

---

## Grupp E: Gherkin

**18. 🟢 Varför "Given, When, Then" och inte bara "den ska fungera"?**
*Följdfråga:* Vilket av de tre orden är svårast att skriva bra, tror ni?

**19. 🟡 Ska Gherkin skrivas av testare, utvecklare eller kund?**
*Följdfråga:* Vad händer när bara utvecklarna förstår scenarierna?

**20. 🟡 Hur många scenarion är lagom per story?**
En? Fem? Tjugo? Var tar det stopp?
*Följdfråga:* Hur vet man att man hittat de scenarion som *spelar roll*, och inte bara fler?

**21. 🔴 Är Gherkin ett test eller en dokumentation?**
Ett scenario kan köras automatiskt, men det kan också läsas av Tomten. Vilket av dem är det på riktigt?
*Följdfråga:* Vad hände med era egna kommentarer i koden förra gången ni ändrade något? Låg dokumentationen kvar?

---

## Grupp F: Estimering

**22. 🟢 Varför poäng i stället för timmar?**
*Följdfråga:* Om en story är 5 poäng för mig, är den 5 poäng för dig?

**23. 🟡 Varför har kortleken 1, 2, 3, 5, 8, 13 och inte 1, 2, 3, 4, 5, 6?**
*Följdfråga:* Vad säger det om hur säkra vi är när något är stort?

**24. 🟡 Chefen säger: "Det borde ta en dag, eller hur?"**
Vad svarar du, och varför är det så svårt att svara ärligt just då?
*Följdfråga:* Hur kan teamet skydda sin estimering utan att bli omöjliga att jobba med?

**25. 🔴 Är estimering slöseri med tid?**
Vissa team slutar helt och räknar bara antal färdiga stories. Är det smart eller naivt?
*Följdfråga:* Vad är det vi *egentligen* vill ha ut av en estimering?

---

## Grupp G: Team och kommunikation

**26. 🟢 Vad gör man när en nisse aldrig säger något på mötena?**
*Följdfråga:* Är tystnad alltid ett problem?

**27. 🟡 Remote eller på plats: vad blir svårare i Scrum?**
*Följdfråga:* Vilken ritual är känsligast för distans, och varför?

**28. 🟡 Tre personer vill olika. Vem bestämmer?**
Renskötaren vill ha snabb leverans, pepparkaksbagaren vill ha kvalitet, Tomten vill ha fler funktioner.
*Följdfråga:* Vilken roll i Scrum finns till just för att den här konflikten ska hanteras?

**29. 🔴 Kan ett team vara för snällt?**
Alla håller med alla, ingen säger emot, retron är "allt var bra".
*Följdfråga:* Vad förlorar man på en konflikt som aldrig kommer?

---

## Grupp H: Test och kvalitet i agila team

**30. 🟢 Vem testar i ett Scrum-team?**
Finns det en testare, eller testar alla?
*Följdfråga:* Hur skiljer sig "jag testade själv" från "någon annan testade det"?

**31. 🟡 Vad ska ingå i "Done"?**
Koden är skriven. Är den klar? Om testerna är gröna? Om någon annan har läst den?
*Följdfråga:* Vem avgör, och när får man ändra på det?

**32. 🟡 Ska man hinna testa *i* sprinten, eller i nästa?**
*Följdfråga:* Vad händer med buggar som hittas två veckor efter att något blev "klart"?

**33. 🔴 Får man släppa en story som inte har några tester om kunden är nöjd?**
*Följdfråga:* Vem betalar när det går sönder, och vem betalade för att det gick snabbt från början?

---

## Grupp I: AI i teamet

**34. 🟢 Kan en AI vara en i teamet?**
Den skriver kod och tester, men går inte på dailyn.
*Följdfråga:* Vilken roll i Scrum skulle du *aldrig* lämna till en AI?

**35. 🟡 Ska man låta en AI skriva user stories och acceptanskriterier?**
*Följdfråga:* Vad förlorar man om ingen människa har suttit och pratat med kunden först?

**36. 🔴 Vem ansvarar när AI-koden i sprinten har en bugg?**
*Följdfråga:* Ändrar det något i vad som ska ingå i Definition of Done?

---

<details>
<summary>Lösningsförslag</summary>

Det finns inga rätta svar här, men det finns saker som *brukar* komma upp. Använd dem som stöd, inte som en mall för vad studerande "borde" säga.

**Grupp A, Scrum och roller**
- *Det här brukar komma upp (1):* Att man lätt blir ofokuserad och "godkänner sig själv". Bra poäng: även en ensam utvecklare tjänar på att skriva ner *vad som är klart* innan hen börjar.
- *(2):* Rollerna är *ansvar*, inte personer. Tre personer kan dela på dem, men någon måste ha ansvar för processen och hindren. Det är Scrum Masters jobb.
- *(3):* Ja, det går, men det är en risk. Scrum Masters huvudjobb är att röja hinder. Kodar hen mycket slutar hen göra det. Många team låter Scrum Master koda lite, men aldrig på kritisk väg.
- *(4):* PO äger *vad* och *i vilken ordning*, inte *hur*. Hen är inte chef över teamet. Följdfrågan leder till backloggen som skydd: nytt kommer in i backloggen, inte mitt i sprinten.
- *(5):* Många säger Scrum Master, för att den är mest osynlig. Men utan en PO får teamet motstridiga order, och det märks snabbast. Poängen är att alla tre löser olika problem.

**Grupp B, Ritualer**
- *(6):* Daily handlar om *hinder* och *samordning*. "Igår" är bara ett sätt att komma igång. Bra uppföljning: "ett hinder jag har nu är..."
- *(7):* Gränsen är vem som *lyssnar* och *till vem man rapporterar*. Dailyn är teamets möte, inte chefens statusrapport. Om en chef är med ska hen lyssna, inte fråga.
- *(8):* Review handlar om *feedback i tid*. En fil går att ignorera, ett möte får frågor och nya idéer.
- *(9):* Fokusera på beteende ("planen ändrades tre gånger") och inte person. En skriftlig, anonym ruta först kan hjälpa.
- *(10):* Planen är en gissning, och det är *hela poängen* med att man lär sig. Ett team som blir bestraffat för missade planer börjar lägga in marginal och blir segare.

**Grupp C, User stories**
- *(11):* "Som X vill jag Y så att Z". Ofta tycker folk att *så att* är viktigast, eftersom det är där syftet står.
- *(12):* Man gör den *mätbar*. Exempel: "Sidan laddas på under 2 sekunder för 95 % av anropen på en vanlig 4G-anslutning". Det är en kvalitetskrav (icke-funktionellt), inte nödvändigtvis en story.
- *(13):* En story är en *påminnelse om ett samtal*. Kort är bra när teamet och kunden pratar ofta. Farligt när ingen har tid att fråga.
- *(14):* Bäst är båda. Kunden vet *varför*, teamet vet *vad som är svårt*. Utvecklare som inte får vara med missar ofta gränsfall.

**Grupp D, Use cases**
- *(15):* Aktör, mål, huvudflöde, alternativa flöden. Tänk "Tomten skickar en present, men renen är sjuk".
- *(16):* När det finns många steg, många aktörer eller många sätt det kan gå fel på. Då behövs ett strukturerat flöde.
- *(17):* Tekniken lever, men oftare som "acceptanskriterier" eller "flödesbeskrivningar". Det är bra att erkänna att namnet spelar mindre roll än innehållet.

**Grupp E, Gherkin**
- *(18):* Det tvingar oss att skriva *exempel* i stället för önskningar. "Given" är ofta svårast, för vi glömmer att beskriva utgångsläget.
- *(19):* Allihop. Det kallas ibland "tre amigos": kund, utvecklare, testare. Om bara utvecklare förstår är det inte längre ett gemensamt språk.
- *(20):* Oftast 3 till 6 per story. Ett för det glada flödet, resten för gränsfall. Fler än tio tyder på att storyn är för stor.
- *(21):* Båda, och det är styrkan. Men dokumentationen *dör* om scenariona inte körs. Därför är körbara scenarier bättre än ord i en wiki.

**Grupp F, Estimering**
- *(22):* Timmar är personliga och ger falsk säkerhet. Poäng är *relativa*, och kan dessutom mätas mot teamets egen takt (velocity).
- *(23):* Fibonacci: skillnaden mellan 8 och 9 är obetydlig, men mellan 8 och 13 är betydande. Ju större, desto osäkrare, och korten visar det.
- *(24):* Se även [🟢 Planning poker hos Tomten](planning_poker_tomten.md). Bra svar: "Det beror på vad som ingår i 'klart'. Kan vi prata om vad en dag innebär?" Poängen är att inte låta ett nummer från chefen ersätta teamets gissning.
- *(25):* NoEstimates-rörelsen finns på riktigt. Men för nybörjarteam är estimeringen ofta *samtalet* som är värdefullt, inte siffran.

**Grupp G, Team och kommunikation**
- *(26):* Tystnad kan vara trygghet eller otrygghet. Fråga i par eller skriftligt först.
- *(27):* Retron och dailyn. De bygger på små, spontana signaler som försvinner i video.
- *(28):* Product Owner avgör prioriteringen, men Scrum Master ser till att samtalet blir ordentligt. Poängen: Scrum har *inbyggda* roller för konflikter.
- *(29):* Ja. Ett team utan friktion lär sig inget. Bra retron har *minst en* sak som känns lite obekväm.

**Grupp H, Test och kvalitet**
- *(30):* Alla testar, men olika sorter. Utvecklaren skriver enhetstester (som förra veckan), och någon annan ser med nya ögon.
- *(31):* Se [🟡 Vad är fel med sprinten?](vad_ar_fel_med_sprinten.md), fall 8. Definition of Done ägs av teamet och revideras i retron.
- *(32):* *I* sprinten. Annars blir "klart" aldrig klart, och buggar flyttas till framtiden med ränta.
- *(33):* Det finns ingen enkel regel. Men många studerande inser själva att det är lätt att välja "snabbt nu" och dyrt att välja "snabbt sen".

**Grupp I, AI i teamet**
- *(34):* AI kan göra jobb, men tar inget ansvar. Många säger att Scrum Master och Product Owner är rollerna som kräver att vara en människa som lyssnar på andra människor.
- *(35):* Bra som *utkast*. Dåligt som ersättning för samtal. AI vet inte vad Tomten faktiskt sa i går.
- *(36):* Teamet. Ingen kan skylla på verktyget. Det kan bli en bra rad i Definition of Done: "AI-skriven kod är läst och förstådd av en människa".

</details>

<!-- nion-copyright -->
<sub>© 2025–2026 Nion Education. Alla rättigheter förbehållna. Fritt att läsa, men får inte användas av andra skolor eller utbildningsanordnare utan skriftligt tillstånd från Nion Education. Delar bygger på källor som anges i respektive dokument.</sub>
