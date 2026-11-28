[← Terug naar de inhoudsopgave](README.md)

# 2. Organisatorische context

In dit hoofdstuk beschrijven wij de omgeving waarin de app wordt gebouwd. De basis komt uit ons bedrijfsplan (versie 2), onze BPM Lifecycle en onze pakketselectie. Waar wij in dit hoofdstuk iets nieuws vastleggen voor de app, staat dat erbij.

## 2.1 Missie, visie, kernwaarden en strategie

| Onderdeel | Watch My Watch |
|---|---|
| **Missie** – waarom bestaan wij? | Wij begeleiden individuen naar een gezonder en bewuster leven door gepersonaliseerde wearables die aansluiten op de doelen van de drager. |
| **Visie** – waar gaan wij voor? | Wij zien een toekomst waarin je horloge niet alleen cijfers geeft, maar echt met je meegroeit. |
| **Kernwaarden** – waar geloven wij in? | **Persoonlijk:** geen twee klanten krijgen hetzelfde advies. **Eerlijk:** wij zeggen wat ons horloge wel en niet kan, en wat wij met persoonsgegevens doen. **Samengroeien:** klantfeedback gaat terug het product in. **Betrouwbaar:** metingen moeten kloppen en data moet veilig zijn. |
| **Strategie** – hoe maken wij de visie waar? | Customer intimacy (Treacy & Wiersema, 1993). Wij winnen niet op prijs of op techniek, maar op de relatie met de klant. Daarom kiezen wij voor een premium prijsniveau: de klant betaalt niet voor sensoren, maar voor begeleiding die met hem meegroeit. |

Ons product bestaat uit de wearable **WMW One** en het abonnement **Mijn Coach**, met een AI-coach in drie niveaus: Basis, Plus en Premium. Daarnaast zijn er **WMW Custom** (eigen bandje, kleur en gravure), **WMW Business** (een vitaliteitsprogramma voor werkgevers) en accessoires. Het horloge is modulair: onderdelen zoals de batterij en het scherm zijn los te vervangen.

**Wat dit betekent voor de app.** Elke kernwaarde komt terug in de app:

| Kernwaarde | Waar je het in de app ziet |
|---|---|
| Persoonlijk | Mijn Coach geeft elke klant een eigen plan, op basis van zijn eigen doel en gegevens. |
| Eerlijk | De klant kiest per soort gegevens of hij toestemming geeft. Bij elk advies ziet hij waarop het gebaseerd is. De chatbot zegt dat hij een chatbot is. |
| Samengroeien | Klanten stemmen in de app op nieuwe functies. Meldingen en reparaties krijgen een redencode, zodat wij zien welke problemen vaak voorkomen. |
| Betrouwbaar | Inloggen met een tweede stap, versleutelde gegevens en een app die werkt als de klant hem nodig heeft. |

## 2.2 Doelstellingen

In ons bedrijfsplan staan vier strategische doelen. Drie daarvan kunnen wij alleen halen met een goede app, en de vierde wordt makkelijker met een app. Wij hebben ze daarom overgenomen als doelen van de app en een vijfde doel toegevoegd over servicekosten. Wij verwachten dat de eerste versie van de app op 1 maart 2028 live gaat, na de invoering van Odoo. De doelen tellen vanaf die datum.

| Doelstelling | Meetbaar met | Doel | Klaar op | Herkomst |
|---|---|---|---|---|
| Klanten werken met een eigen doel. | Het aandeel actieve app-gebruikers dat een persoonlijk doel heeft ingesteld in Mijn Coach | Minstens 85 procent | 1 september 2028 | Bedrijfsplan, doel personalisatie |
| Klanten zijn trouw aan ons merk. | De Net Promoter Score, gemeten met een korte vraag in de app | 70 of hoger | 1 maart 2029 | Bedrijfsplan, doel klantloyaliteit |
| Klanten laten hun horloge repareren in plaats van het weg te doen. | Het aandeel klanten met een kapotte of versleten module dat die module via de app omruilt voor een nieuwe | Minstens 30 procent | 1 maart 2030 | Bedrijfsplan, doel circulaire aanpak |
| Wij verdienen meer aan diensten. | Het aandeel van de omzet uit Mijn Coach Plus en Premium. De app is de plek waar klanten dit abonnement afsluiten | 25 procent van de omzet | 1 maart 2030 | Bedrijfsplan, doel terugkerende inkomsten |
| Klanten lossen vragen zelf op in de app. | Het aandeel vragen dat in de app wordt opgelost zonder medewerker (chatbot, handleiding of controle op het apparaat) | Minstens 30 procent | 1 maart 2029 | Nieuw voor de app |

De getallen van het vijfde doel zijn een schatting. Na de eerste drie maanden meten wij de startwaarde in Power BI en stellen wij het doel zo nodig bij. De afhandeltijd van een melding staat niet in deze tabel. Die is al een doel uit onze BPM Lifecycle: maximaal 24 uur. De app moet ervoor zorgen dat wij die norm blijven halen.

## 2.3 Bedrijfscultuur

In ons bedrijfsplan beschrijven wij onze cultuur met Deal en Kennedy: wij zijn een **work hard, play hard**-cultuur. Het risico per beslissing is laag en de terugkoppeling is snel. Wij werken in korte cycli en brengen nieuwe functies stap voor stap uit. Hieronder beschrijven wij dezelfde cultuur met de zes dimensies van Hofstede (Hofstede et al., 2010), omdat die laten zien wat de cultuur betekent voor de app.

| Dimensie | Watch My Watch | Uitleg en gevolg voor de app |
|---|---|---|
| Kleine of grote machtsafstand | Kleine machtsafstand | Onze organisatie is plat gehouden, met korte lijnen tussen de afdelingen. Medewerkers mogen meedenken. Voor de app betekent dit: key users van klantenservice testen elke sprint mee en mogen wijzigingen voorstellen. |
| Individualistisch of collectivistisch | Collectivistisch | IT en de andere afdelingen werken samen aan hetzelfde doel, in plaats van elkaar opdrachten te geven. Een probleem van de klant is niet het probleem van één afdeling. Daarom kijken wij naar het hele proces van melding tot oplossing (hoofdstuk 4). |
| Masculien of feminien | Feminien | Zorg voor de klant en een langdurige relatie staan voorop, niet snel winnen. Dat past bij een bedrijf dat mensen helpt gezonder te leven. In de app zie je dat aan Mijn Coach: die moedigt aan en vergelijkt de klant niet met anderen, tenzij de klant dat zelf wil in de community. |
| Lage of hoge onzekerheidsvermijding | Lage onzekerheidsvermijding | Wij werken in korte cycli, proberen nieuwe functies uit en bespreken wat misgaat in de retrospective. Daarom bouwen wij de app met een MVP. Bij gezondheidsgegevens en kwaliteit maken wij wel een uitzondering: daar gelden vaste regels, zoals de kwaliteitscontrole bij elke release. |
| Kortetermijn- of langetermijngericht | Langetermijngericht | Wij willen dat een klant jaren bij ons blijft. Een klant die tevreden is over de begeleiding, neemt een abonnement en koopt zijn volgende horloge weer bij ons. De app is daarom een investering voor de lange termijn. |
| Toegeeflijk of terughoudend | Toegeeflijk | Successen worden gedeeld en gevierd. In de app komt dat terug in badges en maandelijkse uitdagingen. |

## 2.4 Organisatiestructuur en organogram

```mermaid
flowchart TD
    RVC["Raad van commissarissen<br/>(Watches & Wearables Company)"] --> DIR["Directie<br/>CEO en CIO"]
    DIR --> VM["Verkoop en Marketing<br/>(commercieel manager)"]
    DIR --> PL["Productie en Logistiek"]
    DIR --> IV["Inkoop en Voorraad"]
    DIR --> KS["Klantenservice<br/>(met reparatie)"]
    DIR --> FIN["Financiën"]
    DIR --> IT["IT<br/>(hoofd IT)"]
    IT --> ITM["IT-managementteam"]
    IT --> FB["Functioneel beheer"]
```

*Figuur 2.1. Het organogram van Watch My Watch.*

Watch My Watch heeft ongeveer 240 medewerkers en ontwikkelt, assembleert en verkoopt wearables. Wij vallen onder de Watches & Wearables Company. De raad van commissarissen van die organisatie heeft besloten dat er een app komt.

| Onderdeel | Uitleg |
|---|---|
| **Afdelingen** | De directie stuurt zes afdelingen aan. Vijf daarvan voeren het primaire proces uit: van inkoop en productie tot verkoop en nazorg. De zesde, IT, staat daar bewust naast. |
| **Rapportage** | Alle zes afdelingshoofden rapporteren rechtstreeks aan de directie. De organisatie is plat, zodat klantsignalen snel op de goede plek komen. |
| **Verantwoording** | De commercieel manager is verantwoordelijk voor Verkoop en Marketing en voor het budget van de app. Het hoofd IT is verantwoordelijk voor de IT-afdeling en de koppelingen. De CIO zit in de directie en bewaakt dat IT bij de strategie past. |
| **Spreiding** | Productie en Logistiek verzorgt de distributie naar het buitenland. Voor de app betekent dit dat hij meerdere talen moet kunnen ondersteunen. Wij beginnen met Nederlands en Engels (zie user story 28). |

Voor de app zijn drie afdelingen het belangrijkst. **Klantenservice** handelt de meldingen uit de app af en is bij ons de belangrijkste bron van informatie over wat gebruikers nodig hebben. **Verkoop en Marketing** gebruikt de app voor Mijn Coach, aanbiedingen en de community. **IT** bouwt de app en beheert de koppelingen met Odoo en Power BI.

## 2.5 Klanten en doelgroepen

Wij gebruiken dezelfde drie klantsegmenten als in ons bedrijfsplan.

| Doelgroep | Wie zijn het? | Wat verwachten ze van ons? | Pijnpunten | Waarom kiezen ze ons en niet een concurrent? |
|---|---|---|---|---|
| Gezondheidsbewuste consumenten | Jongvolwassenen en volwassenen van 20 tot 45 jaar die bewust werken aan een gezondere leefstijl | Actieve begeleiding in plaats van alleen ruwe data | Andere apps geven veel cijfers, maar zeggen niet wat je ermee moet doen. Bij een probleem met het apparaat moeten ze steeds alles opnieuw uitleggen. | Mijn Coach vertaalt hun gegevens naar een persoonlijk plan. Service en coaching zitten in één app. |
| Milieubewuste consumenten | Consumenten die duurzaamheid belangrijk vinden en zo weinig mogelijk e-waste willen | Een horloge dat lang meegaat en dat makkelijk te repareren is | Bij andere merken moet je vaak het hele horloge vervangen als één onderdeel kapotgaat. | Ons horloge is modulair. In de app ruilen ze een kapotte batterij of een kapot scherm om, in plaats van een nieuw horloge te kopen. |
| Werkgevers met een vitaliteitsbudget | Bedrijven die investeren in de gezondheid van hun medewerkers, via WMW Business | Een programma dat iets oplevert, zoals minder ziekteverzuim | Geen overzicht over alle apparaten en contracten. Ze willen resultaten zien, maar mogen niet in de gezondheidsgegevens van individuele medewerkers kijken. | De app geeft een overzicht op teamniveau, zonder dat gegevens van één medewerker zichtbaar zijn. |

## 2.6 Stakeholderanalyse

Wij volgen de drie stappen van de inclusieve stakeholderanalyse (Hogeschool Utrecht, z.d.). Inclusief betekent dat wij ook kijken naar groepen die snel vergeten worden.

### A. Stakeholders identificeren

| Stakeholder | Functie of rol | Belang bij de app |
|---|---|---|
| Raad van commissarissen | Houdt toezicht op de Watches & Wearables Company | Heeft besloten dat er een app komt. Wil een betere klantervaring en meer klantloyaliteit. |
| Directie (CEO en CIO) | Leidt Watch My Watch | Wil dat de app past bij customer intimacy en zich terugverdient. |
| Commercieel manager | Leidt Verkoop en Marketing en betaalt het project | Wil meer abonnementen op Mijn Coach, meer herhaalaankopen en betere klantgegevens. |
| Hoofd IT | Leidt de IT-afdeling | Wil dat de app veilig is, goed koppelt met Odoo en Power BI, en te beheren is. |
| Klantenservice | Handelt vragen, garantie, reparaties en retouren af | Wil minder dubbel werk en minder telefoontjes over de status van een reparatie. |
| Productie en Logistiek | Maakt, controleert en verstuurt de producten | Wil weten welke problemen klanten het vaakst hebben, om de kwaliteit te verbeteren. |
| Inkoop en Voorraad | Koopt componenten en losse modules in | Wil weten hoeveel modules klanten omruilen, om genoeg voorraad te hebben. |
| Financiën | Factureert en bewaakt betalingen | Wil dat bestellingen en abonnementen uit de app goed in Odoo terechtkomen. |
| Consumenten | Gebruiken de app | Willen een app die makkelijk is, persoonlijk advies geeft en hun gegevens goed beschermt. |
| Werkgevers met WMW Business | Beheren de apparaten van hun medewerkers | Willen overzicht en resultaten, zonder privacyproblemen met hun medewerkers. |
| Klanten met een beperking | Bijvoorbeeld slechtziende klanten | Willen de app zelfstandig kunnen gebruiken, met een schermlezer en grotere tekst. |
| Klanten die weinig digitaal vaardig zijn | Bijvoorbeeld oudere klanten | Willen ook zonder app geholpen kunnen worden, bijvoorbeeld via telefoon of in de winkel. |
| Coaches en diëtisten (partners) | Leveren de inhoud van Mijn Coach | Willen dat de adviezen in de app kloppen met hun vakkennis. |
| Ontwikkelteam | Bouwt de app | Wil duidelijke user stories met acceptatiecriteria. |
| Functionaris gegevensbescherming | Bewaakt de privacy binnen Watch My Watch | Wil dat de app voldoet aan de AVG, zeker bij gezondheidsgegevens. |

### B. Stakeholders prioriteren

Wij zetten de stakeholders in een macht-belangmatrix (Mendelow, 1991).

| | **Laag belang** | **Hoog belang** |
|---|---|---|
| **Veel macht** | Tevreden houden: raad van commissarissen, directie | Nauw betrekken: commercieel manager, hoofd IT, functionaris gegevensbescherming |
| **Weinig macht** | Informeren: Productie en Logistiek, Inkoop en Voorraad, Financiën | Op de hoogte houden: klantenservice, consumenten, werkgevers, klanten met een beperking, klanten die weinig digitaal vaardig zijn, coaches en diëtisten, ontwikkelteam |

De commercieel manager staat bij nauw betrekken, omdat het budget van de business komt: wie betaalt, beslist. Het hoofd IT staat er ook, omdat de app alleen werkt als de koppelingen met Odoo en Power BI goed zijn. De functionaris gegevensbescherming kan de app tegenhouden als de privacy niet goed geregeld is.

### C. Belangen en aanpak

| Stakeholder | Wat wil deze stakeholder? | Hoe betrekken wij hem? |
|---|---|---|
| Commercieel manager | Meer abonnementen en betere klantgegevens | Hij is product owner. Hij bepaalt de volgorde van de product backlog en keurt elke sprint het resultaat goed. |
| Hoofd IT | Een veilige app die goed koppelt | Hij keurt de architectuur goed en is bij de sprintreview als er koppelingen worden opgeleverd. |
| Functionaris gegevensbescherming | Een app die voldoet aan de AVG | Wij maken samen met hem een DPIA (zie 2.10) voordat de bouw begint. |
| Klantenservice | Minder dubbel werk | Een key user van klantenservice test elke sprint mee en keurt de wireframes van de meldingen goed. |
| Consumenten en klanten met een beperking | Een makkelijke, persoonlijke en toegankelijke app | Wij testen de wireframes met vijf klanten, onder wie minstens één klant die een schermlezer gebruikt. Na de lancering stemmen klanten in de app op nieuwe functies. |
| Klanten die weinig digitaal vaardig zijn | Hulp zonder app | Telefoon en mail blijven bestaan. De app is een extra kanaal, geen vervanging. |
| Coaches en diëtisten | Kloppende adviezen | Zij keuren de regels van Mijn Coach goed voordat die live gaan. |
| Raad van commissarissen en directie | Een app die bij de strategie past | Zij krijgen elk kwartaal een korte rapportage over de doelen uit 2.2. |

## 2.7 Concurrentie

In ons bedrijfsplan staat onze positionering in één zin: *Whoop, Garmin en Apple leveren data. Wij leveren begeleiding.* Voor de app vergelijken wij ons daarom met merken die zelf een app met coaching of gezondheidsgegevens hebben. Modemerken als Daniel Wellington en Cluse, die wel in onze concurrentieanalyse staan, hebben geen vergelijkbare app.

| Concurrent | Wat bieden ze in hun app? | Op welke doelgroep richten ze zich? | Sterk | Zwak | Wat doen wij anders? |
|---|---|---|---|---|---|
| Whoop | Coaching op slaap, herstel en belasting, met een abonnement | Sporters die het maximale uit hun training willen halen | Sterk in persoonlijke coaching | Werkt alleen met een abonnement. Weinig hulp bij service en reparatie | Bij ons zitten coaching, service, garantie en reparatie in één app, en de basis van Mijn Coach is gratis |
| Garmin (Garmin Connect) | Veel sport- en gezondheidsgegevens, trainingsplannen en een community | Fanatieke sporters en buitensporters | Zeer uitgebreid | Veel menu's en grafieken. Voor een beginnende sporter is het snel te veel | Mijn Coach legt in gewone taal uit wat de gegevens betekenen en wat je vandaag kunt doen |
| Apple (Gezondheid en Fitness) | Gezondheidsgegevens van de Apple Watch en andere apps | Iedereen met een iPhone | Groot ecosysteem en veel gebruikers | Alleen voor iPhone. Algemeen product, niet gericht op één doel van de gebruiker | Onze app werkt op iPhone en Android, en wij koppelen met Apple Gezondheid in plaats van ermee te concurreren |
| Fitbit (Google) | Activiteit, slaap en een premium-abonnement met extra inzichten | Een brede doelgroep, met een lage prijs | Bekend merk, eenvoudig in gebruik | Beperkte diepgang, weinig persoonlijk contact | Bij Mijn Coach Premium is er elke maand een gesprek met een echte coach |

**Met wie moeten wij het meest rekening houden?** Met Whoop. Whoop verkoopt net als wij begeleiding met een abonnement, en richt zich ook op mensen die met hun gezondheid bezig zijn. Het verschil moet zitten in de service en de reparatie: daar is Whoop zwak en daar zijn wij sterk.

Alle vier de concurrenten verkopen wereldwijd en vooral online. Wij zitten dus met hen in dezelfde winkels en app stores.

## 2.8 ICT-roadmap en gerelateerde activiteiten

| Activiteit | Wat het is | Verband met de app |
|---|---|---|
| Odoo als ERP- en CRM-systeem | Klanten, orders, voorraad, facturen, tickets en reparaties op één plek. Volgens onze BPM Lifecycle staat Odoo vanaf 1 juli 2027 in vast beheer. | De app haalt klantgegevens, aankopen, garantie en voorraad uit Odoo. Meldingen uit de app worden tickets in Odoo Helpdesk. Bestellingen en abonnementen uit de app worden orders in Odoo. |
| Mijn Coach | De AI-coach, ons maatwerk. In ons IT-portfolio staat hiervoor € 250.000 aan maatwerkbudget. | De app is de plek waar de klant Mijn Coach gebruikt. Zonder app geen coach. |
| Power BI met Axelio als partner | Onze BI-tool uit de pakketselectie. Medewerkers maken zelf dashboards en rapportages. | Geanonimiseerde gebruiksgegevens uit de app komen in Power BI. Zo meten wij de doelen uit 2.2 en zien wij welke problemen het vaakst voorkomen. |
| Procesverbeteringen uit de BPM Lifecycle | Onder andere redencodes bij elke reparatie en een servicetermijn van 24 uur in Helpdesk | De app gebruikt dezelfde redencodes. De klant ziet de status van zijn ticket, zodat hij niet hoeft te bellen. |
| Upgrade & Repair-programma | Uit ons bedrijfsplan: klanten ruilen een kapotte module in voor korting, vanaf het tweede jaar | De app is de plek waar de klant een module omruilt (user story 20). |
| De app (dit document) | De mobiele app voor klanten | Bouw na de invoering van Odoo. Eerste versie (MVP) live op 1 maart 2028. Een eerste prototype bouwen wij in sprint 7 en 8 met vibe coding. |

## 2.9 IT-beleid en architectuurprincipes

Deze principes komen uit de IT-strategie in ons bedrijfsplan. Wij passen ze hier toe op de app.

1. **Best-of-Breed, met Odoo als basis.** Standaardprocessen zoals inkoop, voorraad en facturatie ontwikkelen wij niet zelf. Onze eigen ontwikkelcapaciteit gaat naar wat ons onderscheidt: Mijn Coach en de app. Voor onderdelen als de betaling, de kaart met servicepunten en pushberichten gebruiken wij bestaande diensten.
2. **Elk gegeven heeft één bron.** Odoo ERP is de bron voor producten, voorraad en financiële transacties. Odoo CRM is de bron voor klantcontact en service. De app slaat die gegevens niet dubbel op, maar haalt ze via een koppeling op. Zo zien de klant en de medewerker altijd hetzelfde.
3. **Gezondheidsgegevens staan apart.** Metingen van de wearable en de adviezen van Mijn Coach staan in een aparte, beveiligde omgeving. Ze komen niet in het klantdossier in Odoo CRM.
4. **Cloud.** Standaardsoftware nemen wij af als SaaS. De app en Mijn Coach draaien in een beheerde cloudomgeving. Watch My Watch beheert geen eigen servers.
5. **Privacy en beveiliging zijn ontwerpeisen.** Wij verzamelen alleen gegevens die nodig zijn. Toegang regelen wij op basis van rollen. Gegevens zijn versleuteld.
6. **Iedereen moet de app kunnen gebruiken.** De app voldoet aan de toegankelijkheidsrichtlijnen WCAG 2.1 op niveau AA.
7. **Wij ontwikkelen met Scrum.** De commercieel manager is product owner. Elke twee weken is er een sprintreview met een werkend resultaat. Er gaat geen release live zonder kwaliteitscontrole.

## 2.10 Wet- en regelgeving

| Wet of regel | Wat het betekent voor de app |
|---|---|
| AVG | Gegevens over iemands gezondheid zijn bijzondere persoonsgegevens. Die mogen wij alleen gebruiken met uitdrukkelijke toestemming van de klant. Wij maken een DPIA (een onderzoek naar de privacyrisico's) voordat de bouw begint. De klant kan zijn gegevens inzien, downloaden en laten verwijderen. Een werkgever met WMW Business ziet nooit de gegevens van één medewerker. |
| AI Act | De klant moet weten dat hij met een chatbot praat en niet met een mens. Bij Mijn Coach leggen wij uit op welke gegevens het advies gebaseerd is. |
| Regels voor medische hulpmiddelen | Mijn Coach geeft advies over sport, slaap en leefstijl. Hij stelt geen diagnoses. Anders zou de app onder de regels voor medische hulpmiddelen vallen. Bij afwijkende waarden verwijst de app naar een huisarts. |
| Telecommunicatiewet | Voor reclameberichten, zoals aanbiedingen via pushberichten, vragen wij vooraf toestemming. De klant kan dat in de instellingen weer uitzetten. |
| European Accessibility Act | Sinds 28 juni 2025 moeten apps waarmee je iets kunt kopen toegankelijk zijn. Omdat je in onze app kunt bestellen, geldt dit voor ons. |
| Consumentenrecht | De klant heeft altijd recht op wettelijke garantie, ook als de fabrieksgarantie is verlopen. De app mag dat niet anders laten lijken. |
