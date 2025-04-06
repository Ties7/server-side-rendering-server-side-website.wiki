#sprint 8 en 9

3/3
Ik heb vandaag een briefing en debriefing gedaan voor mijn nieuwe opdrachtgever. Daar heb ik geleerd om nog beter briefing vragen op te stellen.
Ook heb ik mijn project klaargezet met node en liquid wat weer even puzzelen was met partials etc maar uiteindelijk is het gelukt.

4/3
Vandaag ben ik iets verder gegaan met mijn i love web. Ik heb mijn schetsen bijgewerkt, omdat ik een ander design wou en heb ook bijna alles in html en css gezet.
figma: https://www.figma.com/design/0pL45pYX0FQTBxKAOkdoea/Untitled?node-id=0-1&t=QV2iPYkqiZ8dKYF5-1

5/3
Vandaag heb ik geschetst een wireframe gemaakt en een uml diagram gemaakt.
Daarvan heb ik geleerd wat een uml diagram is en Viresh heeft mijn beter uitgelegd hoe url's werken en hoe je daarmee specifieke data op kan halen, omdat ik dat nog een beetje moeilijk vind. Daar heb ik ook de website van directus voor gebruikt.

6/3
Vandaag ben ik verder gegaan met de voorbereiding voor mijn herkansing.
En ook heb ik wat programmeer video's op youtube gekeken. 
playlist: https://www.youtube.com/watch?v=A89FMtIkWKc&list=PLYqtAmY412HfORQbAS0GbtvbP92y5cT_9

7/3
Ik heb vandaag mensen geholpen met hun code vragen en wat mensen hebben mij geholpen met wat vragen. Daarna heb ik lekker 45min in de zon gezeten en ben daarna verder gegaan aan de html van de website voor de opdrachtgever.
Om 1 uur hadden we een we love web van Cassie Evans. Ik heb mijn notities omgezet tot een kleine samenvatting van het college:

Cassie Evans die bij GSAP werkt. Ze vertelde over GSAP wat een grote animatielibrary is waarmee je eigenlijk alles kunt animeren. Omdat het zo uitgebreid is kan het wat veel zijn. Maar het is een hele efficiënte tool wat veel tijd en geklooi scheelt.

Ze legde uit dat GSAP je veel controle geeft over animaties waardoor je ze helemaal kunt customizen. Ze vergeleek GSAP met een gereedschapskist vol handige tools waarbij performance een grote rol speelt. Dit betekent dat de animaties niet alleen mooi, maar ook snel en soepel zijn. Performance is daarom ook heel belangrijk bij gsap.

Een van haar favoriete dingen van GSAP is GSAP Utils wat een verzameling handige hulpmiddelen zijn die animaties nog makkelijker maken. Ook zei ze dat ease het belangrijkste van animaties is (de manier waarop een animatie verstelt/vertraagt).

Ten slotte had ze het over functies zoals matchmedia voor responsive animaties, een helper function die het programmeren makkelijker maakt, zoals het genereren van willekeurige waarden en herbruikbare animaties. En als laatste over container animations waarmee je animaties kunt groeperen.

Ik heb best veel geleerd, ik wist namelijk niet eens wat GSAP was, ik had er ook nog nooit van gehoord. Ik ben best benieuwd hoe je dit dan zou moeten toepassen, dus hoe je ook daadwerkelijk iets complex makkelijker kan animeren door GSAP te gebruiken. Het engels luisteren ging goed en begreep eigenlijk alles, alleen was het bijhouden wat ze zei in mijn notities eerst ff een uitdaging, omdat ik het eerst helemaal ging vertalen. Uiteindelijk heb ik het gewoon in het engels opgeschreven.

12/3

filteren op naam: https://fdnd.directus.app/items/person/?sort=name

filteren op naam die begint met d: https://fdnd.directus.app/items/person/?fields=name&filter[name][_istarts_with]=d

filteren op naam die begint met d of k: https://fdnd.directus.app/items/person/?fields=name&filter={%22_or%22:[{%22name%22:{%22_istarts_with%22:%22d%22}},{%22name%22:{%22_istarts_with%22:%22k%22}}]}

https://fdnd.directus.app/items/person/?fields=name&filter[_or][0][name][_starts_with]=D&filter[_or][1][name][_starts_with]=k

filteren op naam en birthdate die iets hebben ingevuld: https://fdnd.directus.app/items/person/?fields=name,birthdate&filter[birthdate][_nnull]

filteren op de naam en birthdate van mensen die in 2002 geboren zijn: https://fdnd.directus.app/items/person/fields=name,birthdate&filter[year(birthdate)][_eq]=2002

Haal een lijst van alle unieke fav_tag op, en laat zien hoeveel mensen die tag hebben: https://fdnd.directus.app/items/person/?fields=fav_tag&filter[fav_tag][_nnull]=true&aggregate[count]=*&groupBy=fav_tag


date: Je kan de datum filteren met dit (date: "%a, %b %d, %y"), ook kan je ook de tijd tonen door (%H:%M) te gebruiken.
downcase: met downcase kan je woorden/zinnen omzetten naar alleen kleine letters ({{ "Ties Beeftink" | downcase }}, dit word dan ties beeftink)
remove-first: 
times
round

14/3
wat gaat goed in de studio en wat minder? Het met andere samenwerken gaat goed, daar is de opstelling goed voor. Het zelfstandig werken is alleen wel lastiger doordat je in een redelijk grote ruimte zit zonder muren of schermen. Ook stinkt het vaak hier en veel direct zonlicht komt er niet binnen.

17/3
1. bepaal eerst de core functionality van wat je gaat maken.
2. Bouw de functionaliteit met de simpelste techniek (html, klein beetje mobile first css)
3. Voeg daarna extra enhancements toe met css en client-side js, om de user experience te verbeteren.

19/3
Vandaag heb ik geleerd over ui states. Daarbij is het belangrijk om goede feedback en feedforward te hebben zodat de gebruiker weet wat er gebeurd op de website (labels, button states etc)(
Ik ga eerst de empty state maken en later wil ik ook de loading state toevoegen.

24/3
Ik heb vandaag in codepen een text en audio element uitgewerkt rekening houdend met de core functionalities.
https://codepen.io/TiesBeeftink/pen/xbxzjoz
Ook heb ik de progressive enhancement deeltaak voor een deel al afgekregen.

26/3
Ik heb nog beter geleerd wat progressive enhancement is. Het heeft 3 stappen, de core functionality bepalen, bouwen met simpelste html dat het werkt, extra enhancements toevoegen met css, js..
Wat ik heel interessant vond was @support, hiermee kan je bepaalde css pas laten uitvoeren als de browser bepaalde css ondersteund. Hiermee kan je zorgen dat je website het altijd doet.  Ik heb daar zelf nog niet heel veel mee 

28/3
we <3 love web van Ischa Gast. Notes:
## Ischa Gast
toegankelijkheid
hema niet toegankelijk met screenreader
tim berners-lee: het internet is voor iedereen
visuele, motorisch, auditief, cognitief, moe, oud
gebruik correcte html, koppen structuur, goede links, goede focus styles, goed kleur contrast, 
pas achter problemen komen als het getest word door mensen met beperking
pagespeed insight, 
tpgi voor contrast

4/4
Sprint 9

1.Ik kan uitleggen wat NodeJS is en waarvoor het gebruikt wordt
2
https://github.com/Ties7/the-web-is-for-everyone-interactive-functionality/blob/main/server.js 
2.Ik weet wat het doel van package.json is en heb hier aanpassingen ingemaakt
1
3.Ik heb met npm packages geïnstalleerd en gebruikt in het bestand server.js
3
https://github.com/Ties7/the-web-is-for-everyone-interactive-functionality?tab=readme-ov-file#installatie 
4.Ik kan met commando’s in de terminal een Node JS project stoppen en starten
2
https://github.com/Ties7/the-web-is-for-everyone-interactive-functionality?tab=readme-ov-file#installatie 
5.Ik weet waarom ik mijn Node JS project regelmatig moet herstarten en kan dit uitleggen
2
6.Ik heb een strategie voor debuggen in Node JS
2
https://github.com/Ties7/the-web-is-for-everyone-interactive-functionality/blob/main/server.js#L53 
7.Ik kan uitleggen wat Express.js doet en waarom het nodig is om met NodeJS een website te bouwen
1
https://github.com/Ties7/the-web-is-for-everyone-interactive-functionality/blob/main/server.js#L58 
8.Ik weet wat routes zijn en kan zelf een nieuwe route aanmaken
3
https://github.com/Ties7/the-web-is-for-everyone-interactive-functionality/blob/main/server.js#L48 
9.Ik weet wat request en response argumenten zijn in een functie voor het laden van data
1
https://github.com/Ties7/the-web-is-for-everyone-interactive-functionality/blob/main/server.js#L48 
10.Ik heb gebruik gemaakt van een request parameter om specifieke data te laden
1
https://github.com/Ties7/the-web-is-for-everyone-interactive-functionality/blob/main/server.js#L49 
11.Ik kan uitleggen wat Liquid doet en waarom het nodig is om met Express.js een website te maken
2
https://github.com/Ties7/the-web-is-for-everyone-interactive-functionality/blob/main/views/stekjes.liquid 
12.Ik weet hoe ik data naar Liquid verstuur om dit te gebruiken bij het renderen van een pagina
3
https://github.com/Ties7/the-web-is-for-everyone-interactive-functionality/blob/main/server.js#L33 
13.Ik weet hoe ik Liquid filters toe kan passen en waar ik kan vinden hoe die werken
2
https://github.com/Ties7/the-web-is-for-everyone-interactive-functionality/blob/main/server.js#L27 
14.Ik heb een nieuwe route gemaakt en nieuwe data meegegeven aan een Liquid view
2
https://github.com/Ties7/the-web-is-for-everyone-interactive-functionality/blob/main/server.js#L51 
15.Ik weet waar een foreach loop voor gebruikt wordt en pas het toe in een Liquid view om HTML te renderen
3
https://github.com/Ties7/the-web-is-for-everyone-interactive-functionality/blob/main/views/stekjes.liquid#L26 
16.Ik kan in Liquid een controle maken waarmee de avatar niet getoond wordt als deze niet in whois.fdnd.nl is ingevuld
1

17.Ik heb een strategie voor debuggen in Liquid
2

18.Ik kan data fetchen uit een REST API
3
https://github.com/Ties7/the-web-is-for-everyone-interactive-functionality/blob/main/server.js#L27 
19.Ik snap het verschil tussen HTTP requests van de methodes GET en POST
3
https://github.com/Ties7/the-web-is-for-everyone-interactive-functionality/blob/main/server.js#L26 
https://github.com/Ties7/the-web-is-for-everyone-interactive-functionality/blob/main/server.js#L58 
20.Ik kan data uit een REST API filteren of sorteren
1 / 2
https://github.com/Ties7/the-web-is-for-everyone-interactive-functionality/blob/main/server.js#L51 
21.Ik snap wat het async keyword doet in JavaScript code
1

22.Ik weet wat het doel is van een try/catch block en kan het gebruiken bij het parsen van JSON
0

23.Ik begrijp het verschil tussen client-side JavaScript en server-side JavaScript en wanneer ik welke het handigst in kan zetten
1
https://github.com/Ties7/the-web-is-for-everyone-interactive-functionality/blob/main/views/stekjes.liquid#L50-L110 
https://github.com/Ties7/the-web-is-for-everyone-interactive-functionality/blob/main/server.js 
24.Ik kan formulier data die is ge-POST opslaan in een variabele op de server en gebruiken bij het renderen van een pagina
1
https://github.com/Ties7/the-web-is-for-everyone-interactive-functionality/blob/main/server.js#L58-L89  ???
25.Ik kan formulier data die is ge-POST door middel van een POST of PATCH HTTP request opslaan in de REST API
1
https://github.com/Ties7/the-web-is-for-everyone-interactive-functionality/blob/main/server.js#L58-L89  ???

