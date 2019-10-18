# Week 1

## Maandag
Op maandag ben ik bij het Tropenmuseum geweest.

Hier is voor het eerste de opdracht gepitcht door Cindy Zalm.

Ook heb ik informatie gekregen over het gebruik van de database van het Nationaal Musea van Wereldculturen.

## Dinsdag
Op dinsdag ben ik begonnen met het ontwikkelen van een concept en heb ik een keuze gemaakt voor een framework. Ik heb voor het React framework gekozen.

Ik kende React qua naam, en heb gehoord dat er veel gave dingen mee mogelijk zijn, dus ik wist eigenlijk direct dat ik graag meer over dit framework wilde leren.

Mijn concept is in de loop van de dag steeds verder ontwikkeld. Cindy vertelde dat een groot gedeelte van de collectie van het NMVW bijna nooit bekeken wordt omdat het niet in de musea staat en er weinig mensen de collectie website bezoeken.

Voor mijn concept wil ik de collectie wat toegankelijker maken voor mensen, en vooral kinderen, die niet weten wat ze zoeken. Dit wil ik doen aan de hand van gamification. Ik wil een spelletje maken waarbij de gebruiker 2 objecten uit de database krijgt voorgeschoteld, waarna een vraag volgt. Zoals bijv. "Welk object is ouder?". Op deze manier wordt de gebruiker uitgedaagd en krijgt hij te maken met veel objecten die hij normaliter niet zou hebben opgezocht. Na het geven van een antwoord, krijgt de gebruiker de mogelijkheid om het object op de website van het NMVW te bekijken en daar meer over het object te leren.

## Woensdag
Op woensdag heb ik mijn concept aan Cindy gepitch. Hiervoor heb ik [een simpel digitaal prototype in Figma gemaakt](https://www.figma.com/proto/QJ36TVr3bBKgosrzrT3mAa/Concept?node-id=1%3A2&scaling=contain) om het concept duidelijker over te brengen.

Cindy leek erg enthousiast, wat natuurlijk erg fijn is.

De rest van de dag heb ik gewerkt met React. Met de hulp van Robert heb ik eindelijk succesvol Create-react-app weten te runnen na ~4 gefaalde pogingen, waardoor ik aan de slag kon met de tutorials over React.

In de middag heb ik een presentatie van Ivo Zandhuis bijgewoond die in ging op de werking van SPARQL en hoe wij hier gebruik van kunnen maken i.c.m. de database van het NMVW. Na deze presentatie heb ik zelf wat geëxperimenteerd met verschillende query's binnen de omgeving die Ivo voor ons beschikbaar heeft gesteld.

## Donderdag
Op donderdag heb ik voornamelijk gefocust op het begrijpen van React en de werking ervan. Hiervoor heb ik een tutorial van 1 uur en 40 minuten bekeken. Aan de hand van de tutorial heb ik een TodoList app gemaakt die met een JSON placeholder communiceert.

Helaas heb ik op donderdag niet zo veel werk kunnen doen als ik gehoopt had door problemen met het openbaar vervoer.

## Vrijdag
Op vrijdag ben ik begonnen met het verwerken van de SPARQL query's in mijn React app. Ik heb een eerste request geschreven die voor nu voldoet aan mijn wensen, maar in de loop van het proces zal ik hier de nodige aanpassingen aan maken.


`SELECT ?cho ?date ?title ?pic WHERE {`

`?cho dc:title ?title .`

`?cho dct:created ?date .`

`?cho edm:isShownBy ?pic .`

 `FILTER (!regex(?date, "voor"))`

 `FILTER (!regex(?date, "-"))`

 `FILTER (!regex(?date, "eeuw"))`

 `FILTER langMatches(lang(?title), "ned")`

`} LIMIT 50`

Hiermee haal ik 50 objecten op waarbij een foto beschikbaar is, de titel beschikbaar is (in het nederlands) en het jaar van creatie. Het jaar van creatie gaat door verschillende filters om te voorkomen dat er resultaten in zitten die niet bestaan uit één jaartal. De strings die "voor", "-" en "eeuw" bevatten zullen niet voorkomen in de resultaten.

Op het moment van schrijven weet ik de 50 objecten in mijn console te vertonen, de volgende stap is om deze objecten te gebruiken in het creëren van componenten.