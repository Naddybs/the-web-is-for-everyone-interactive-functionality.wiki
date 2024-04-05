# Testfase gebruiksvriendelijkheid
Tijdens deze fase heb ik mijn website getest om ervoor te zorgen dat deze goed werkt en gebruiksvriendelijk is. Ik heb een code design review gehouden om feedback te verzamelen en eventuele problemen op te lossen. Ik wilde er ook voor zorgen dat de website goed werkt op verschillende apparaten en browsers, inclusief oudere versies. 

***
## `Browser compatibility- introducing browser stack`
Tijdens deze fase heb ik gebruik gemaakt van de browserstack extensie om mijn website te testen op verschillende apparaten met verschillende browsers en versies. Dit is een belangrijke stap om ervoor te zorgen dat mijn website goed functioneert en er consistent uitziet op verschillende platformen. 
> This is the moment i was humbled..

### `Resultaten`
Een van de resultaten die ik kreeg was bijvoorbeeld van `Chrome 49 op Windows XP`. Hier ontdekte ik dat JavaScript niet werd ondersteund. Dit betekende dat de interactieve functionaliteit van de website niet beschikbaar was voor gebruikers op dit specifieke apparaat en browser combinatie. Dit had ook invloed op de weergave van de input gegevens, omdat ik deze functionaliteit ook met JavaScript had gebouwd. Hoewel POST verzoeken nog steeds werkten en gegevens konden worden verzonden en ontvangen door de server, was de lay out van de website niet correct.

<details><summary>Resultaat</summary>
<img width="1440" alt="Schermafbeelding 2024-04-05 om 05 08 27" src="https://github.com/Naddybs/the-web-is-for-everyone-interactive-functionality/assets/144009698/e44e3c89-291b-4829-b8e0-95979b828bcc">

<img width="1440" alt="Schermafbeelding 2024-04-05 om 05 08 56" src="https://github.com/Naddybs/the-web-is-for-everyone-interactive-functionality/assets/144009698/1e9b3084-2c24-4994-9d5a-083c782741bb">
</details>

- Een ander voorbeeld is de test met` Chrome op een iPad Mini uit 2021`. Hier werkte de interactie met JavaScript goed en was de functionaliteit van de website beschikbaar. Echter was de lay out van de website niet helemaal juist en de styling was niet perfect. Dit kan te maken hebben met de verschillen in schermgrootte...

<details><summary>Resultaat</summary>
![Uploading Schermafbeelding 2024-04-05 om 05.06.17.png…]()

<img width="1440" alt="Schermafbeelding 2024-04-05 om 05 05 56" src="https://github.com/Naddybs/the-web-is-for-everyone-interactive-functionality/assets/144009698/8557763b-47dd-4111-a752-efe2580415c3">
</details>
- Bij de test met `een Samsung Galaxy A11` was de interactie met JavaScript ook in orde, maar bleken de responsiveness en de lay out van de website nog steeds niet perfect te zijn. Dit kan wijzen op problemen met het optimaliseren van de website voor verschillende schermformaten en apparaten.
> Im sensing a patern 🤡

<details><summary>Resultaat</summary>
<img width="1440" alt="Schermafbeelding 2024-04-05 om 05 03 27" src="https://github.com/Naddybs/the-web-is-for-everyone-interactive-functionality/assets/144009698/21065e9d-4df4-4a50-ba41-3e32a9ee2fdd">

<img width="1440" alt="Schermafbeelding 2024-04-05 om 05 03 40" src="https://github.com/Naddybs/the-web-is-for-everyone-interactive-functionality/assets/144009698/37c143ec-4b72-4501-ad9e-19bbbbeb2344">
</details>

- Tot slot, bij het testen op `een verouderde versie van de Edge browser op Windows`, merkte ik dat de lay out niet mooi werd weergegeven en dat sommige CSS stijlen niet correct werden toegepast. Echter, de functionaliteit van het formulier en de POST verzoeken werkten zoals verwacht. Opmerkelijk was dat de sectie die standaard werd weergegeven, het click event op de knop overbodig maakte.

<details><summary>Resultaat</summary>
<img width="1440" alt="Schermafbeelding 2024-04-05 om 05 07 18" src="https://github.com/Naddybs/the-web-is-for-everyone-interactive-functionality/assets/144009698/f5d8c3a7-8e38-4666-9a76-f4a078b079fd">
<img width="1440" alt="Schermafbeelding 2024-04-05 om 05 07 31" src="https://github.com/Naddybs/the-web-is-for-everyone-interactive-functionality/assets/144009698/5e768f25-3663-4507-8d28-b6ee2ce6600a">
</details>

**`Probleem identificeren door het testen`**
Toen ik begon met het bouwen en testen van mijn website, realiseerde ik me dat de functionaliteit die ik wilde implementeren, niet zou werken op browsers die geen JavaScript ondersteunen. Dit betekende dat sommige gebruikers het hoofddoel van mijn website niet zouden kunnen bereiken. Dit realiseerde ik me nadat ik mijn website opende op een ander toestel en ik erachter kwam dat mijn site opeens geen inhoud meer had.. (zie bouwfase voor oplossing)

<img width="600" alt="Schermafbeelding 2024-04-05 om 04 00 47" src="https://github.com/Naddybs/the-web-is-for-everyone-interactive-functionality/assets/144009698/2bfa0c2e-c134-4871-8b59-1a46dbec39ec">

Thats when it all became clear to me why we do this...

***
## `Browser element support- using 'can i use'`

<details><summary>resultaten</summary>
<img width="1440" alt="Schermafbeelding 2024-04-02 om 13 50 50" src="https://github.com/Naddybs/the-web-is-for-everyone-interactive-functionality/assets/144009698/9dce91bf-104a-468c-8ce8-2920693d6f81">
<img width="1440" alt="Schermafbeelding 2024-03-25 om 11 51 15" src="https://github.com/Naddybs/the-web-is-for-everyone-interactive-functionality/assets/144009698/de3b0cb8-3f0b-4243-b9ef-6187ff3b9476">
<img width="1424" alt="Schermafbeelding 2024-03-25 om 11 52 13" src="https://github.com/Naddybs/the-web-is-for-everyone-interactive-functionality/assets/144009698/982a5b69-49c0-41e8-bc0e-22921376eb64">
<img width="1400" alt="Schermafbeelding 2024-03-27 om 08 00 26" src="https://github.com/Naddybs/the-web-is-for-everyone-interactive-functionality/assets/144009698/39af2c61-9b92-4c60-8f29-47d02972d3e6">
<img width="1440" alt="Schermafbeelding 2024-03-27 om 08 08 06" src="https://github.com/Naddybs/the-web-is-for-everyone-interactive-functionality/assets/144009698/060b14f8-d2af-43f9-8a18-aafdab98422e">
</details>

**Tijdens deze fase heb ik ook gebruik gemaakt van de website 'Can I Use' om te controleren hoe goed de verschillende HTML, CSS en JavaScript elementen worden ondersteund door verschillende browsers. Dit hielp me om inzicht te krijgen in de compatibiliteit van mijn code met verschillende browserversies.**

### Wat viel me op?
Wat me opviel, was dat de meeste elementen die ik heb gebruikt een hoge browser ondersteuning hebben, vaak rond de 96 procent. Dit betekent dat deze elementen vrijwel overal goed worden weergegeven en goed functioneren, waardoor de gebruikerservaring consistent blijft.

Echter, een interessant punt dat ik ontdekte was dat de CSS selector, (&) nesting een score van 78 had. Hoewel dit nog steeds relatief hoog is, is het niet zo hoog als sommige andere elementen. Dit komt doordat het een nieuwere functie is die nog niet zo lang geleden is geïntroduceerd. Oudere versies van browsers hebben mogelijk geen volledige ondersteuning voor deze functie, waardoor de score iets lager is.

Desondanks heb ik ervoor gekozen om CSS selector (&) nesting veel te gebruiken in mijn code omdat het een efficiënte manier is om CSS regels te schrijven, en je code DRY te houden. Omdat de score nog steeds redelijk hoog is, heb ik besloten om deze functie te blijven gebruiken.


***
### `Code design review:`

<img width="1000" alt="Schermafbeelding 2024-04-05 om 06 20 55" src="https://github.com/Naddybs/the-web-is-for-everyone-interactive-functionality/assets/144009698/7224348e-8e96-44f5-98b7-fad0e7bb573f">

