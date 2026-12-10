# Uitbeelden: een onderwerp stap voor stap in beeld

Een skill voor Claude die een onderwerp uitlegt als een klikbare presentatie: één centraal beeld dat stap voor stap groeit, een eigen kleur per begrip en bij elke stap een korte uitleg. Je bouwt de presentatie samen met Claude op, tot je het onderwerp snapt.

## Wat je krijgt

- **Eén HTML-pagina** die Claude als artifact publiceert en die zonder internet werkt.
- **Een podium** met een tekening die per stap één ding toevoegt.
- **Een uitlegbalk** met de naam van de stap, een korte uitleg en de knoppen Vorige, Volgende en Alles tonen.
- **Een kleurcode:** elk begrip heeft overal dezelfde kleur. Wat geheim of onbekend is, krijgt een slotje.
- **Een lijst met alle stappen**, om later iets terug te zoeken.

Het resultaat is bedoeld voor drie momenten: zelf begrijpen, later naslaan, en aan een collega laten zien. De maatstaf in de skill is dat een collega het snapt zonder toelichting.

## Hoe het werkt

1. Je typt `/uitbeelden` en noemt een onderwerp, bijvoorbeeld: `/uitbeelden hoe werkt RSA`.
2. Claude legt de kleurcode vast, kiest één centraal beeld en bepaalt de stappen.
3. Claude bouwt een eerste versie en publiceert die.
4. Jij stelt vragen. Laat een vraag een gat zien, dan voegt Claude een stap toe of past er een aan, in dezelfde pagina.
5. Wordt het te lang, dan splitst Claude het in een serie met een vaste kleurcode.

## De ideeën achter de skill

- **Elke stap voegt precies één ding toe.**
- **Elke waarde wordt uitgelegd voordat hij gebruikt wordt:** waar komt hij vandaan, is hij gekozen of berekend.
- **Het kleinste voorbeeld dat nog werkt**, met elke som klein uitgeschreven op het moment dat hij gebeurt.
- **Eén kleur per begrip, overal dezelfde:** in het beeld, in de uitleg en in de kleurcode.
- **Een vraag van jou is een gat in de uitleg.** Het antwoord komt in de presentatie, niet alleen in de chat.
- **Simpeler betekent weghalen**, niet nog meer uitleg erbij.

## Inhoud van deze map

| Bestand | Wat het is |
|---|---|
| `uitbeelden/SKILL.md` | De skill zelf |
| `README.md` | Dit bestand |

## Installeren

Een skill is een map met een bestand `SKILL.md`.

- **Claude Code:** zet de map `uitbeelden` in `~/.claude/skills/`, zodat het bestand op `~/.claude/skills/uitbeelden/SKILL.md` staat.
- **Claude in de browser of de app:** voeg de map `uitbeelden` toe als eigen skill. Waar dat precies zit verschilt per abonnement en versie; kijk daarvoor in de documentatie van Anthropic over skills.

Daarna roep je de skill aan met `/uitbeelden`, of met een zin als "leg dit visueel uit".

## Wat je nodig hebt

- **Claude met skills en artifacts.** De presentatie wordt als artifact gepubliceerd.
- **Een manier om tekeningen te maken.** De skill laat de tekeningen maken via een tweede skill, `/make-an-infographic`, die een beeldgenerator (ElevenLabs) aanstuurt. Die tweede skill zit niet in deze map.

### Zonder beeldgenerator

Hoofdstuk 4 van de skill ("Beeld maken") gaat ervan uit dat de tekeningen uit een generator komen en verbiedt zelfgetekende SVG voor figuren en scènes. Heb je geen beeldgenerator, pas dat hoofdstuk dan aan:

- Vervang de verwijzing naar `/make-an-infographic` door je eigen manier om beelden te maken, of
- Sta SVG toe voor het hele beeld. Reken dan op een minder constant resultaat; dat is de reden dat de regel er staat.

Pas in dat geval ook de bijbehorende regel in de controlelijst onderaan aan.

## Aanpassen aan jezelf

De skill is geschreven voor één persoon en noemt die bij naam. Loop deze punten langs voordat je hem gebruikt:

- **De naam.** Vervang "Jeroen" door je eigen naam of door "de gebruiker".
- **Verhouding tot andere skills.** De skill verwijst naar `/begrijp` en `/sir`. Die zitten niet in deze map. Haal die regels weg of vervang ze door je eigen skills.
- **Stijl van berichten in de chat.** Nederlands, bullets, geen emoji, één vraag per bericht. Zet hier je eigen voorkeur.
- **Het voorbeeld.** De skill noemt de RSA-serie als voorbeeld van het eindresultaat. Die presentaties zitten niet in deze map.

## Over deze versie

Dit is een **reconstructie** van de versie waarin de skill elke presentatie als losse HTML-pagina publiceerde. De skill is daarna aangepast aan een eigen app, en van de eerdere tekst is geen kopie bewaard.

- **Gelijk aan het origineel:** het doel, de verhouding tot andere skills, de stijl van berichten, de hoofdstukken 1 tot en met 4 (start, kleurcode, opbouw, beeld) en de controlelijst. Die zijn tussen de twee versies niet of nauwelijks veranderd.
- **Opnieuw opgeschreven:** de hoofdstukken 5 tot en met 8 (bouwen, samen bijbouwen, een serie, afleveren). De inhoud klopt met hoe de skill werkte, maar de formulering kan afwijken van het origineel.
