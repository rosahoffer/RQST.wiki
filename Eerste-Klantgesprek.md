# Massagepraktijk Amy de Wit

Op donderdag 28 maart vond het klantgesprek plaats met Massagepraktijk Amy de Wit, onze eerste opdrachtgever, om haar nieuwe website te bespreken. Voorafgaand aan dit gesprek heb ik een mini huisstijl handboek samengesteld, in lijn met ons voorstel aan mijn collega Joelle. Dit handboek diende als een eerste kennismaking met het kleurenpalet, typografie, en andere aspecten van haar nieuwe website, waarmee we wilden laten zien dat we al tijd en moeite in de voorbereiding hadden gestoken.

### Impressie Mini Huisstijl Handboek

<img width="400" alt="Schermafbeelding 2024-03-29 om 14 09 41" src="https://github.com/rosahoffer/RQST/assets/112861375/94cc37d9-1cac-4754-8dd6-12f7e6974d18">
<img width="400" alt="Schermafbeelding 2024-03-29 om 14 12 39" src="https://github.com/rosahoffer/RQST/assets/112861375/645075c0-2bf7-477c-b753-3d2d85a930e7">
<img width="400" alt="Schermafbeelding 2024-03-29 om 14 09 59" src="https://github.com/rosahoffer/RQST/assets/112861375/2124d65f-3372-46d2-8d6c-90f41d756275">
<img width="400" alt="Schermafbeelding 2024-03-29 om 14 10 07" src="https://github.com/rosahoffer/RQST/assets/112861375/2b7f7725-1c38-4223-8991-adc175e8874b">

***

## Analyse van Amy's Websiteprestaties

Tijdens het gesprek bracht Amy de vraag naar voren of wij haar vindbaarheid op Google konden verbeteren. Deze uitdaging pakten we met enthousiasme op, en we zijn vastbesloten haar hierbij te ondersteunen. Om te begrijpen waarom haar website momenteel niet goed presteert, hebben we een inspectie uitgevoerd van haar huidige website. De resultaten waren teleurstellend: Amy's website scoorde laag op alle belangrijke aspecten, met een performance score van 71, toegankelijkheid 86 en SEO slechts 75.

### Website Analyse

<img width="800" alt="Schermafbeelding 2024-03-29 om 13 42 09" src="https://github.com/rosahoffer/RQST/assets/112861375/3a320732-b086-489d-8721-d4e73095cf21">


Bij het analyseren van haar SEO ontdekten we dat haar website ontbrak aan essentiële META tags. Het toevoegen van deze tags is cruciaal omdat ze de zichtbaarheid op zoekmachines verbeteren, de gebruikerservaring optimaliseren, helpen bij responsief ontwerp en de inhoud optimaliseren voor sociale media. Bovendien ontbraken ALT attributen bij haar afbeeldingen, wat een negatieve invloed heeft op zowel de toegankelijkheid als de SEO van haar website.

Daarnaast merkten we op dat haar pagina is geblokkeerd voor indexering, waardoor zoekmachines zoals Google niet in staat zijn de pagina op te nemen in hun zoekresultaten. Dit kan verschillende redenen hebben, variërend van privacybescherming tot technische fouten in de websiteconfiguratie.

### Verbeteringsplan

<img width="800" alt="Schermafbeelding 2024-03-29 om 13 45 41" src="https://github.com/rosahoffer/RQST/assets/112861375/e9693ea7-10a3-4fb4-978c-9d80a7434cfa">

Na deze analyse zijn Joelle en ik ervan overtuigd dat we Amy's website aanzienlijk kunnen verbeteren en haar vindbaarheid op Google kunnen vergroten. We zullen alle bovengenoemde fouten herzien en corrigeren, en deze verbeteringen implementeren in de code van haar nieuwe website.

Gelukkig hebben we al ervaring met het oplossen van dergelijke problemen, aangezien onze eigen website goed scoort op alle genoemde aspecten. Dit hebben we ook aan Amy laten zien; ze was onder de indruk van de resultaten die we behaalden en begreep daardoor beter wat we bedoelden. Door onze eigen successen te tonen, kreeg Amy meer vertrouwen in onze capaciteiten.

### Onze Website's Prestaties

<img width="800" alt="Schermafbeelding 2024-03-29 om 13 58 55" src="https://github.com/rosahoffer/RQST/assets/112861375/d3b8e71f-fb57-4433-a8af-044bd0b0cb90">

Met een duidelijk plan van aanpak en bewezen resultaten aan onze zijde, kijken we ernaar uit om Massagepraktijk Amy de Wit te helpen haar online aanwezigheid te versterken en haar te ondersteunen bij het vergroten van haar zichtbaarheid op het web.

# Toevoegen van een WhatsApp-functionaliteit

Tegen het einde van ons gesprek bespraken we mogelijke verbeteringen voor Amy's website, waarbij ze specifiek vroeg naar functionaliteiten waarmee bezoekers haar kunnen contacteren. Amy stelde voor dat bezoekers haar direct kunnen bereiken via haar telefoonnummer. Dit leek me een uitstekend idee omdat directe communicatie de interactie met bezoekers kan verbeteren. Ik stelde voor om een WhatsApp-button toe te voegen aan haar website, waarmee bezoekers haar kunnen appen. Om deze functionaliteit te realiseren, zou de button onderaan in het zicht moeten blijven, zodat bezoekers deze altijd kunnen gebruiken.

### Zoeken naar implementatiemogelijkheden
Om dit te realiseren, heb ik onderzocht hoe we een WhatsApp-link konden toevoegen aan haar toekomstige website. Tijdens mijn zoektocht stuitte ik op de officiële WhatsApp-website, waar ik een sectie vond met de titel "How to use click to chat".

**Gebruik van de WhatsApp-link**

Deze sectie bevatte een voorbeeld van een href die ik kon gebruiken in de HTML-code:

```html
href=https://wa.me/1XXXXXXXXXX
```

### Toevoegen van toegankelijkheidsopties
Om ervoor te zorgen dat alle bezoekers van de website toegang hebben tot deze functionaliteit, heb ik een `aria-label` toegevoegd, bijvoorbeeld "Stuur Amy een Whatsapp!", en een `alt`-attribuut voor het WhatsApp-icoon.

**Voorbeeldcode**

Hier is een voorbeeld van hoe de code eruit zou kunnen zien:

```html
<a aria-label="Stuur Amy een Whatsapp!" href="https://wa.me/1XXXXXXXXXX"> 
    <img alt="WhatsApp Icoon" src="WhatsAppButtonGreenLarge.svg" />
</a>
```

Door deze aanpassingen kunnen de bezoekers van Amy's website haar gemakkelijk via WhatsApp bereiken, wat de interactie en communicatie met haar klanten zal verbeteren.

### Reactie van Amy

Amy was enthousiast over het idee om een WhatsApp-functionaliteit toe te voegen aan haar website. Ze waardeerde het directe contact dat dit haar bezoekers zou bieden en stemde volledig in met de voorgestelde implementatie. Ze was blij dat deze toevoeging haar website interactiever zou maken en de communicatie met haar klanten zou verbeteren.