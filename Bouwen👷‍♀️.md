# Bouwfase: Implementatie interactive functionality with progressive enhancement

In deze fase heb ik de code stap voor stap uitgelegd, waarbij ik diep inga op de interactie en het maken van een POST verzoek. Ik heb er uiteindelijk voor gezorgd dat de code en het design zijn afgestemd op de verschillende lagen van Progressive Enhancement. Dit betekent dat ik nadat ik me meer heb verdiept op progressive enhancement ik eerst een HTML structuur heb gemaakt, vervolgens een CSS stijl heb toegevoegd met daarin de beoordelingssectie weergegeven, en daarna een stap verder ben gegaan door deze sectie te tonen en te verbergen met behulp van een knop. Ik heb ervoor gezorgd dat zelfs als een gebruiker geen JavaScript heeft ingeschakeld op zijn browser of apparaat, hij nog steeds een beoordeling kan achterlaten doordat de sectie standaard wordt weergegeven. 

***
Ik heb allereerst een server opgezet en gestart. Hiervoor heb ik een paar stappen ondernomen;
* `Importeren van Express:`
Hier importeer je het npm pakket express, wat nodig is om een webserver te maken in Node.js.
* `Creëren van een Express app:`
Hier maak je een nieuwe Express applicatie aan, die fungeert als je server.
* `Instellen van de View Engine:`
Hier stel je in dat je server de ejs-template-engine moet gebruiken voor het renderen van dynamische HTML-pagina's.
* `Gebruik maken van Statische Bestanden:`
Hier geef je aan dat de server de 'public' map moet gebruiken voor het serveren van statische bestanden zoals CSS en afbeeldingen.
* `Het Parsen van Request Data:`
Dit stelt de server in om gemakkelijker te werken met request data, zoals gegevens die zijn verzonden via formulieren.
* `De poort instellen om je server op te starten`

In deze "wiki" leg ik uitgebreider uit hoe ik dit doe en wat alles inhoudt.

### fetchJson Importeren en Gebruiken:

``` javascript
import fetchJson from './helpers/fetch-json.js';
const apiUrl = `https://fdnd-agency.directus.app/items/f_list/${9}?fields=*.*.*`;

fetchJson(apiUrl).then((apiData) => {
    console.log(apiData);
});
```
**Hier haal ik de gegevens op van een externe API met behulp van de fetchJson functie. Vervolgens log ik de verkregen data in de console.**

1. Je importeert de functie fetchJson uit een apart bestand genaamd 'fetch-json.js', dat zich bevindt in de 'helpers' map van mijn project.
2. Vervolgens definieer je een URL (apiUrl) voor een specifieke API endpoint, waarvan het de JSON gegevens moet retourneren.
3. Dan roep je de functie fetchJson aan met de apiUrl. Deze functie stuurt een HTTP verzoek naar de opgegeven URL en retourneert de gegevens als JSON.
4. De .then() gebruik je om de gegevens te verwerken zodra ze beschikbaar zijn. Binnen deze functie log ik daarna de verkregen gegevens (apiData) in de console.

### Array voor Beoordelingen Aanmaken:

``` javascript
const algemeen = [];
```
**Hier maak ik een lege array genaamd 'algemeen' aan om de beoordelingen van gebruikers op te slaan.**

### Route voor Homepagina Definiëren:

``` javascript
app.get('/', function (request, response) {
    fetchJson(apiUrl).then((apiData) => {
        response.render('index.ejs', { houses: apiData.data.houses, algemeen: algemeen });
    });
});
```
**Ik definieer een route voor de homepagina waarbij ik de verkregen data van de API doorgeef aan de EJS template om deze te renderen.**

1. Hier definieer je een route voor de homepagina ('/'). Wanneer een gebruiker naar de homepagina navigeert, wordt deze functie uitgevoerd.
2. Binnen deze functie roep je de fetchJson functie aan om gegevens op te halen van de externe API en vervolgens render je de index.ejs met deze gegevens.
3. Je geeft de verkregen huizen en de 'algemeen' array door aan de template, zodat deze informatie kan worden gebruikt bij het renderen van de pagina.

### POST Request voor Beoordelingen Verwerken:

``` javascript
app.post('/', (req, res) => {
    console.log(req.body);
    algemeen.push(req.body.algemeneBeoordeling);
    res.redirect(303, '/');
});
```
**Hier verwerk je het POST verzoek voor het toevoegen van beoordelingen. Je ontvangt vervolgens de beoordeling van het formulier, dan slaat deze op in de 'algemeen' array en stuurt het vervolgens een redirect naar de homepagina.**

1. Hier definieer je een route voor het verwerken van POST verzoeken op de homepagina ('/'). Wanneer een gebruiker dan een formulier opstuurt op de homepagina, wordt deze functie uitgevoerd.
2. Hierna log ik de inhoud van het formulier (req.body) in de console.
3. De beoordeling die de gebruiker heeft achtergelaten wordt vervolgens toegevoegd aan de 'algemeen' array met behulp van de push methode.
4. Tot slot stuur jw een redirect naar de homepagina om de gebruiker terug te sturen naar de pagina na het verzenden van het formulier.

## Index.ejs 
