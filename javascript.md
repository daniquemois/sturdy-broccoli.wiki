## Progressive enhancement 

Voor de progressive enhancement heb ik er voor gekozen om een warning te geven als je de velden niet invult. Als je javascript uitzet kan je dan alsnog inloggen. Ik heb dit in css zo gestyled dat de borders rood worden en dat daaronder nog een bericht komt met dat je niks hebt ingevuld! 

De reden dat we progressive enhancement gebruiken is simpel. Je wilt namelijk dat de app altijd werkt, maar ook dat de gebruikers experience goed is. De gebruiker snapt in mijn geval dat zonder de rode lijnen etc, je niet kan inloggen als je niks invult. Maar de rode lijnen dienen als visuele feedback voor de gebruiker.

<img src="https://cdn.shopify.com/s/files/1/0533/2089/files/partners_blog_progressive_enhancement_hero_e1db29d2-6a0e-4df9-8ed9-5888d27940e0.gif?v=1487161323" width="100%">

Ik heb dit dus zelf toegepast door rode lijnen en een label die verschijnt. Dit komt dus in beeld bij javascript. Als we de metafoor hierboven erbij pakken: Je kan met de cake nog steeds je verjaardag vieren, maar met de kaarsjes etc is het een veel beter product. Hieronder is dus met javascript aan en daarnaast is zonder javascript.

<img src="https://i.postimg.cc/N0CrQmr8/image.png" width="25%">

<img src="https://i.postimg.cc/s2kdzTsC/image.png" width="25%">

De js code hiervoor is vrij eenvoudig. De functie checkt of de inputs ingevuld zijn en als dit niet het geval is oftewel input is 0. Dan voegt hij de class errorlabel toe aan het lege label en krijg je dus de error. En als de input wel een waarde heeft dan submit hij de form gewoon en is er niks aan de hand.
```js
const form = document.querySelector("form");

form.addEventListener("submit", (event) => {
	event.preventDefault();
	const inputs = event.target.querySelectorAll("input");
	const errorLabel = event.target.querySelector("label#error");
	if (!inputs[0].value || !inputs[1].value) {
        errorLabel.classList.add("errorLabel");
		errorLabel.innerHTML = "<span>Error:</span> Vul wat in!";
		inputs.forEach(element => {
			element.classList.add("fouteInput");
		});
	} else {
		event.target.submit();
	}
});
```

## API
Een API (Application Programming Interface)is een software interface die het mogelijk maakt dat 2 verschillende programma's met elkaar kunnen communiceren(_23/10/2019, Lisanne Schoemaker, Salesforce_). Er zijn heel veel verschillende API's je kan bijvoorbeeld een google maps API in je website stoppen, dit gaat in principe net zo makkelijk, maar Google vraagt geld voor de API's die zij aanbieden. API's kunnen ook simpeler. Bijvoorbeeld een Google spreadsheet, deze kun je wel gratis toepassen in je apps. 

<img src="https://i.postimg.cc/N0Cd1F5s/image.png" width="75%">

Dit stukje code zorgt ervoor dat de spreadsheet word opgehaald. Ik heb dit stukje op gebroken, zodat ik makkelijk ook een andere spreadsheet erin zou kunnen zetten. In principe kan het ook gewoon zonder de const. Dan moet je gewoon bij de await fetch de spreadsheet link erin zetten. 
```js
const CONFIG = {
	spreadsheetId: '1F3DBuLeR1-vDdglypceSc6ci6vNgcQ15R2Y33Q0kXuo',
	spreadsheetName: 'Blad1'
}

async function getData() {
	let res = await fetch(`https://opensheet.elk.sh/${CONFIG.spreadsheetId}/${CONFIG.spreadsheetName}`)
	return await res.json();
}
```

Dan heb je ook nog het in elkaar zetten van de tabel. Dit is een stukje html en een stukje javascript. Ik heb een gekozen om een article als container te doen. Dit alles staat sowieso in de main. Continent, land en tijdzone zijn kinderen van de container aka het article. En de main is dan weer de parent van het article. Zoals in de html geschreven staat.
```js
function gegevensOphalen(data) {
	let main = document.querySelector('main');
	
	console.log(data);
	// we willen dat de data verschillende items bevat
	data.forEach(item => {
		// de let zorgt ervoor dat het element aangemaakt word
		let container = document.createElement('article');
		
		let continent = document.createElement('h2');
		continent.textContent = item['Continent'];
		
		let land = document.createElement('h3');
		land.textContent = item['Land'];
		
		let tijdzone = document.createElement('p');
		tijdzone.textContent = item['Tijdzone'];
		
		container.appendChild(continent);
		container.appendChild(land);
		container.appendChild(tijdzone);

		main.appendChild(container);
	})

}
```

En dan nog het allerlaatste stukje code. Dit roept de getData functie op, die dus de info uit de spreadsheet haalt, en deze informatie neemt hij vervolgens mee naar de gegevens ophalen functie. En dit laat dan alles in de app zien.

```js
if(document.querySelector('main')) {
	getData()
	.then(data => {	
        gegevensOphalen(data);
	})
}
```

## Bronnen
https://www.salesforce.com/nl/blog/2019/10/wat-is-een-api.html, Lisanne Schoemaker, 23-20-2019.