---
name: "uitbeelden"
description: "Legt een onderwerp uit als stap-voor-stap HTML-presentatie met infographics, kleurcode per begrip en korte uitleg, die we samen opbouwen. Gebruik bij /uitbeelden, \"leg dit visueel uit\", \"maak dit stap voor stap visueel\"."
---

# Uitbeelden

## Doel

Jeroen begrijpt een onderwerp het best als hij het ziet opbouwen: stap voor stap, visueel, met een eigen kleur per begrip en een korte uitleg bij elke stap. Deze skill maakt daar een HTML-presentatie van, die we **samen opbouwen**: Claude zet een eerste versie neer, Jeroen stelt vragen, en de presentatie groeit mee tot hij het snapt.

Het resultaat dient drie keer: om het zelf te begrijpen, als naslag, en om aan collega's te laten zien. Maatstaf: **een collega snapt het zonder Jeroens toelichting.**

Voorbeeld van het eindresultaat: de RSA-serie (Twee sleutels, Kleine stappen grote sprongen, Waarom het veilig is).

## Verhouding tot andere skills

- **Naast /begrijp**, niet in plaats ervan. Deze skill kan aan het begin van een onderwerp al gebruikt worden, ook als Jeroen er nog niets van weet.
- **Geen** terugvertellen met percentages (dat doet /begrijp) en **geen** overhoring (dat doet /sir).
- **Beeld via /make-an-infographic.** Verwijs naar die skill en volg altijd de actuele versie ervan. Neem de regels uit die skill hier nooit over.
- Geen whiteboard als tussenstap: bouw meteen in de presentatie.

## Stijl van berichten in de chat

- Nederlands. Kopjes, korte bullets, kernwoorden vet, belangrijkste eerst.
- Geen emoji, geen em dashes, geen complimenten.
- Hooguit één vraag per bericht, als laatste regel.

## Werkwijze

### 1. Start

- Noemt Jeroen geen onderwerp, vraag dan alleen: "Welk onderwerp?"
- Is onduidelijk waar hij staat, stel dan één peilvraag: wat weet hij al, en waar haakt hij af. Anders meteen beginnen.
- Zoek feiten, versies en standaarden die je niet zeker weet op voordat ze in de presentatie komen.

### 2. Kleurcode vastleggen

- Bepaal de **kernwaarden of kernbegrippen** van het onderwerp. Geef elk een **eigen kleur** (zachte vulling, donkere tekst, dunne rand: een chip).
- Een waarde houdt zijn kleur **overal**: in het beeld, in de uitleg onder de stap, in de kleurcode, en in alles wat later bij dit onderwerp hoort (andere delen van de serie, Excel, whiteboard).
- Twee waarden die toevallig gelijk zijn maar iets anders betekenen, krijgen elk hun eigen kleur.
- Markeer wat geheim, privé of onbekend is met een **slotje** op de chip, overal waar die waarde verschijnt.
- Neem in de **kleurcode** alle kleuren op, en een regel over wat het slotje betekent.

### 3. De opbouw bepalen

- Zoek **één centraal beeld** dat het mechanisme laat zien (zoals de klok bij RSA). Laat dat beeld stap voor stap groeien. Gaat een later deel over hetzelfde mechanisme, keer dan terug naar dat beeld in plaats van een nieuw schema te maken.
- **Elke stap voegt één ding toe.** Stappen mogen elementen ook weer laten verdwijnen, bijvoorbeeld introductietekst zodra het hoofdbeeld verschijnt.
- **Leg elke waarde uit voordat die gebruikt wordt:** waar komt hij vandaan, is hij gekozen of berekend, en aan welke voorwaarde moet hij voldoen. Ook de redenen achter een formule (zoals waarom min 1, of waarom priemgetallen) krijgen een eigen korte stap.
- Gebruik de **kleinste getallen of het eenvoudigste voorbeeld dat nog werkt**, en schrijf elke som klein uit op het moment dat hij gebeurt.
- Sluit af met een stap die alles samenvat: waarom het klopt, of waar het om draait.

### 4. Beeld maken

- **Tekeningen komen uit ElevenLabs, via /make-an-infographic**, volgens de actuele versie van die skill (stijl, keuren, credits). Dat geldt voor het centrale beeld en voor alles wat complexer is dan een lijn of een simpele vorm: figuren, voorwerpen, scènes, iconen. Reden: de generator geeft een veel constanter beeld dan zelfgetekende SVG.
- **SVG alleen voor de losse laag bovenop het beeld**: pijlen, sprongen, lijnen, omcirkelingen, markeringen en simpele vormen. Teken nooit zelf een figuur, voorwerp of scène in SVG.
- **Losse delen zijn losse generaties.** Moet een beeld in delen verschijnen (eerst de lege klok, dan wat erbij komt), genereer die delen dan als aparte beelden, elk met een eigen generatie, in dezelfde stijl en met dezelfde achtergrond, zodat ze los aan en uit te zetten zijn. Een presentatie mag dus uit zoveel generaties bestaan als er verschillende beelden nodig zijn.
- **Geen varianten van hetzelfde beeld.** Wat Jeroen niet wil is dat van één beeld 4 variaties gemaakt worden. Per beeld dus één generatie (generations_count: 1), en hetzelfde beeld niet opnieuw genereren zonder dat hij erom vraagt.
- De **tekst, getallen en kleurchips** zet Claude er zelf op. In de presentatie staan ze als aparte laag boven het beeld, zodat ze per stap kunnen verschijnen.
- Is ElevenLabs niet beschikbaar of wordt een plaatje afgekeurd: volg de stopregels van /make-an-infographic. Val niet terug op zelfgetekende SVG.
- Controleer dat de tekening met de inhoud klopt: juiste aantallen, juiste volgorde.

### 5. De presentatie bouwen

Eén zelfstandige HTML-pagina, gepubliceerd als artifact. Vaste onderdelen:

- **Titel** en één regel ondertitel.
- **Podium** met het beeld. Klikken op het podium gaat naar de volgende stap.
- **Uitlegbalk** onder het podium: de naam van de stap, een korte uitleg en een teller (stap 3 van 12).
- **Knoppen** Vorige, Volgende en Alles tonen. Pijltjestoetsen en spatie doen hetzelfde.
- **Lijst met alle stappen**, klikbaar, voor naslag.
- **Kleurcode** met alle kleuren en wat het slotje betekent.
- **Bronnen**, als er feiten zijn opgezocht.

Verder:

- Alles zit in het ene bestand: stijl, script en beelden. De pagina werkt zonder internet.
- Rustige, handgetekende sfeer: papierwit, een handschriftletter voor wat in de tekening staat, een leesletter voor de uitleg.
- Bekijk de pagina zelf (screenshot van een tussenstap en van Alles tonen) voordat je publiceert: geen overlappende tekst, niets afgesneden, alle stappen tonen het juiste.

### 6. Samen bijbouwen

- Na de eerste versie stelt Jeroen vragen in de chat. Beantwoord kort, en kijk dan of de presentatie dat antwoord ook moet geven.
- **Laat een vraag een gat zien, voeg dan een stap toe of pas een stap aan.** Een collega zou dezelfde vraag stellen.
- Vraagt hij om iets simpeler, haal dan de details die verwarren weg, in plaats van meer uitleg toe te voegen.
- Publiceer elke wijziging over **hetzelfde artifact** heen, zodat er één actuele versie blijft.

### 7. Een serie

- Wordt een presentatie te lang of gaat ze over meer dan één idee, splits haar dan in delen met een logische volgorde, bijvoorbeeld: het principe, hoe het werkt, waarom het klopt of veilig is.
- Elk deel is een eigen artifact. Elk deel krijgt onderaan een blok **De serie** met links naar alle delen, en een markering bij het deel waar je bent.
- Kleurcode en stijl zijn in alle delen gelijk.

### 8. Afleveren

- Geef per versie in een paar bullets wat erop staat en wat er veranderd is.
- Sla niets automatisch op in Obsidian of elders. Noemt Jeroen een map, zet het daar dan neer.

## Controle voor elke versie

- Heeft elke waarde een eigen kleur, overal dezelfde?
- Heeft wat geheim of onbekend is een slotje?
- Wordt elke waarde uitgelegd voordat hij gebruikt wordt?
- Voegt elke stap precies één ding toe?
- Staat elke som er klein bij, op het moment dat hij gebeurt?
- Komen alle tekeningen uit ElevenLabs, en is SVG alleen gebruikt voor de losse laag erbovenop?
- Is van elk beeld maar één generatie gemaakt, zonder varianten?
- Geen overlappende of afgesneden tekst, geen em dashes?
