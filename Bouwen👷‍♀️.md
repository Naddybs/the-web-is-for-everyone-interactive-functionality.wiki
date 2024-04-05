# Bouwfase: Implementatie interactive functionality with progressive enhancement

In deze fase heb ik de code stap voor stap uitgelegd, waarbij ik diep inga op de interactie en het maken van een POST verzoek. Ik heb er uiteindelijk voor gezorgd dat de code en het design zijn afgestemd op de verschillende lagen van Progressive Enhancement. Dit betekent dat ik nadat ik me meer heb verdiept op progressive enhancement ik eerst een HTML structuur heb gemaakt, vervolgens een CSS stijl heb toegevoegd met daarin de beoordelingssectie weergegeven, en daarna een stap verder ben gegaan door deze sectie te tonen en te verbergen met behulp van een knop. Ik heb ervoor gezorgd dat zelfs als een gebruiker geen JavaScript heeft ingeschakeld op zijn browser of apparaat, hij nog steeds een beoordeling kan achterlaten doordat de sectie standaard wordt weergegeven. 

### code conventies:
<details>

**Browsercompatibiliteit**:  Het zorgen dat mijn website goed werkt in verschillende webbrowsers en op verschillende apparaten, door gebruik te maken van goede HTML, CSS en JavaScript- functies en het testen van de website op verschillende platforms.

**Consistente Structuur**: Mijn code is netjes gestructureerd met consistente inspringing, wat betekent dat het gemakkelijk te lezen en te begrijpen is.

**Comments**: Voeg commentaar toe aan de code om te verklaren/uit te leggen wat het doet. Dit helpt jou en andere om je code te begrijpen.

**Juiste Benamingen**: Ik heb logische en duidelijke namen gegeven aan classes en id's, waardoor het gemakkelijker is om te begrijpen waar elk element voor staat en hoe het wordt gebruikt in de code.
</details>

### principes
<details>
**Toegankelijkheid**: Ik heb ervoor gezorgd dat mijn code toegankelijk is voor mensen met verschillende niveaus van vaardigheden en beperkingen, zodat iedereen de inhoud kan gebruiken en begrijpen.

2. **Progressive Enhancement**: Mijn code is opgebouwd met progressieve verbetering, wat betekent dat het begint met een core functionality en vervolgens geleidelijk verbetert voor gebruikers met geavanceerdere browsers of devices.

**Responsiveness**: Mijn code is responsief, wat betekent dat het zich aanpast aan verschillende schermformaten en apparaten, zodat gebruikers een goede ervaring hebben, ongeacht of ze een telefoon, tablet of desktop gebruiken.

**DRY Code**: Ik heb 'Don't Repeat Yourself' (DRY) principes toegepast, wat betekent dat ik herhaling in mijn code heb geminimaliseerd door herbruikbare componenten te gebruiken en code te minimaliseren waar mogelijk.

**Nesting**: Ik heb de juiste mate van nesting gebruikt in mijn code om een goede structuur te behouden. 
</details>

***
### `Ik heb allereerst een server opgezet en gestart. Hiervoor heb ik een paar stappen ondernomen`;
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

***

### `fetchJson Importeren en Gebruiken`:

``` javascript
import fetchJson from './helpers/fetch-json.js';
const apiUrl = `https://fdnd-agency.directus.app/items/f_list/${9}?fields=*.*.*`;

fetchJson(apiUrl).then((apiData) => {
    console.log(apiData);
});
```
**Hier haal ik de gegevens op van een externe API met behulp van de fetchJson functie. Vervolgens log ik de verkregen data in de console.**

<details><summary>Uitgebreider uitgelegd</summary>
1. Je importeert de functie fetchJson uit een apart bestand genaamd 'fetch-json.js', dat zich bevindt in de 'helpers' map van mijn project.

2. Vervolgens definieer je een URL (apiUrl) voor een specifieke API endpoint, waarvan het de JSON gegevens moet retourneren.

3. Dan roep je de functie fetchJson aan met de apiUrl. Deze functie stuurt een HTTP verzoek naar de opgegeven URL en retourneert de gegevens als JSON.

4. De .then() gebruik je om de gegevens te verwerken zodra ze beschikbaar zijn. Binnen deze functie log ik daarna de verkregen gegevens (apiData) in de console.

</details>

### `Array voor Beoordelingen Aanmaken:`

``` javascript
// hiermee maak je een array aan waarin je de beoordelingen van de gebruiker opslaat
// deze array wordt gebruikt om de beoordelingen van de gebruiker te tonen op de pagina
const algemeen = [] 
```
**Hier maak ik een lege array genaamd 'algemeen' aan om de beoordelingen van gebruikers op te slaan.**

### `Route voor Homepagina Definiëren`:

``` javascript
app.get('/', function (request, response) {
    fetchJson(apiUrl).then((apiData) => {
        response.render('index.ejs', { houses: apiData.data.houses, algemeen: algemeen });
    });
});
```
**Ik definieer een route voor de homepagina waarbij ik de verkregen data van de API doorgeef aan de EJS template om deze te renderen.**

<details><summary>Uitgebreider uitgelegd</summary>
1. Hier definieer je een route voor de homepagina ('/'). Wanneer een gebruiker naar de homepagina navigeert, wordt deze functie uitgevoerd.

2. Binnen deze functie roep je de fetchJson functie aan om gegevens op te halen van de externe API en vervolgens render je de index.ejs met deze gegevens.

3. Je geeft de verkregen huizen en de 'algemeen' array door aan de template, zodat deze informatie kan worden gebruikt bij het renderen van de pagina.

</details>

### `POST Request voor Beoordelingen Verwerken`:

``` javascript
app.post('/', (req, res) => {
    // req.body bevat de data van het formulier
    console.log(req.body);
    algemeen.push(req.body.algemeneBeoordeling);
    // Verwerk de data hier (bijvoorbeeld opslaan in een database)
    // Stuur een response terug, zoals een redirect of een boodschap
    res.redirect(303,'/');
    console.log('Beoordeling opgeslagen');
});
```
**Hier verwerk je het POST verzoek voor het toevoegen van beoordelingen. Je ontvangt vervolgens de beoordeling van het formulier, dan slaat deze op in de 'algemeen' array en stuurt het vervolgens een redirect naar de homepagina.**

<details><summary>Uitgebreider uitgelegd</summary>
1. Hier definieer je een route voor het verwerken van POST verzoeken op de homepagina ('/'). Wanneer een gebruiker dan een formulier opstuurt op de homepagina, wordt deze functie uitgevoerd.

2. Hierna log ik de inhoud van het formulier (req.body) in de console.

3. De beoordeling die de gebruiker heeft achtergelaten wordt vervolgens toegevoegd aan de 'algemeen' array met behulp van de push methode.

4. Tot slot stuur jw een redirect naar de homepagina om de gebruiker terug te sturen naar de pagina na het verzenden van het formulier.

</details>

<img width="800" alt="Schermafbeelding 2024-04-05 om 04 35 22" src="https://github.com/Naddybs/the-web-is-for-everyone-interactive-functionality/assets/144009698/04620640-a2db-4bb8-8fe7-1121ace7dd82">


## `Index.ejs `

``` HTML
    <section class="ranking-field">
        <article class="beoordeling">
            <h3>Beoordeel dit huis</h3>
          <form id="scoreForm" action="/" method="POST">
            <label>Algemene beoordeling</label>
            <input type="range" min="0" max="10" value="0" name="algemeneBeoordeling" class="slider">
            <span class="sliderValue">0</span>

(...andere punten)

            <label>Kamers</label>
            <input type="range" min="0" max="10" value="0" name="kamers" class="slider">
            <span class="sliderValue">0</span>
          <button type="submit" class="submit-ranking">Verstuur beoordeling</button>
            </form>
      </article>
```

<details><summary>Uitgebreider uitgelegd</summary>
1. `<section class="ranking-field">`: Dit is een section met de class "ranking-field". Deze section bevat het formulier voor het beoordelen van een huis.

2. `<form id="scoreForm" action="/" method="POST">`: Dit is een formulier met de id "scoreForm" dat gegevens naar de server stuurt met de methode POST wanneer het wordt verzonden.

5. `<label>Algemene beoordeling</label>`: Dit is een label voor het eerste beoordelingspunt namelijk de algemene beoordeling van het huis.

6. `<input type="range" min="0" max="10" value="0" name="algemeneBeoordeling" class="slider">`: Dit is een slider waarmee gebruikers een beoordeling kunnen geven op een schaal van 0 tot 10 voor het punt "algemene beoordeling".

7. `<span class="sliderValue">0</span>`: Dit is een span element waarin de huidige waarde van de slider wordt weergegeven. Het begint met de waarde 0.

> Dit patroon wordt herhaald voor de andere beoordelingspunten zoals "Locatie", "Prijs", "Oppervlakte", "Ligging" en "Kamers".

9. `<button type="submit" class="submit-ranking">Verstuur beoordeling</button>`: Dit is een knop waarmee gebruikers hun beoordelingen kunnen verzenden naar de server. Wanneer erop wordt geklikt, wordt het formulier verzonden met alle ingevulde gegevens.
</details>

**Dit formulier stelt gebruikers in staat om verschillende punten van een huis te beoordelen door sliders te gebruiken en vervolgens hun beoordelingen te verzenden naar de server wanneer ze op de knop "Verstuur beoordeling" klikken.**


***

### `Beoordelingsresultaten weergeven, if else statement`
**Dit stukje code zorgt ervoor dat beoordelingen worden weergegeven op de pagina, indien beschikbaar, en anders wordt een melding getoond dat er geen beoordelingen zijn ingevoerd.**
``` HTML
    <article class="uitkomsten-beoordeling">
        <h3>Vergelijk de beoordelingen</h3>
        <% if (algemeen.length > 0) { %>
            <% algemeen.forEach(number =>{ %>
                <li class="message">Cijfer algemeen: <%= number %></li>
            <% }) %>
        <% } else { %>
            <li class="message">Cijfer algemeen: No number entered</li>
        <% } %>
      </article>
    </section>
<% }) %>
```
1. **`<article class="uitkomsten-beoordeling">`**: Dit is de section van de pagina waarin de beoordeling resultaten worden weergegeven.

2. **`<% if (algemeen.length > 0) { %>`**: Dit controleert of er beoordelingen zijn om weer te geven. Als de lengte van de `algemeen` array groter is dan 0 (wat betekent dat er beoordelingen zijn), wordt de volgende code uitgevoerd. >>>

3. **`<% algemeen.forEach(number =>{ %>`**: Dit loopt door elke beoordeling in de `algemeen` array en begint een loop om de beoordelingen weer te geven.

4. **`<li class="message">Cijfer algemeen: <%= number %></li>`**: Dit creëert dan een listitem waarin het beoordelingscijfer wordt weergegeven in de section.

5. **`<% } ) %>`**: Dit sluit de forEach loop af die door elke beoordeling in de `algemeen` array loopt.

6. **`<% } else { %>`**: Dit deel van de code wordt uitgevoerd als er geen beoordelingen zijn om weer te geven.

7. **`<li class="message">Cijfer algemeen: No number entered</li>`**: Hier wordt een lijstitem weergegeven met de melding "Geen nummer ingevoerd" om aan te geven dat er geen beoordelingen zijn.

<img width="903" alt="Schermafbeelding 2024-04-05 om 04 18 11" src="https://github.com/Naddybs/the-web-is-for-everyone-interactive-functionality/assets/144009698/c9fb376f-8d98-4dd0-bab1-ed7cfd532048">

***
### `JavaScript, interactieve beoordelingsfunctionaliteit `

**Deze code zorgt ervoor dat wanneer je op een knop klikt om een beoordeling toe te voegen, de sectie met de sliders voor die beoordelingen verschijnt. En wanneer je een slider beweegt, wordt de waarde ervan direct bijgewerkt. Zo kun je gemakkelijk de beoordelingen toevoegen en aanpassen voor elk huis.**

``` JavaScript
// hiermee slecteer je alle ranking buttons
// en voegt een event listener toe aan elke button
// de event listener reageert op een click event
document.querySelectorAll('.ranking-button').forEach(button => {

          // Vind de dichtstbijzijnde parent section van de geklikte button
        // De parent section bevat zowel de button als de ranking-sectie
        // De closest() methode zoekt naar het dichtstbijzijnde element dat voldoet aan de opgegeven selector
        const parentSection = button.closest('.house');

        // Vind de ranking-sectie die direct volgt na de ouder sectie
        const rankingSection = parentSection.nextElementSibling;

    
    rankingSection.classList.add('show-hide-ranking');

    button.addEventListener('click', function() {
  
        // Toggle een class om te tonen/verbergen 
        // De class 'show-ranking' bevat de CSS regels om de ranking-sectie te tonen
        rankingSection.classList.toggle('show-hide-ranking');
    });
});

// hiermee slecteer je alle sliders
document.querySelectorAll('.slider').forEach(slider => {
    // Voeg een event listener toe aan elke slider
    // De event listener reageert op een input event
    // De input event wordt geactiveerd wanneer de waarde van de slider verandert
    slider.addEventListener('input', function() {
        let value = slider.value;
        // Update de tekst van de span die de waarde toont
        // De span die de waarde toont is het volgende element van de slider
        // De nextElementSibling eigenschap geeft het volgende element van het geselecteerde element terug
        slider.nextElementSibling.innerText = value;
    });
});
```
Hier is de uitleg van de JavaScript-code die betrokken is bij het beheren van de beoordelingssectie en het bijwerken van de waarden:

1. ### `Selecteren van alle ranking buttons`:
   - Hier worden alle elementen geselecteerd die de class "ranking-button" hebben. Dit zijn de knoppen waarmee je een beoordeling aan een huis kunt toevoegen.
   - Voor elk van deze knoppen wordt een event listener toegevoegd die reageert op een click- event.

2. ### `Toevoegen van een event listener voor elke knop`:
   - Voor elke knop wordt een event listener toegevoegd die reageert op een click- event.
   - Wanneer er dan op een knop wordt geklikt, wordt er gezocht naar de sectie die het dichtst bij de knop ligt. Dit is de sectie waarin zowel de knop als de beoordelingssectie zich bevinden.
   - Vervolgens wordt de ranking section die direct na de parent section komt, geselecteerd en een specifieke class aan toegevoegd om deze te tonen of te verbergen.

<img width="800" alt="Schermafbeelding 2024-04-05 om 04 11 10" src="https://github.com/Naddybs/the-web-is-for-everyone-interactive-functionality/assets/144009698/4838d133-ad37-4a5b-8e88-d5258d7946ff">


***

3. ### `Selecteren van alle sliders`:
   - Hier worden alle sliders geselecteerd. Dit zijn de input elementen waarmee je de beoordelingen kunt instellen (bijv. algemene beoordeling, locatie, prijs, etc.).
   - Voor elke slider wordt een event listener toegevoegd die reageert op een invoer gebeurtenis.

4. ### `Toevoegen van een event listener voor elke slider`:
   - Voor elke slider wordt een event listener toegevoegd die reageert op een invoergebeurtenis, wat betekent dat de actie wordt geactiveerd wanneer de waarde van de slider verandert.
   - Wanneer de waarde van een slider verandert, wordt de tekst van het element dat direct naast de slider staat bijgewerkt om de nieuwe waarde weer te geven.

<img width="800" alt="Schermafbeelding 2024-04-05 om 04 14 23" src="https://github.com/Naddybs/the-web-is-for-everyone-interactive-functionality/assets/144009698/bb22d4c1-e590-4fc9-860f-b783c4364f28">

***

### `parentSection.nextElementSibling`:
Dit stukje code zoekt naar het volgende element na de variabele `parentSection`, dat is de section die het huis en de beoordelingen bevat. De methode `nextElementSibling` zoekt naar het volgende HTML element na het geselecteerde element.
-  Dus, in dit geval, als `parentSection` naar de section van het huis verwijst, zal `parentSection.nextElementSibling` naar de section van de beoordelingen verwijzen die na de section van het huis komt.

### `slider.nextElementSibling`:
Dit stukje code zoekt naar het volgende element na de variabele `slider`, dat is de slider die wordt gebruikt om de beoordelingen in te stellen. Net als hier boven zoekt de methode `nextElementSibling` naar het volgende HTML element na het geselecteerde element.
-  Dus, in dit geval, als `slider` naar de slider verwijst, zal `slider.nextElementSibling` naar het volgende element na de slider verwijzen, wat in dit geval de span is die de huidige waarde van de slider weergeeft.

**Samengevat, `parentSection.nextElementSibling` wordt gebruikt om de section van de beoordelingen te vinden die na de sectie van het huis komt, en `slider.nextElementSibling` wordt gebruikt om de span te vinden die de huidige waarde van de schuifregelaar weergeeft.**


***

## `Hoe heb ik uiteindelijk progressive enhancement toegepast in de bouwfase?`
_Progressive enhancement tijdens de bouwfase is een belangrijk principe van webdev, omdat het ervoor zorgt dat gebruikers met verschillende browsers en apparaten toegang hebben tot de core functionality van een website, zelfs als ze geen geavanceerde technologieën zoals JavaScript ondersteunen. Hier is hoe ik progressive enhancement heb toegepast tijdens de bouwfase:_

**`Probleem identificeren`**
Toen ik begon met het bouwen en testen van mijn website, realiseerde ik me dat de functionaliteit die ik wilde implementeren, niet zou werken op browsers die geen JavaScript ondersteunen. Dit betekende dat sommige gebruikers het hoofddoel van mijn website niet zouden kunnen bereiken. Dit realiseerde ik me nadat ik mijn website opende op een ander toestel en ik erachter kwam dat mijn site opeens geen inhoud meer had..

<img width="420" alt="Schermafbeelding 2024-04-05 om 04 00 47" src="https://github.com/Naddybs/the-web-is-for-everyone-interactive-functionality/assets/144009698/2bfa0c2e-c134-4871-8b59-1a46dbec39ec">

Thats when it all became clear to me why we do this...

**`Overleg met de docent:`**
Ik besprak mijn zorgen met mijn docent, en samen onderzochten we mogelijke oplossingen om ervoor te zorgen dat alle gebruikers toegang hebben tot de functionaliteit, ongeacht hun browser of apparaat. We kwamen tot de conclusie dat we de section met beoordelingen standaard zouden weergeven onder de sectie met huizen, zelfs als JavaScript niet beschikbaar was. Dit betekende dat alle gebruikers, inclusief degenen zonder JavaScript ondersteuning, de beoordelingen alsnog konden zien en gebruiken.

<img width="700" alt="Schermafbeelding 2024-04-05 om 06 36 50" src="https://github.com/Naddybs/the-web-is-for-everyone-interactive-functionality/assets/144009698/d79305a7-f066-493c-ae23-96cab8b712f8">


**`Technische aanpak:`**
Om dit te bereiken, plaatste ik de code die de show-hide-ranking class toevoegt aan de beoordelingssectie boven het click- event, en gebruikte ik alleen classList.add in plaats van classList.toggle. Hierdoor wordt de beoordelingssection altijd weergegeven, ongeacht de status van JavaScript. Als JavaScript beschikbaar is, kan de gebruiker de section echter nog steeds verbergen en weergeven door erop te klikken, dankzij de toggle-functionaliteit die wordt geactiveerd door het click- event.




