# React

Voor dit project heb ik gebruik gemaakt van het React framework.

### Wat is React?
React is een framework dat is ontwikkeld door Facebook en de community. Het wordt tot op de dag van vandaag ook onderhouden door Facebook en de community.

React is ontwikkeld door Facebook, omdat ze een behoefte hadden voor een framework naar wens waar ze Facebook op konden bouwen.

React is, net als andere frameworks, vooral bedoeld om single page (web)apps te maken waarbij er data wordt ingeladen vanuit een externe bron, zoals bijvoorbeeld een API.

Bij React werk je met herbruikbare componenten, dit zijn stukjes code die je een keer schrijft, maar meerdere keren kunt gebruiken binnen je website.

### Hoe gebruik je React?
Draai create-react-app in je CLI.

```npm i create-react-app```

Lees de [documentatie](https://reactjs.org/docs/getting-started.html).

### Waarom een framework?
Frameworks zijn handig omdat het het maken van websites en voornamelijk web apps simpeler en sneller maakt. Ook houd je er een gestructureerde bestanden indeling aan over.
Vooral wanneer je werkt met dynamische data en interactie, is het gebruik van een framework handig.
In frameworks kun je gebruik maken van componenten, dit zijn stukjes code die je vaker kunt laten terugkomen in je website terwijl je ze maar een keer hoeft te schrijven.
Een framework versimpelt het proces van het weergeven van data in de DOM, zo kun je de content op de pagina laten veranderen zonder dat hier een refresh of redirect voor nodig is.
Door de opzet van frameworks wordt eigenlijk alle content van de website opgehaald zonder dat je hiervoor naar een andere pagina hoeft te navigeren. De content is er dus al, en wordt alleen verborgen of getoond, wat er voor zorgt dat je website of web app erg snel aanvoelt voor de gebruiker.

### Wat zijn de voordelen van React?
* React maakt gebruik van een virtual DOM en een real DOM. De virtual DOM is een kopie van de real DOM. Wanneer er iets veranderen moet binnen de pagina, bijv. omdat er nieuwe data wordt ontvangen of de gebruiker een actie onderneemt, wordt deze wijziging doorgevoerd in de virtual DOM. Direct daarna wordt de virtual DOM vergeleken met de real DOM. De verschillen tussen de content in de virtual en real DOM kunnen op deze manier worden vastgesteld. Nu de verschillen duidelijk zijn, worden alleen de elementen waar iets aan veranderd is geüpdatet in de real DOM, wat dus betekent dat de pagina niet helemaal opnieuw opgebouwd hoeft te worden, alleen de elementen waar wijzigingen in zijn doorgevoerd.

* React is ook open source, wat inhoud dat iedereen de code van React kan bekijken en hier bugs aan kan geven. Zo worden fouten sneller ontdekt en opgelost, wat voor een stabieler framework zorgt.

* React heeft een neerwaartse data flow. Dit houd in dat data gemakkelijk naar een niveau lager (child) gestuurd kan worden, maar niet zo gemakkelijk naar een niveau hoger (parent). Dit zorgt ervoor dat je code stabiel is, en een verandering in een child niet zomaar de data van zijn parent aan past.

* Verder heeft React ook een grote user base. React is het meest gebruikte framework van dit moment, wat er voor zorgt dat er veel documentatie en uitleg te vinden is op het internet.

* De error messages zijn super duidelijk. Ze geven precies aan waar de fout zit en wat er fout gaat.

### Wat zijn de nadelen van React?
* React, wordt in zijn totaliteit geladen wanneer een gebruiker jouw site bezoekt. Wanneer jij maar bepaalde onderdelen van React gebruikt, worden er dus ook onnodige bestanden opgehaald waardoor je site langzamer is dan wat mogelijk zou zijn. Sommige frameworks, zoals Svelte, laden alleen de onderdelen van Svelte in die daadwerkelijk gebruikt worden.

* React gebruikt ook JSX, wat eigenlijk een soort mix van JS en HTML is. Dit gebruikt een andere syntax dan HTML, waardoor je moeite moet doen om de HTML syntax die je in je hoofd hebt om te zetten naar de JSX syntax.

* Verder zijn frameworks soms gewoon onnodig. Wanneer jij een simpele one-pager hebt waar weinig met dynamische data/interactie wordt gedaan, is het onnodig om een framework te gebruiken.

## Mijn ervaring met React
Mijn ervaring met React kende pieken en dalen.
De eerste week had ik ontzettend veel moeite met het begrijpen van React en wat het precies voor je doet.
Ik heb in deze week vooral veel tutorials bekeken en simpele dingen geprobeerd.
Zelfs aan het einde van het project vind ik het werken met de JSX syntax erg onnatuurlijk omdat ik zo gewend ben aan plain HTML/JS/CSS.
Af en toe dacht ik: "NU begrijp ik het eindelijk" maar dit gevoel was meestal binnen een half uur weer helemaal weg wanneer ik weer allerlei bugs kreeg...

Wat ik fijn vond:
* Het concept van herbruikbare componenten is heel chill
* Er is veel informatie over React te vinden op het internet
* Het meegeven van props aan een component is simpel, en dit had ik ook redelijk snel door
* De werking van frameworks in het algemeen vind ik fijn, het resultaat is een super snelle website/gebruikerservaring

Wat ik minder fijn vond:
* Werken in JSX
* Het kwartje over hoe je React moet gebruiken viel erg laat (dag voor beoordeling)
* Het nadenken in de bestandsstructuur van React kostte me heel veel moeite
* Met het deployen van de code liep ik tegen vele errors aan, waardoor ik na 3 uur nogsteeds niets gedeployed heb (dit is niet perse een React probleem, maar ik liep er wel tegen aan).
* De React community is heel groot, waardoor er online veel verschillende antwoorden zijn op 1 vraag. Hierdoor kon ik moeilijk bepalen wat nou de beste manier is om het probleem in kwestie op te lossen
* Een vervolg op het vorige punt; React bestaat al behoorlijk lang en veel gebruikers weten al veel van React af. Sommige antwoorden op het internet gaan er van uit dat je React al goed kent. Als ik termen in oplossingen tegen kom die ik niet ken, moet ik die termen weer opzoeken. Zo kan een zoekopdracht voor een simpel probleem leiden tot een uur lang nieuwe termen proberen te begrijpen. Ik wil React zo goed mogelijk begrijpen.