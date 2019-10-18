# Week 1

## Maandag
Op maandag ben ik bij het Tropenmuseum geweest.

Hier is de overkoepelende opdracht gepitcht door Cindy Zalm.

Ik zal de aankomende weken te werk gaan voor het Nationaal Musea van Wereldkunde, ookwel het NMVW. Het NMVW heeft een gigantische collectie, maar er is maar een klein gedeelte van deze collectie die tentoon wordt gesteld in een van de musea van het NMVW. De rest van de collectie is online zichtbaar, maar hier komen niet veel mensen op af. De website waarop de collectie zichtbaar is, is vooral gericht op mensen die al weten wat ze zoeken. Aan ons de opdracht om de site/collectie aantrekkelijk te maken voor een grotere doelgroep en dus ook voor mensen die niet zo goed weten wat ze zoeken.

Ook heb ik informatie gekregen over het gebruik van de database van het Nationaal Musea van Wereldculturen. Ik heb de basics van de opzet van SPARQL geleerd, later deze week zal ik hier meer over leren wanneer Ivo Zandhuis een presentatie komt geven.

## Dinsdag
Op dinsdag ben ik begonnen met het ontwikkelen van een concept en heb ik een keuze gemaakt voor een framework. Ik heb voor het React framework gekozen.

Ik kende React qua naam, en heb gehoord dat er veel gave dingen mee mogelijk zijn, dus ik wist eigenlijk direct dat ik graag meer over dit framework wilde leren.

Mijn concept is in de loop van de dag steeds verder ontwikkeld. Cindy vertelde dat een groot gedeelte van de collectie van het NMVW bijna nooit bekeken wordt omdat het niet in de musea staat en er weinig mensen de collectie website bezoeken.

Voor mijn concept wil ik de collectie wat toegankelijker maken voor mensen, en vooral kinderen, die niet weten wat ze zoeken. Dit wil ik doen aan de hand van gamification. Ik wil een spelletje maken waarbij de gebruiker 2 objecten uit de database krijgt voorgeschoteld, waarna een vraag volgt. Zoals bijv. "Welk object is ouder?". Op deze manier wordt de gebruiker uitgedaagd en krijgt hij te maken met veel objecten die hij normaliter niet zou hebben opgezocht. Na het geven van een antwoord, krijgt de gebruiker de mogelijkheid om het object op de website van het NMVW te bekijken en daar meer over het object te leren.

Met het opzetten van React ben ik tegen wat dingen aangelopen. Ik wil graag "Create-react-app" gebruiken, maar ik loop bij het uitvoeren van deze command halverwege het proces tegen permission errors aan.

## Woensdag
Op woensdag heb ik mijn concept aan Cindy gepitch. Hiervoor heb ik [een simpel digitaal prototype in Figma gemaakt](https://www.figma.com/proto/QJ36TVr3bBKgosrzrT3mAa/Concept?node-id=1%3A2&scaling=contain) om het concept duidelijker over te brengen.

Cindy leek erg enthousiast, wat natuurlijk erg fijn is.

De rest van de dag heb ik gewerkt met React. Met de hulp van Robert heb ik eindelijk succesvol Create-react-app weten te runnen na ~4 gefaalde pogingen, waardoor ik aan de slag kon met de tutorials over React. De oplossing voor dit probleem was het clearen van mijn cache en het runnen van de terminal als Admin.

In de middag heb ik een presentatie van Ivo Zandhuis bijgewoond die in ging op de werking van SPARQL en hoe wij hier gebruik van kunnen maken i.c.m. de database van het NMVW. Na deze presentatie heb ik zelf wat geëxperimenteerd met verschillende query's binnen de omgeving die Ivo voor ons beschikbaar heeft gesteld.

## Donderdag
Op donderdag heb ik voornamelijk gefocust op het begrijpen van React en de werking ervan. Hiervoor heb ik [een tutorial van 1 uur en 40 minuten bekeken](https://www.youtube.com/watch?v=sBws8MSXN7A) en stap voor stap gevolgd. Aan de hand van de tutorial heb ik een TodoList app gemaakt die met een JSON placeholder communiceert. De tutorial is erg nuttig geweest om een beetje bekend te worden met de syntax van React. Wel zijn er veel dingen in de tutorial die voor mij nog wat onbekend waren en waar vanuit werd gegaan dat je weet hoe het werkt, bijvoorbeeld arrow functions.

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

Later, met de hulp van mijn groepsgenoten, heb ik al een paar aanpassingen aan mijn query gedaan.

`SELECT ?cho ?date ?title ?type ?pic WHERE {`

`?cho dc:title ?title .`

`?cho dct:created ?date .`

`?cho edm:isShownBy ?pic .`

`?cho dc:type ?type .`

`FILTER (xsd:integer(?date))`

`FILTER langMatches(lang(?title), "ned")`

`} LIMIT 250`

Ik ben ook meerdere problemen tegengekomen. Ik wil alleen objecten ophalen, en geen foto's. Zo wil ik de gebruiker niet 2 foto's voorschotelen, aangezien het antwoorden op vragen als "Welk object is ouder?" bij 2 foto's niet erg leuk is. Ik wil dus alleen fysieke objecten naast elkaar zetten, maar ik weet nog niet hoe ik dit in mijn query moet verwerken. Ik heb in de #tech-track aangegeven dat ik tegen dit probleem ben aangelopen, misschien dat iemand anders weet hoe dit moet. Ondertussen ben ik zelf ook hard op zoek naar een manier waarop ik dit kan realiseren.

Als ik alleen de objecten heb, wil ik ook bepaalde objecttypen niet weergeven, denk aan bijv. Munten, waar vaak een jaartal op staat.

Wel is het gelukt om data op te halen vanuit de database met SPARQL. Ik heb de data in mijn React applicatie verwerkt door de titels van de entries te plaatsen als Todo Items in de TodoList applicatie. Ik weet nu dus hoe ik de data in mijn app verwerk, hier kan ik maandag mee verder gaan.