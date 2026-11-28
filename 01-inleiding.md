[← Terug naar de inhoudsopgave](README.md)

# 1. Inleiding

## 1.1 Aanleiding

De raad van commissarissen heeft besloten dat elk bedrijf in de organisatie een eigen mobiele app laat maken. De app moet de klantervaring beter maken en ervoor zorgen dat klanten langer klant blijven.

Voor Watch My Watch past dat goed bij onze strategie. Wij kiezen voor customer intimacy: wij willen onze klanten beter kennen dan de concurrent en ze persoonlijk begeleiden. Nu gebeurt het meeste contact met de klant pas als er iets mis is, via mail of telefoon. De klant moet dan steeds opnieuw zijn gegevens en zijn aankoop doorgeven. Met een app hebben wij elke dag contact met de klant. De klant ziet zijn apparaten, krijgt hulp en advies, en kan zelf een probleem melden en volgen.

Daarnaast lopen er al twee andere IT-projecten. Met Odoo komen klantgegevens, orders en meldingen op één plek. Met Power BI kunnen medewerkers zelf rapportages maken. De app bouwt op die twee projecten voort.

## 1.2 Doel van dit document

In dit document beschrijven wij wat de app moet doen, voor wie, en waarom. Het document is bedoeld voor:

- **het ontwikkelteam** dat de app bouwt: de user stories, het domeinmodel, de sitemap en de wireframes zijn hun startpunt;
- **de commercieel manager en het hoofd IT**: zij zien hoe de app past bij de doelen van Watch My Watch en wat er nodig is van hun afdelingen;
- **de directie en de raad van commissarissen**: zij zien welke keuzes wij maken en wat de app het bedrijf oplevert.

Dit document is ook de specificatie voor het prototype dat wij in sprint 7 en 8 bouwen met vibe coding. Wij werken daarbij volgens spec-driven development: eerst leggen wij vast wat het systeem moet doen, daarna laten wij de code maken. De user stories van het MVP (6.5) en hun acceptatiecriteria zijn de basis voor de prompt. De code van het prototype komt in dezelfde repository als dit document.

## 1.3 Afbakening

Wij beschrijven de hele app in user stories, maar wij werken de eerste versie (het MVP) het verst uit. Wat buiten de app valt, staat rechts.

| Valt binnen de app | Valt buiten de app |
|---|---|
| Apparaten registreren en een persoonlijk dashboard | De software op de wearable zelf (firmware) |
| Hulp: handleidingen, chatbot en live chat | Het inrichten van Odoo en Power BI. Dat zijn aparte projecten |
| Garantie en reparatie melden en volgen | De betaalverwerking. Die loopt via een bestaande betaaldienst en Odoo |
| Mijn Coach, onze AI-coach (onze unieke functionaliteit) | Een medisch hulpmiddel: Mijn Coach stelt geen diagnoses |
| Bestellen, aanbevelingen, community en evenementen | Nieuwe functies voor later, zoals AR-demonstraties en digitale identiteiten |
| Koppelingen met Odoo, Power BI en gezondheidsplatforms | Een eigen webshop naast de app |

## 1.4 Leeswijzer

| Hoofdstuk | Wat staat erin |
|---|---|
| 2. Organisatorische context | Missie, visie, strategie, doelstellingen, organogram en stakeholders |
| 3. Actoren | Wie en wat met de app werkt |
| 4. Bedrijfsprocesanalyse | Het proces dat de app ondersteunt: huidige situatie, gewenste situatie en wat er moet veranderen |
| 5. Productvisie | Het Product Vision Board van de app |
| 6. User stories | De wensen per gebruiker, met acceptatiecriteria en inschatting |
| 7. DoR en DoD | Wanneer een user story klaar is om te bouwen en wanneer hij af is |
| 8. Domeinmodel | De belangrijkste gegevens in de app en hoe ze samenhangen |
| 9. Sitemap | De schermen van de app en hoe ze aan elkaar hangen |
| 10. Wireframes | Schetsen van de belangrijkste schermen |
| 11. Bronnen | De bronnen die wij hebben gebruikt |
[← Terug naar de inhoudsopgave](README.md)

# 1. Inleiding

## 1.1 Aanleiding

De raad van commissarissen heeft besloten dat elk bedrijf in de organisatie een eigen mobiele app laat maken. De app moet de klantervaring beter maken en ervoor zorgen dat klanten langer klant blijven.

Voor Watch My Watch past dat goed bij onze strategie. Wij kiezen voor customer intimacy: wij willen onze klanten beter kennen dan de concurrent en ze persoonlijk begeleiden. Nu gebeurt het meeste contact met de klant pas als er iets mis is, via mail of telefoon. De klant moet dan steeds opnieuw zijn gegevens en zijn aankoop doorgeven. Met een app hebben wij elke dag contact met de klant. De klant ziet zijn apparaten, krijgt hulp en advies, en kan zelf een probleem melden en volgen.

Daarnaast lopen er al twee andere IT-projecten. Met Odoo komen klantgegevens, orders en meldingen op één plek. Met Power BI kunnen medewerkers zelf rapportages maken. De app bouwt op die twee projecten voort.

## 1.2 Doel van dit document

In dit document beschrijven wij wat de app moet doen, voor wie, en waarom. Het document is bedoeld voor:

- **het ontwikkelteam** dat de app bouwt: de user stories, het domeinmodel, de sitemap en de wireframes zijn hun startpunt;
- **de commercieel manager en het hoofd IT**: zij zien hoe de app past bij de doelen van Watch My Watch en wat er nodig is van hun afdelingen;
- **de directie en de raad van commissarissen**: zij zien welke keuzes wij maken en wat de app het bedrijf oplevert.

## 1.3 Afbakening

Wij beschrijven de hele app in user stories, maar wij werken de eerste versie (het MVP) het verst uit. Wat buiten de app valt, staat rechts.

| Valt binnen de app | Valt buiten de app |
|---|---|
| Apparaten registreren en een persoonlijk dashboard | De software op de wearable zelf (firmware) |
| Hulp: handleidingen, chatbot en live chat | Het inrichten van Odoo en Power BI. Dat zijn aparte projecten |
| Garantie en reparatie melden en volgen | De betaalverwerking. Die loopt via een bestaande betaaldienst en Odoo |
| De AI-coach (onze unieke functionaliteit) | Een medisch hulpmiddel: de AI-coach stelt geen diagnoses |
| Bestellen, aanbevelingen, community en evenementen | Nieuwe functies voor later, zoals AR-demonstraties en digitale identiteiten |
| Koppelingen met Odoo, Power BI en gezondheidsplatforms | Een eigen webshop naast de app |

## 1.4 Leeswijzer

| Hoofdstuk | Wat staat erin |
|---|---|
| 2. Organisatorische context | Missie, visie, strategie, doelstellingen, organogram en stakeholders |
| 3. Actoren | Wie en wat met de app werkt |
| 4. Bedrijfsprocesanalyse | Het proces dat de app ondersteunt: huidige situatie, gewenste situatie en wat er moet veranderen |
| 5. Productvisie | Het Product Vision Board van de app |
| 6. User stories | De wensen per gebruiker, met acceptatiecriteria en inschatting |
| 7. DoR en DoD | Wanneer een user story klaar is om te bouwen en wanneer hij af is |
| 8. Domeinmodel | De belangrijkste gegevens in de app en hoe ze samenhangen |
| 9. Sitemap | De schermen van de app en hoe ze aan elkaar hangen |
| 10. Wireframes | Schetsen van de belangrijkste schermen |
| 11. Bronnen | De bronnen die wij hebben gebruikt |
