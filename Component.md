# Component
## progressive enhacement en api
ik heb naar verschillende progressive enhancement gekeken deze weken. 

Ik was druk het na denken wat ik zou willen als progressive enhancement, maar was er helaas nog niet helemaal uit. Eerst had ik het idee om te werken met [intersection observer](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API ) API en mijn carrousel ermee te verbeteren. Maar in de les had ik het er met Danny over en wilde hij dat ik een API gebruikte die data van de browser afhaalt en wat meer te maken heeft met je app. Helaas doet de API die ik gekozen had dat niet. 

Nu zit ik te denken aan een weather API die het weer op de locatie laat zien, maar ik weet niet zo goed hoe ik dat ga aanpakken als de javascript uit staat. 

Uiteindleijk heb ik 1 API uit kunnen werken en 2 progressive enhancements. beide onderdelen werken ook zonder javascript. 


## API 
Ik mijn app maak ik gebruik van dropdown menu met een lijstje van landen waar je heen kan gaan als backpacker. nou heb ik zelf een dropdown menu gemaakt maar zijn er mega veel landen waar je heen kan gaan dus wilde ik hiervoor een api zoeken. deze heb ik geven namelijk een county api die data ophaalt van het internet en een lijst met alle landen in de wereld laat zien. deze lijst wilde ik in mijn dropdown menu plaatsen. 

ik heb voor deze code gebruik gemaakt van een tutorial en deze heeft mij goed op weg geholpen. 

[De Youtube Tutorial](https://www.youtube.com/watch?v=iw4lvZGBuvA)

[De country API](https://restcountries.com/)

hieronder zie je de code die ik heb geschreven:

````
document.addEventListener('DOMContentLoaded', () => {
  const CountryDropdown = document.getElementById('Bestemming');

  fetch('https://restcountries.com/v2/all').then(res => {
      return res.json();
  }).then(countries => {
      let output = "";

      countries.forEach(country => {
          output += `<option>${country.name}</option>`;
      });
      
 
      CountryDropdown.innerHTML = output;
  }).catch(err => {
     console.log(err);
  })
}); 
````

dit is de geschreven html die er bij hoort

````
label for="Bestemming">Bestemming</label>
       <select name="Bestemming" id="Bestemming">
           <option value="China"> China</option>
           <option value="Maleisië"> Maleisië</option>
           <option value="Indonesie"> Indonesie</option>
           <option value="Amerika"> Amerika</option>
           <option value="Japan"> Japan</option>
       </select> 
            
````

Ik heb er express voor gekozen om ook het zelf gemaakte dropdown menu te laten staan zodat als de javascript uit staat de gebruiker alsnog een keuze kan maken, alleen is de keuze dan beperkt. 

zo ziet de API eruit met javascript:

<img width="363" alt="Schermafbeelding 2022-04-09 om 00 25 56" src="https://user-images.githubusercontent.com/94309218/162542070-7276d5d7-4b33-49d1-bc9c-815263541a79.png">


zo zonder: 

<img width="334" alt="Schermafbeelding 2022-04-09 om 00 25 32" src="https://user-images.githubusercontent.com/94309218/162542078-aa0a0ed2-c03a-41d1-a1d3-c4684abb617d.png">


## Progessive enhancement
ik heb er uiteindelijk voor gekozen om de progressive enchacement met [intersection observer](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API ) te laten voor wat het is. 

### PreviewPhoto
ik heb er maar voor gekozen om er voor te zorgen dat als je een foto upload je kan zien welke foto dat is, previewImage. 

Hiervoor heb ik een klein beetje code moeten gebruiken in mijn api.js namelijk: 
````
const loadFile = function(event) {
	const image = document.getElementById('previewphoto');
	image.src = URL.createObjectURL(event.target.files[0]);
    // https://www.youtube.com/watch?v=iw4lvZGBuvA&ab_channel=OstonCodeCypher 
};

````

En in mijn html in registeren.ejs
````
<label for="avatar">Kies een profiel foto:</label>
<input type="file" name="avatar" id="avatar" accept="image/png, image/jpeg, image/gif" onchange="loadFile(event)">
<img id="previewphoto" width="150">
````
ik heb bij het maken van de code dit hulp gehad met deze [site ](https://www.codegrepper.com/code-examples/javascript/image+preview+js)

Zo ziet de preview foto  eruit met javascript:

<img width="288" alt="Schermafbeelding 2022-04-09 om 00 39 23" src="https://user-images.githubusercontent.com/94309218/162543023-7683b096-aa93-4872-8ad8-ff8f2a578bdc.png">


Zo zonder javascript:
 
<img width="288" alt="Schermafbeelding 2022-04-09 om 00 39 38" src="https://user-images.githubusercontent.com/94309218/162543015-7098f811-6815-4e07-9328-101306450a18.png">

### Carousel
Ook wilde ik mijn carousel enhancen. Dat heb ik gedaan door gebruik te maken van buttons en je je op deze manie door de carousel kan verplaatsen.  

de code die ervoor zorgt dat de buttons prev en next werken 

````
const carouselSlide = document.querySelector('.caroussel ul');
const profile = document.querySelectorAll('.caroussel li');


const prevBtn = document.querySelector('#prevBtn');
const nextBtn = document.querySelector('#nextBtn');

let counter = 0; 
const size = profile[0].clientWidth; 

carouselSlide.style.transform = 'translateX' + (-size * counter) + 'px)';

nextBtn.addEventListener('click', ()=>{
 counter++; 
 carouselSlide.style.transform= 'translatex(' + (-size * counter) +'px)';

});

prevBtn.addEventListener('click', ()=>{ 
    counter--; 
    carouselSlide.style.transform= 'translatex(' + (-size * counter) +'px)';
    // carouselSlide.style.transform= 'translatex(' + (-sizeP * counter) +'px)';
   });
````

Met deze code hier onder heb ik er voor gezorgt dat je ook nog door de carousel heen kan swipen en niet afhankelijk bent van de buttons 

`
.caroussel{
    overflow: scroll;   
}`

En  `transition: ease-in-out .7s;` deze code gebruik ik om er voor te zorgen dat je smooth over gaat naar het andere profiel. 


Zo ziet de code van de carousel eruit  met javascript:

het profiel is nu helemaal in beeld en zodra je op 1 van de buttons klikt ga je een profiel veder of terug 

<img width="322" alt="Schermafbeelding 2022-04-09 om 00 47 34" src="https://user-images.githubusercontent.com/94309218/162543591-bbb9bdff-a69d-4291-96e4-b6c546a32b01.png">

Zo ziet de code van de carousel eruit  als er geen javascript is: 
De buttons blijven in beeld alleen doen het niet, je kan nu door de profilen heel scrollen/swipen. 

<img width="316" alt="Schermafbeelding 2022-04-09 om 00 47 12" src="https://user-images.githubusercontent.com/94309218/162543683-777255f1-19c0-4e8e-be92-45792e378c68.png">

### Buttons
Ik heb ervoor gekozen om ook de buttons aan te passen als de javascript is uitgeschakeld. de buttons worden disabled. Ze werken niet alleen meer maar ze komen er ook anders uit te zien, waardoor de gebruiker weet dat de knoppen niet meer doen en dus zou moeten swipen/scrollen door de profielen heen.  

hier voor heb ik een hele kleine aanpassing gedaan aan mijn html, css en de javascript 

**html**

<img width="346" alt="Schermafbeelding 2022-04-10 om 15 12 27" src="https://user-images.githubusercontent.com/94309218/162619873-1050bb86-27bc-4b1c-b2f9-b7b629437add.png">


**Css**

<img width="144" alt="Schermafbeelding 2022-04-10 om 20 47 37" src="https://user-images.githubusercontent.com/94309218/162634889-eee10137-6ffd-4deb-a2d2-59b916debedb.png">


**Javascript**

<img width="263" alt="Schermafbeelding 2022-04-10 om 15 12 37" src="https://user-images.githubusercontent.com/94309218/162619988-c31d13d5-58b0-428b-84a0-b0fbd6d04f7c.png">

zo zien de knoppen eruit met het gebruik van javascript:
 
<img width="320" alt="Schermafbeelding 2022-04-10 om 20 46 19" src="https://user-images.githubusercontent.com/94309218/162634860-fddadad8-aad4-45b2-b1fd-59355ed912dd.png">


zo zien de knoppen eruit als er geen javascript gebruikt kan worden: 
<img width="320" alt="Schermafbeelding 2022-04-10 om 20 45 50" src="https://user-images.githubusercontent.com/94309218/162634874-4ceab67d-6bc3-4fd6-9a66-69bf18442c7d.png">

