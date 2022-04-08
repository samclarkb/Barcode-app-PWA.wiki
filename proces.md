### :chart_with_upwards_trend: Proces 

### Week 1
De eerste twee dagen van het van het vak waren in het begin wat overweldigend, maar gelukkig draaide ik al gauw bij en zit ik voor mijn gevoel op het goede spoor. Toen ik een paar weken terug hoorde dat we de app van WAFS tijdens dit vak op Node moest laten draaien, werd ik een beetje zenuwachtig. Vorig jaar tijdens blok tech liep ik tegen ontzettend veel problemen aan, wat er in resulteerde dat ik het blok niet heb gehaald. 

Gelukkig viel het me de eerste week reuze mee. Na de presentaties aangehoord te hebben en samen met wat klasgenoten aan de opdrachten hebben te gewerkt, kwam ik erachter dat het een en ander wel is blijven hangen. Zo begreep ik nog hoe EJS werkte en pakte ik het routen ook aardig snel op. Uiteraard liep ik wel tegen het een en ander aan, maar het verliep vrij soepel.

### Week 2 & 3

Ik had nog nooit gehoord van een manifest.json file, maar zoals ik het interpreteer is het een json file waar je wat algemene informatie over de applicatie in zet. Neem bijvoorbeeld de naam van de app en het icoontje van de app. Je kunt ook aangeven hoe je de app wilt tonen in de browser. Door display op 'standalone' te zetten  wordt de gebruikelijke navigatiebar in de browser niet getoond. Zo krijgt de applicatie meer het uiterlijk van een native app. Wanneer je de display op 'browser' zet, krijt de gebruiker de navigatiebar wel te zien en zal de app meer aanvoelen als een website.

``` JS
"display": "standalone"
```

Door deze link in de head van je HTML te zetten link je de json file met de HTML.
```js
<link rel="manifest" href="manifest.json" />
```

Nadat ik alle info in de manifest.json had gezet en de bovenstaande link in mijn head.ejs gezet, dacht ik dat het zou gaan werken maar helaas was dit niet het geval. Na een lange zoeken kwam ik erachter dat ik het path van de afbeeldingen niet goed had meegegeven. Dit heb ik vervolgens correct aangepast. Nog steeds kreeg ik een error wat te maken had met de grootte van de afbeeldingen. Een medestudent wees mij erop dat voor dit probleem een handige generator bestaat. https://www.simicart.com/manifest-generator.html/ deze generator genereert het icoon naar de juiste afbeeldingen.

<img src='https://github.com/samclarkb/Barcode-app-PWA/blob/main/public/images/manifestWerkend.png' width='500px'/>

Mijn manifest geeft nu geen errors en of waarschuwingen meer, dus dat is top. Het gekke is alleen wel dat ik de manifest.json alleen maar te zien krijg wanneer ik data ophaal. Wanneer ik mij op de home pagina bevindt en op manifest druk, krijg ik 'geen manifest waargenomen' te zien. Ik heb werkelijk waar geen idee hoe ik dit op moet lossen, dus dit ga ik morgen aan een van de leraren vragen. Ik weet ook eerlijk gezegd niet of het normaal is dat ik de manifest.json alleen maar te zien krijg wanneer ik data ophaal.

<img src='https://github.com/samclarkb/Barcode-app-PWA/blob/main/public/images/manifestError.png' width='500px'/>

Ik probeerde een code comment te plaatsen in de manifest.json file, maar tot mijn verbazing kreeg ik toen een error melding. Blijkbaar is het niet toe gestaan om code comments in een json file te plaatsen. 

<img src='https://github.com/samclarkb/Barcode-app-PWA/blob/main/public/images/jsonComment.png' width='500px'/>

Deze week ben ik ook geïntroduceerd aan service worker (hier had ik voorheen nog nooit van gehoord). Een service worker kan een progressive web app bepaalde dingen laten doen die een native app ook kan. Zo kan een service worker er voor zorgen dat content offline getoond kan worden aan de gebruiker en een service worker kan er bijvoorbeeld ook voor zorgen dat je push notifications kan sturen naar de gebruiker.

Als ik opzoek ga naar de definitie van een service worker, wordt er ook veel gesproken over dat het draait op een single thread op achtergrond. Wat dit precies inhoud snap ik niet helemaal. Ik begrijp wel dat de service worker geen toegang heeft tot de DOM en dat hij luistert naar gebeurtenissen die plaatsvinden binnen de app.

Voordat je de service worker kan gebruiken moet je hem eerst registreren. Het is een best practice om dat in een app.js te zetten. De onderstaande code zegt in feite: wanneer de browser service workers ondersteund, registreer de service worker dan.

``` js

if ('serviceWorker' in navigator) {
	window.addEventListener('load', function () {
		navigator.serviceWorker
			.register('../service-worker.js')

			.then(function (registration) {
				return registration.update()
			})
	})
}

```

Omdat de service worker reageert op wat er in de app gebeurd heeft het een andere benadering nodig dan wanneer je 'normale' functies schrijft. In plaats van window gebruik je binnen de service-worker.js het 'self' object. Dus, stel je wilt een functie schrijven die wacht totdat er een bepaalde gebeurtenis gebeurt, schrijf je dat d.m.v. self.addEventListener.

``` js
self.addEventListener('activate', evt => {
	console.log('service worker has been activated')
})
```

Een service worker kan er ook voor zorgen dat de app offline tot op zekere hoogte functioneert. De service worker fungeert als een proxy tussen de browser en de server. Een service worker kan gegevens uit de server halen en die opslaan in de cache, zodat je die in de toekomst (bijvoorbeeld wanneer je offline bent) kunt gebruiken. Dit princiepe wordt pre-caching genoemd. De twee onderstaande afbeeldingen hebben mij geholpen bij het begrijpen van dit principe.

<img src='https://github.com/samclarkb/Barcode-app-PWA/blob/main/public/images/preCaching1.png' width='500px'/>
<img src='https://github.com/samclarkb/Barcode-app-PWA/blob/main/public/images/preCaching2.png' width='500px'/>

Na heel wat struggles en typefouten is het mij gelukt om wat files in de cache op te slaan. Iedere keer dat de service worker opnieuw wordt geïnstalleerd worden de files die in de 'assets' array staan, opgeslagen in de cache. evt.waituntill zorgt ervoor dat, in dit geval, het installeren van de service worker moet wachten totdat de promise is resolved of rejected. 

``` js
const assets = ['/', '/styles/style.css'] // Stuff I want in the cache

// Acts on the install event.
self.addEventListener('install', evt => {
	console.log('service worker has been installed')
	// When the service worker get installed, the service worker will put the assets in the cache for future events
	evt.waitUntil(
		// Basically waits until this function is done. after that the install event will occur
		caches.open(staticCache).then(cache => {
			cache.addAll(assets)
		})
	)
})
```

De volgende stap is om een functie te schrijven die ook daadwerkelijk iets uit de cache ophaalt. Op het moment wordt er alleen iets ingestopt. De onderstaande code zorgt ervoor dat ik data uit de cache haal in plaats vanuit de server. De functie checkt of er iets in de cache staat dat matcht aan evt.request. Wanneer dit het geval is, haalt de functie de data uit de cache in plaats vanuit de server. Dit is precies wat je nodig hebt als je wilt dat je app het ook doet wanneer je geen internetverbinding hebt. Het gene wat achter || staat wordt, in dit geval, uitgevoerd wanneer er geen match is gevonden. Mocht er geen match worden gevonden voert de functie de originele fetch (server) uit. Dit kan je zien als een soort back-up plan.

``` js
// Every time a fetch occur, this function will run
self.addEventListener('fetch', evt => {
	// if the cache contains something with evt.request than return it from the cache instead of the server.
	evt.respondWith(
		caches.match(evt.request).then(cacheRes => {
			return cacheRes || fetch(evt.request) // If the cache is empty, than run the original fetch from the server.
		})
	)
})
```

Tof om te zien dat de app gewoon werkt wanneer er geen internetverbinding is.

<img src='https://github.com/samclarkb/Barcode-app-PWA/blob/main/public/images/offline.png' width='500px'/>

Het probleem dat de manifest.json niet te zien was op home.ejs heb ik ook opgelost. Declan wees me erop dat mijn manifest.json niet in de body zat in plaats van in de head. Na heel lang zoeken, wees een medestudent mij erop dat mijn html tag voor de body werd afgesloten...

``` js
<html lang="en"></html>
	<head>
		<%- include('layout/head'); %>
	</head>
```

<img src='https://github.com/samclarkb/Barcode-app-PWA/blob/main/public/images/headError.png' width='500px'/>

Ik heb een offline fallback pagina gemaakt voor pagina's die niet worden opgeslagen in de cache. Door de volgende catch achter de fetch te zetten:

``` js
.catch(() => caches.match('/offline'))
```
Om de applicatie te optimaliseren heb ik een paar dingen toegevoegd. Eén daarvan is Minify, Minify is een NPM package die files kleiner maakt. Het gebruik van kleinere files heeft vervolgens weer een positieve bijdrage aan de performance van de app. Door de ondersteunde code in mijn package.json te zetten, kan ik de gecomprimeerde files aanroepen in mijn code.

``` js
"minify-barcode-js": "minify ./public/scripts/modules/barcode.js > ./public/scripts/modules/barcode.min.js",
"minify-ui-js": "minify ./public/scripts/modules/ui.js > ./public/scripts/modules/ui.min.js",
"minify-css": "minify ./public/styles/style.css > ./public/styles/style.min.css"
```

Zie het verschil aan bestandsgrootte tussen voor en na het toepassen van minify op de file: barcode.js:

<img src='https://github.com/samclarkb/Barcode-app-PWA/blob/main/public/images/beforeMinify.png' width='450px'/>
<img src='https://github.com/samclarkb/Barcode-app-PWA/blob/main/public/images/afterMinify.png' width='450px'/>

Voor extra optimalisatie heb ik het de srcset property toegepast op de image op de resultaten pagina. De srcset property laat de browser checken welke van de opgegeven mogelijkheden het beste uitkomt.

```js
<img src="<%=product.image_url %>"
  srcset="
  <%= product.image_url %> 800w, 
  <%= product.image_small_url %> 400w, 
  <%= product.image_thumb_url %> 200w"
  alt="Product image"
/>
```




