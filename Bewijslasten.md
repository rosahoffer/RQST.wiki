# Projectbeschrijving: Studio RQST Portfolio Website

## Inleiding
Samen met mijn klasgenoot Joelle heb ik Studio RQST opgericht, een webbureau dat zich richt op design en technische implementatie. Ons eerste project was het ontwikkelen van onze eigen portfolio website. In dit project was ik verantwoordelijk voor het ontwerp van de website, terwijl Joelle zich bezighield met de technische aspecten en de algehele planning.

## Portfolio Website
Onze portfolio website, te vinden op [rqst.studio](https://www.rqst.studio/), is het resultaat van onze samenwerking en inzet.

### Ontwerp en Frontend Development
Mijn focus lag op het ontwerp van de website, waarbij ik zowel de desktop-, tablet- als mobiele versies heb ontworpen. Daarnaast heb ik verschillende secties van de website als afzonderlijke componenten vormgegeven, waaronder de navbar, 404-errorpagina en de loading states. Animaties speelden ook een belangrijke rol in het design om de website interactief en aantrekkelijk te maken.

**Impressies Website Ontwerp**

_Desktop Ontwerp_

<img width="700" alt="Schermafbeelding 2024-03-21 om 12 40 00" src="https://github.com/rosahoffer/RQST/assets/112861375/e1c9a832-b349-42ed-a593-8813a7f7a34c">

_Components Ontwerp_

<img width="700" alt="Schermafbeelding 2024-03-21 om 12 39 35" src="https://github.com/rosahoffer/RQST/assets/112861375/2dde3a7c-d99f-4f5f-81e7-62b7d77c1e0b">

_404, Navigatie en Loading State Ontwerp_

<img width="700" alt="Schermafbeelding 2024-03-21 om 12 51 26" src="https://github.com/rosahoffer/RQST/assets/112861375/764ce22d-2a76-41e5-b0cb-bf9bf55e7d43">

### Technische Implementatie
Joelle heeft zich beziggehouden met de technische implementatie van het ontwerp. Samen hebben we ervoor gezorgd dat de frontend van de website naadloos aansluit op het ontwerp.

### Voorbeeld van Samenwerking
Een illustratief voorbeeld van onze samenwerking is het gebruik van sticky positionering voor de secties op de homepage. Aanvankelijk wilde ik hiervoor GSAP gebruiken, maar na enige moeilijkheden ontdekte Joelle een eenvoudigere oplossing met CSS, zonder dat er JavaScript nodig was.

#### Stukje Code:
```html
<template>
  <div>
    <homePijlers/>
    <div class="container">
      <div class="section-one">
        <HomeSectionOne/>
      </div>
      <div class="section-two">
        <HomeSectionTwo/>
      </div>
      <div class="section-three">
        <HomeSectionThree/>
      </div>
    </div>
  </div>
</template>

<style>
.container {
  position: relative;
}

.section-one, .section-two, .section-three {
  position: sticky;
  top: 2rem;
  z-index: 1;
}
</style>
```

## Communicatie en Planning
Onze effectieve communicatie heeft bijgedragen aan het succes van het project. We spreken elkaar regelmatig via verschillende kanalen, waaronder persoonlijke ontmoetingen op locatie en via digitale communicatiemiddelen zoals WhatsApp. Daarnaast houden we een gezamenlijke planning bij in ons Figma-projectteam, waarin belangrijke datums, planning en notities worden vastgelegd.

#### Impressie Planning Board in Figma Team:
<img width="700" alt="Schermafbeelding 2024-03-21 om 12 36 39" src="https://github.com/rosahoffer/RQST/assets/112861375/b8182fe6-51e9-4c62-bc50-84f2708f6b17">

<img width="700" alt="Schermafbeelding 2024-03-21 om 12 37 01" src="https://github.com/rosahoffer/RQST/assets/112861375/3004b731-1e16-48f7-a92b-6c8f2c8d0e62">

Wil je een inkijkje hebben in het gehele bestand van onze planning, klik dan [hier](https://www.figma.com/file/sIFEmB8XNvZmT8mIKfuCFK/Planning-RQST?type=whiteboard&node-id=0%3A1&t=AeuqQWyoI4KPpP92-1)

## Resultaten en Impact
Dankzij onze goede samenwerking en communicatie zijn we erin geslaagd om een indrukwekkende portfolio website te ontwikkelen. Ons werk heeft positieve reacties gekregen van medestudenten en vrienden, die enthousiast waren over het eindresultaat.

_Screenshot Instagram Reacties_

<img width="500" alt="Screenshot Instagram reacties" src="https://github.com/rosahoffer/RQST/assets/112861375/dc07f4cc-4062-485f-bd17-7d8132b92ea8">

# Coach Sessies Texel

## Inleiding
Voor de minor ondernemerschap waren er studenten met bestaande ondernemingen en vele anderen die nieuwe ondernemingen wilden starten. Sommigen kwamen alleen, anderen in groepen die uiteindelijk nog samengesteld moesten worden.

### Doel van het Uitje naar Texel
Ons uitje naar Texel stond in het teken van idee-ontwikkeling, teamvorming en het verbeteren van elkaars bedrijfsideeën. Het uiteindelijke doel van ons bezoek aan Texel was om een GO te krijgen voor onze onderneming. Om die GO te krijgen, moesten we ons idee presenteren bij het coach café, waar minstens 5 coaches feedback gaven. We konden zelf kiezen welke coach ons idee zou beoordelen.

Onze eerste coachsessie was met Armand, gekozen vanwege zijn ervaring met webdevelopment. De sessie was erg leerzaam. Hij adviseerde ons om ons eerst te richten op een specifieke doelgroep. Zo ontstond het idee om ons te richten op tattoo- en piercing artiesten.

### Waarom Tattoo- en Piercingartiesten?
- Veel artiesten hebben nog geen website.
- Bestaande websites zijn naar onze mening van lage kwaliteit of verouderd.
- Ze werken voornamelijk via Instagram DM's, wat gestructureerder kan met functies zoals een contactformulier of planningsysteem.
- Artiesten zijn offline goed in hun werk te presenteren maar online niet.

### Feedback van Coachsessies
Deze redenen hebben we gepresenteerd tijdens de coachsessies die nog moesten volgen. Over het algemeen werd ons idee als origineel beschouwd met veel kansen. De coaches vonden het ook een branche die goed aansluit bij onze eigen interesses. Uiteindelijk hebben we succesvol de jury overtuigd en een GO gekregen voor onze onderneming.

_Feedback van andere coaches:_

<img width="800" alt="Schermafbeelding 2024-03-26 om 13 18 31" src="https://github.com/rosahoffer/RQST/assets/112861375/e62bcafc-97c8-4d3a-b787-ba88726e2867">

# De StartUp Factory

## Introductie

In de startfase van ons project hebben we ons bedrijfsidee uitgebreid uitgewerkt en zijn we begonnen met het ontwikkelen van onze onderneming en de bijbehorende diensten.

## Startup Assessment

### Beschrijving van het Assessment

In week 3 van de minor hebben we deelgenomen aan het eerste assessment. Tijdens dit assessment hebben we ons bedrijf gepresenteerd aan onze assessoren en hebben we onze doelen voor de minor toegelicht. Na afloop hebben we waardevolle feedback ontvangen die ons heeft geholpen onze strategieën te verfijnen en onze doelstellingen duidelijker te definiëren.

### Feedback en Tips

Na het assessment ontvingen we feedback en tips voor het vervolg van ons project, die we zorgvuldig hebben geanalyseerd en overwogen in onze verdere planning.

## Inhoud van het Teamportfolio (SUF Deck)

### Validatie van ons Idee

We begonnen met het idee om ons te richten op de creatieve branche, maar na gesprekken met een coach hebben we besloten om ons specifiek te focussen op tattoo- en piercingartiesten. In ons teamportfolio hebben we deze beslissing en de daaropvolgende feedback van onze coaches gedocumenteerd.

### Feedback van Onze Coaches

- Armand: Advies over onderzoek naar de branche en het opstellen van een prijsstrategie. Hij benadrukte ook het belang van het bieden van unieke waarden en het overwegen van value-based pricing.
- Hugo: Aanbevelingen voor juridisch onderzoek en marktonderzoek naar prijsstelling. Hij benadrukte het belang van een duidelijke doelgroep en een goed idee.
- Mathew: Vragen over de omvang van de markt en de behoefte aan saleservaring. Hij moedigde ons aan om ons te concentreren op het opbouwen van een portfolio en het aanvullen van eventuele kennislacunes in ons team.
- Marieke: Advies over het belang van het begrijpen van de klant van de klant en het opbouwen van een community rondom tattooshops.
- Thijs en Tobias: Aanmoediging om onderzoek te doen, contact op te nemen met potentiële klanten en ons portfolio uit te breiden.

### Ondernemers

In ons team hebben we verschillende vaardigheden en kennisgebieden gecombineerd om ons bedrijf op te zetten. We hebben onze teamleden voorgesteld en toegelicht hoe onze vaardigheden complementair zijn.

### WPC (Waarde Propositie Canvas)

We hebben de verwachte waarde die we aan onze klanten willen leveren onderbouwd en gevalideerd door middel van interviews en deskresearch.

### Businessmodel Canvas

We hebben ons businessmodel uitgewerkt, inclusief partners, activiteiten, resources, kosten, waardepropositie, klantrelaties, kanalen en inkomstenstromen.

### Targets

We hebben SMART-doelen opgesteld voor het behalen van marktacceptatie, zoals het vergroten van de omzet en klanttevredenheid.

### Planning/activiteiten

We hebben een gedetailleerde planning opgesteld met duidelijke activiteiten, deadlines en verantwoordelijkheden voor ons team.

Benieuwd naar ons SUF Deck? Bekijk hem hier:

[suf-deck-studio-rqst.pdf](https://github.com/rosahoffer/RQST/files/14761931/suf-deck-studio-rqst.pdf)

## Feedback van het Startup Assessment

Na het assessment ontvingen we feedback en aanbevelingen voor verbetering, die we zorgvuldig hebben uitgewerkt en gedocumenteerd. Lees hieronder een gedetailleerd overzicht van onze verbeterpunten en actiepunten voor onze onderneming.

### Feed Forward: Verbeterpunten en Actiepunten voor Effectieve Onderneming en Organisatie

1. **Verantwoordelijkheidsverdeling:**
   - *Probleem:* De organisatie mist een duidelijke verdeling van verantwoordelijkheden.
   - *Actiepunt:* Definieer en wijs specifieke taken en verantwoordelijkheden toe aan individuen binnen de organisatie. Stel een taakverdelingsplan op voor cruciale aspecten zoals boekhouding, marketing, leads, en productontwikkeling.

2. **Product- en Dienstwaardecreatie:**
   - *Probleem:* Joelle en Rosa hebben de neiging om vanuit hun eigen perspectief te denken bij het aantrekken van klanten, in plaats van zich te richten op wat de klant nodig heeft en tegen welke prijs.
   - *Actiepunt:* Voer onderzoek uit naar de behoeften en wensen van de doelgroep en identificeer welke producten of diensten waarde kunnen toevoegen. Bepaal de optimale prijspunten en pas het aanbod dienovereenkomstig aan.

3. **Targets & Activiteiten:**
   - *Probleem:* Er is geen plan voor hoe de organisatie zal omgaan met een toename van het aantal aanvragen.
   - *Actiepunt:* Ontwikkel een strategie voor het omgaan met een groeiend aantal aanvragen, inclusief het evalueren van de huidige capaciteiten en het plannen van uitbreiding indien nodig.

4. **Planning:**
   - *Probleem:* Er is geen duidelijk plan over hoeveel artiesten benaderd moeten worden om een bepaald aantal opdrachten binnen te halen.
   - *Actiepunt:* Voer een analyse uit om het benodigde aantal benaderde artiesten te bepalen om de gewenste hoeveelheid opdrachten te verkrijgen. Stel vervolgens een gerichte benaderingsstrategie op.

5. **Marktbewerking (Marketing en Middelen):**
   - *Probleem:* Gebrek aan begrip over wat nodig is om potentiële klanten aan te trekken en te behouden.
   - *Actiepunt:* Investeer tijd en middelen in het begrijpen van de behoeften en voorkeuren van de doelmarkt. Ontwikkel vervolgens een marketingstrategie die gericht is op het presenteren van de juiste boodschap en het demonstreren van de waarde van de diensten.

6. **Marktbewerking (Sales):**
   - *Probleem:* Onzekerheid over welke content effectief is om artiesten te overtuigen van het belang van een website.
   - *Actiepunt:* Voer tests uit met verschillende soorten content en analyseer de resultaten om te bepalen welke content het meest effectief is bij het overtuigen van potentiële klanten. Pas de benadering dienovereenkomstig aan.

7. **Afspraken:**
   - *Onderneming Startklaar:*
     - *Probleem:* Gebrek aan duidelijke taakverdeling en verantwoordelijkheden binnen de organisatie.
     - *Actiepunt:* Definieer specifieke rollen en verantwoordelijkheden voor elk teamlid en documenteer deze duidelijk. Zorg voor een helder overzicht van wie verantwoordelijk is voor welk aspect van de operaties.
   - *Mijlpaal: Productontwikkeling:*
     - *Probleem:* Onduidelijkheid over het aanbod aan de doelgroep en de ideale website.
     - *Actiepunt:* Definieer het aanbod van producten of diensten voor de doelgroep en stel specificaties op voor de ideale website, rekening houdend met de behoeften en voorkeuren van de klanten.
   - *Mijlpaal: Effectieve Marktbewerking:*
     - *Probleem:* Gebrek aan klantgerichtheid in de benadering van de markt.
     - *Actiepunt:* Richt de marketing- en verkoopinspanningen op het begrijpen en vervullen van de behoeften van de klant, met als doel het opbouwen van vertrouwen en geloofwaardigheid in de markt.

8. **Targets:**
   - *Kwantitatieve resultaten:* Streef naar het aantrekken van 15 nieuwe klanten.
   - *Omzetdoel:* Realiseer een omzet van €30.000.

### Opmerkingen:

Erkenning van de motivatie van Joelle en Rosa om succes te behalen en de bereidheid om zich in te zetten voor verbetering.

### Conclusie

Door ons bedrijfsidee grondig te documenteren en te bespreken tijdens het Startup Assessment, hebben we waardevolle inzichten verzameld en onze strategieën verfijnd. We zijn vol vertrouwen dat we op de juiste weg zijn om onze doelen binnen deze minor te bereiken.

# BAM Sprint

In de Brand en Marketing sprint moesten we onze ontwerpkeuzes en ideeën presenteren. Dit moest voldoen aan onderstaande punten:

### Strategie:
De ondernemer(s) zijn in staat een koppeling te maken tussen de WHY van hun onderneming en doelgroep(en), hetgeen resulteert in een onderbouwde propositie en doordachte identiteit.

### Visual Branding:
De ondernemer(s) bouwen een visuele identiteit op basis van de onderliggende strategie en voeren dit op consistente wijze door.

### Executie:
De ondernemers zijn zich bewust van hun bedrijfspositionering in hun markt, hebben een marketingstrategie ontwikkeld met meetbare marketingdoelen, een uitgewerkte contentstrategie ontwikkeld & onderbouwd geïntegreerd in een contentkalender en zijn in staat om concreet toe te lichten hoe zij hun website gaan realiseren en wat de doelgroep hier kan beleven.

## Onze Stand-up

### Golden Circle:

- **Waarom (Why):** We streven ernaar tattoo/piercing artiesten en shops te helpen zich te onderscheiden in de online wereld. We geloven dat een sterke online aanwezigheid cruciaal is om hun werk te tonen en klanten aan te trekken.
  
- **Hoe (How):** We werken nauw samen met onze klanten om hun visie en doelen te begrijpen. Ons team van ervaren professionals combineert technische kennis met creatieve strategieën om websites te ontwikkelen die perfect aansluiten bij de identiteit en behoeften van onze klanten.
  
- **Wat (What):** Wij bieden uitgebreide diensten op het gebied van webdesign, branding en webdevelopment voor tattoo/piercing artiesten en shops. We leveren op maat gemaakte websites die de unieke stijl en expertise van onze klanten weerspiegelen.

### MDC model:

- **Doelgroep (Market):**
  - We identificeren welke kenmerken van de identiteit van tattoo/piercing artiesten en shops relevant zijn voor hen.
  - We voeren customer interviews uit om inzicht te krijgen in wat zij belangrijk vinden in hun online aanwezigheid, zoals unieke stijl, portfolio, gebruiksvriendelijkheid, en klantinteractie.
  
- **Merk (Brand):**
  - Onze identiteit is gebaseerd op het geloof dat een sterke online aanwezigheid essentieel is voor tattoo/piercing artiesten en shops om zich te onderscheiden.
  - We bieden op maat gemaakte webdevelopment, branding en webdesign diensten om de unieke stijl en expertise van onze klanten te weerspiegelen en hen te helpen hun doelen te bereiken.
  
- **Concurrentie (Competition):**
  - We voeren een concurrentieanalyse uit om te begrijpen hoe andere webdevelopment bureaus zich positioneren in de markt.
  - We identificeren wat ons onderscheidt van de concurrentie, zoals onze focus op de tattoo/piercing industrie, onze expertise in branding voor deze specifieke doelgroep, en onze klantgerichte benadering.

### Branding:

**Mini Styleguide Studio RQST**

![mini-styleguide-rqst](https://github.com/rosahoffer/RQST/assets/112861375/8334ada0-4ac8-4ec9-bd0e-49b7ac07045b)

**Kleuren:**
- Paars en Donkerpaars: We hebben voor paars en donkerpaars gekozen omdat we het belangrijk vinden om creatief te zijn en anders dan anderen. We geloven dat deze kleuren een gevoel van luxe en innovatie toevoegen aan ons merk, wat onze doelgroep aanspreekt die op zoek is naar een onderscheidende en verfijnde ervaring.
- Geel: Geel is een vrolijke kleur die energie uitstraalt. We willen dat mensen zich blij voelen als ze naar onze website kijken, dus hebben we wat geel toegevoegd.
- Licht Roze: Licht roze is een zachte en vriendelijke kleur. We willen dat mensen zich welkom voelen bij ons en dat ze weten dat we vriendelijk zijn.

**Lettertype:**
- Stinger Variable: We hebben dit lettertype gekozen omdat het er modern uitziet en goed past bij wat we doen. Het ziet er professioneel uit maar ook een beetje speels, wat goed past bij onze stijl. Kort gezegd: we hebben deze kleuren en dit lettertype gekozen omdat we willen dat mensen weten dat we creatief, vriendelijk en professioneel zijn.

### Communicatiemiddelen:

We hebben ervoor gekozen om verschillende digitale communicatiemiddelen en marketingkanalen in te zetten om onze boodschap te verspreiden en ons merk te promoten. Onze belangrijkste focus ligt op ons Instagram-account, waar we regelmatig webdesigns en voortgangen van onze projecten gaan delen. Dit stelt ons in staat om onze creativiteit te tonen en onze volgers te inspireren met wat we doen. 

Daarnaast hebben we onze eigen portfolio website, waar we onze beste werkstukken presenteren en potentiële klanten een overzicht geven van wat we kunnen bieden. Door deze kanalen te gebruiken, kunnen we onze visie en expertise communiceren en potentiële klanten laten zien wat ze kunnen verwachten als ze met ons samenwerken.

### Wat maakt ons bedrijf uniek?

Wat ons bedrijf uniek maakt, is onze toewijding aan het leveren van op maat gemaakte en creatieve oplossingen die de verwachtingen van onze klanten overtreffen. We willen veel waarde hechten aan het opbouwen van relaties met onze klanten, waarbij we nauw samenwerken om hun visie te realiseren. 

Bovendien blijven we altijd streven naar innovatie en verbetering, waardoor we voorop blijven lopen in een snel veranderende digitale wereld. Onze combinatie van creativiteit, toewijding en voortdurende streven naar verbetering onderscheidt ons van anderen en stelt ons in staat om onze klanten unieke en waardevolle oplossingen te bieden.

### Feedback Stand-Up - Coach Rich:

De dames hebben een specifieke keuze gemaakt. Klasse! Wat willen jullie dat de klant over jullie zegt? Hoe onderscheidt je je van de anderen? Wat voor functies kan een website voor hun vervullen? Een aanname van mij is dat kunstenaars willen creëren, niet plannen, enzovoort. Dus, als ze volle dagen hebben en al veel klanten, kan een planningstool van meerwaarde zijn. Als dit het geval is (gesprekken gaan jullie nog voeren, klasse), hoe ga je dat dan aanpakken met strategie en verpakken met positionering --> kanalen en middelen.