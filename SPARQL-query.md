# SPARQL query

Voor het verwerkelijken van het concept was het nodig om data uit de database van het NMVW te halen doormiddel van een SPARQL request.

Tijdens de twee weken die ik aan dit project hebt gewerkt, heb ik veel geleerd over hoe je een SPARQL query schrijft en welke opties je hebt. Hierbij heeft Ivo Zandhuis mij veel geholpen, hij is 2 dagen aanwezig geweest om ons persoonlijk te kunnen helpen met onze SPARQL vragen en wensen.

Ik heb veel iteraties gemaakt in mijn SPARQL query, een paar van deze iteraties zijn terug te vinden in de 2 weekverslagen in de wiki.

Op deze pagina zal ik mijn uiteindelijke SPARQL query toe lichten.


## De query
De SPARQL query die ik in mijn applicatie gebruik is als volgt:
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


## Breakdown

```
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
```

Hier worden prefixes vastgesteld, deze prefixes zijn aangeleverd door Ivo en zorgen ervoor dat ik mijn query op een overzichtelijke manier kan samenstellen.

***

```
<https://hdl.handle.net/20.500.11840/termmaster14188> skos:narrower* ?type .
```

Hier stel ik vast dat ik alleen objecten uit de categorie "houders" wil ophalen. Door een andere link/termmaster te gebruiken zou ik objecten uit andere categorieën kunnen halen.

```
?cho dc:title ?title .
```

Hier geef ik aan dat ik de titels van de objecten op wil halen

```
?cho dct:created ?date .
BIND (xsd:gYear(?date) AS ?year)
FILTER (?year > xsd:gYear("1500"))
```

Hier geef ik aan dat ik de datums van de objecten wil ophalen. Dit gebeurt in allerlei verschillende vormen, bijv. "20ste eeuw", "voor 1950", "1800 - 1900" etc. Niet alle data die ik op deze manier binnenhaal is bruikbaar in mijn concept dus ga ik hier wat filteren...

Ik wil in mijn resultaten alleen jaartallen van 4 tekens, dus in de tweede regel geef ik aan dat de opgehaalde data voor de datums moet voldoen aan een voorwaarde; het moet gestructureerd zijn als jaartal (bijv. "1876").

Daarna stel ik een filter in dat alle jaartallen van een jaar later dan 1500 komen, om de groep objecten wat specifieker te maken.
