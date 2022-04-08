Hier ben ik nog niet mee begonnen. Deze week ga ik mij hier op focussen samen met mijn API en progressive enhancement

als de js uit staat werken de knoppen in de carrousel niet maar de swipe functie wel. 
api is landen ophalen 

## Nieuwe variable  
Vorig jaar maakte wij gebruik van es5, in deze versie leerde je om variabelen te defineren op 1 manier. door namelijk gebruik te maken van var variable = ..... 

Dit jaar zijn we bezig geweest met es6. hierin kan/mag je geen gebruik meer maken van var maar inplaats daarvan gebruik je const of let.  

Const gebruik je voor een variabele met een vaste waarde. deze kan niet meer worden overschreven. als je gebruik maakt van let kan dit wel. Je kan er later nog een andere waarde aan geven. 

Hoe ik dit heb toegepast: 

<img width="323" alt="Schermafbeelding 2022-04-08 om 23 46 48" src="https://user-images.githubusercontent.com/94309218/162536404-55933a75-cae8-40ca-afc1-d073d0d4ef8d.png">


## Arrowed Functions
Niet alleen de manier van variable defineren is anders geworden ook kan je op een nieuw/ korte manier een functie schrijven. genaamt "arrow function".

Voordelen: 
- Je kan gemakkelijk een parameter toevoegen/meegeven 
- Korter 
- De functie hoeft geen vast naam meer te hebben 

De oude manier van hoe wij gebruik maakte van een functie was: 
````
funtion FuntionName() {
    return contents;
}
````

Hoe wij het nu moeten doen:
````
() => contents;
of bij wanneer er wat complexere code in staat
(x) => {
    const y = x*x;
}
````
 
## progressive enhanchment 

With progressive enhancement, every user has their own experience of the site, rather than an experience that the designers and developers demand of them. 


(uit de slides)