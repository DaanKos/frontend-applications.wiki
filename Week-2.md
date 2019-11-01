# Week 2

## Maandag
Op maandag ben ik begonnen met het updaten van mijn SPARQL query. Ik heb Ivo vorige week gevraagd hoe ik mijn query kan optimaliseren. Voor mijn concept wil ik alleen "objecten" uit de database halen, denk aan bijv. oud gereedschap / oude wapens. Er staan echter onwijs veel entries in de database die beeldmateriaal betreffen zoals foto's en negatieven.

In mijn oude query heb ik de ongewenste entries (deels) uit de resultaten gefilterd, maar ik weet zeker dat dit makkelijker kan.

Ik heb direct contact gehad met Ivo over mijn query, naast het feit dat hij een globaal antwoord heeft gegeven in de doc. Samen met Ivo heb ik bekeken hoe dit het beste kan.

Ook heb ik nagedacht over hoe ik mijn concept technisch uit kan werken, ik wil dat het spel zo willekeurig mogelijk is. Hiervoor ben ik bij Laurens geweest, die mij heeft aangeraden om randomization toe te passen in mijn array.
Verder heb ik een .gitignore toegevoegd die voorkomt dat ik iedere keer node_modules push wanneer ik changes push.

Verder heb ik maandag de stap gezet waarin ik alle componenten die ik aan de hand van de tutorial heb gemaakt, heb uitgecomment. Als vervolgstap heb ik nieuwe componenten aangemaakt die bij mijn concept passen. Door de oude componenten niet helemaal heb verwijderd, kan ik nog wel kijken naar de structuur en hier leer uit trekken wanneer dat nodig is.

## Dinsdag
Dinsdag heb ik in de ochtend gewerkt aan het bijwerken van de READme en Wiki van dit project. Later in de ochtend heb ik een gastcollege gevolgd over frameworks, deze werd gegeven door Sjoerd en Frank van De Voorhoede. De Voorhoede is een bedrijf dat andere bedrijven helpt bij hun front-end wensen, denk aan het bouwen van websites. Bij De Voorhoede werken ze bijna altijd met frameworks, dus Sjoerd en Frank konden er veel over vertellen.

Na het gastcollege bleven Sjoerd en Frank nog even hangen om studenten te helpen met dingen waar ze tegenaan liepen. Sjoerd heeft mij geholpen met het opzetten van een basis voor de functionaliteit van mijn applicatie!

Op dinsdagmiddag hebben we een peer review gehad waarbij werd gekeken naar het proces so far, en waar ik de laatste paar dagen op moet focussen. Hiervoor hebben 2 andere studenten gezamenlijk naar mijn repo gekeken en issues achter gelaten.

## Woensdag
De woensdag begon met een college over Frameworks. Veel van de informatie die werd verteld had ik al meegekregen uit artikelen en andere colleges, maar het is wel fijn om weer even opgefrist te word.

Woensdag was Ivo aanwezig, en samen met hem ben ik nog aan het sleutelen geweest aan mijn SPARQL Query. Ik was hiervoor nog niet helemaal tevreden met mijn query, en wilde de woensdag toch echt definitief klaar zijn met de query zodat ik de laatste uurtjes kan focussen op het afronden van de applicatie in React.

Zo ben ik uiteindelijk op mijn (voorlopig) definitieve SPARQL Query gekomen
```
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
SELECT * WHERE {
<https://hdl.handle.net/20.500.11840/termmaster14188> skos:narrower* ?type .
?cho dc:title ?title .
?cho dct:created ?date .
BIND (xsd:gYear(?date) AS ?year)
FILTER (?year > xsd:gYear("1500"))
?cho edm:isShownBy ?pic .
?cho edm:object ?type .
FILTER langMatches(lang(?title), "ned")
?type skos:prefLabel ?typeLabel .
} LIMIT 1000
```

Ik ga verder op deze query in bij de [SPARQL Query pagina](https://github.com/DaanKos/frontend-applications/wiki/SPARQL-query).

Bij het kiezen voor deze query heb ik mijn concept specifieker gemaakt. Waar voorheen objecten werden ingeladen uit allerlei verschillende categorieen, worden ze nu ingeladen uit de categorie "Houders". In deze categorie staan dus objecten als schalen, kaarshouders, buidels etc. Door voor een specifieke categorie te kiezen, komen er geen "foto's", "negatieven" etc. meer voor in het spel, wat het spel een stuk leuker maakt. Ook zijn er alleen nog items zichtbaar waarvan het jaartal na 1500 is. Wel is de groep objecten wat kleiner, waardoor de kans dat sommige objecten vaker terugkomen wat groter is dan eerst. Ik vind het voordeel in dit geval groter dan het nadeel.

Ook ben ik op woensdag bezig geweest met het verbeteren van de performance van mijn applicatie. In de huidige versie wordt er iedere keer weer opnieuw gefetched wanneer de gebruiker een volgende vraag opvraagt. Eigenlijk wil ik maar 1 keer fetchen, en daarna nieuwe objecten aan de gebruiker weergeven door ze uit deze eenmalig gefetchte data te halen.

Met de hulp van Robert heb ik hier een eerste stap in kunnen zetten, maar ik loop nu nog tegen het probleem aan dat de oude elementen nog blijven staan.

## Donderdag
Op donderdag heb ik gefocust op het afmaken van de functionaliteiten van de game.

Het probleem dat gisteren op kwam (dat oude elementen bleven staan) heb ik weten op te lossen.

Ik merk dat ik React al een stuk beter begrijp, en het denken in "React logica" minder moeite kost.

Ik heb meerdere functies geschreven die samen voor de functionaliteit van de game zorgen. Hierin maak ik onderscheid tussen het geven van een juist antwoord en een onjuist antwoord. In principe loopt het proces als volgt.

### Laden van de pagina
1. De SPARQL request wordt afgevuurd, er worden 1000 items die onder de categorie "Houders" staan uit de database gehaald (de voorwaarden bij deze SPARQL request zijn te lezen in de READme en de SPARQL query pagina).
2. De opgehaalde data wordt gefilterd, in theorie zouden er geen objecten in de data moeten staan met het zelfde jaar van creatie.
3. De gefilterde data wordt nogmaals gefilterd, objecten waarvan de afbeelding de "This image is protected by copyright" afbeelding is, worden verwijderd.
4. De volgorde van de data wordt gerandomized.
5. Deze data wordt gepushed naar de state in de vorm van een array genaamd "objects".
6. 2 objecten uit de array "objects" worden gepushed naar "selectedobjects"
7. De 2 gepushde objecten worden uit de "objects" array verwijderd
8. Deze 2 objecten worden als componenten ingeladen en naast elkaar gezet

### Spelen van de game
1. De gebruiker klikt bij een van de 2 objecten op de "Dit object is ouder!" knop
2. Er wordt een vergelijk functie afgevuurd, hier wordt het jaar van creatie van het geselecteerde object vergeleken met het jaar van creatie van het andere object
3. Wanneer de gebruiker het oudere object heeft gekozen, wordt de "rightAnswerGiven" functie afgevuurd. Koos de gebruiker het nieuwere object, dan wordt de "wrongAnswerGiven" functie afgevuurd.
4. Bij "rightAnswerGiven" wordt de CurrentScore, binnen sessionStorage, met 1 verhoogd. Is de CurrentScore groter dan de HighScore die in localStorage staat, dan wordt de waarde van CurrentScore in de localStorage gezet als HighScore. De tekst onder de 2 objecten geeft aan dat je het juiste antwoord gaf. Hierna worden de "Dit object is ouder!" knoppen gedisabled, en wordt de "Volgende vraag" knop enabled.
5. Bij "wrongAnswerGiven" wordt de CurrentScore teruggezet naar 0. De tekst onder de 2 objecten geeft aan dat je het foute antwoord gaf. Hierna worden de "Dit object is ouder!" knoppen gedisabled, en wordt de "Volgende vraag" knop enabled.
6. Nu de "Volgende vraag" button enabled is, wordt er gewacht tot de gebruiker er op klikt. Wanneer de gebruiker op de knop drukt, worden er 2 nieuwe objecten naar "selectedobjects" gestuurd (stap 6 tm/ 8 van "Laden van de pagina" worden herhaald)

De CurrentScore waarde blijft beschikbaar zolang de browser niet gesloten wordt, dus wanneer de pagina per ongeluk gerefreshed wordt is dit geen probleem. De HighScore blijft beschikbaar tot de gebruiker zelf een keer de localStorage leegt.

Dit proces kan heel vaak worden herhaald, tot de volledige "objects" array leeg is.

Er zijn wel nog wat bugs aanwezig, deze krijg ik helaas niet opgelost voor de deadline van morgen:
* Stap 2 bij het laden van de pagina, werkt niet perfect. Er worden wel veel items verwijderd, maar toch blijven er wat objecten in de array die hetzelfde jaar van creatie hebben. Wanneer deze 2 naast elkaar komen te staan ontstaat er een onmogelijke vraag. Om dit op te vangen wordt het antwoord bij deze vraag altijd als goed gerekend.
* De gebruiker kan vals spelen door de pagina te refreshen, door te refreshen komen er 2 nieuwe objecten in "selectedobjects".
* Heel zelden komt het voor dat er 2 identieke objecten naast elkaar komen te staan, wat er ook voor zorgt dat de vraag onmogelijk te beantwoorden is.
* De styling is niet optimaal, wanneer het jaartal en de link (voor meer info over het object) zichtbaar worden is er geen soepele transitie zichtbaar.
* Sommige objecten hebben het jaar van creatie in de titel staan, dit is een probleem van de data. Mochten er 2 objecten naast elkaar komen te staan waarbij het jaar van creatie in de titel staat, is de vraag erg simpel.

De rest van de donderdag heb ik besteed aan het toevoegen van een uitleg pagina, info pagina en het verduidelijken van mijn READme en wiki. Ook probeerde ik mijn applicatie te deployen, maar zonder succes. Ik hoop dat ik hier op vrijdag nog tijd voor heb.
