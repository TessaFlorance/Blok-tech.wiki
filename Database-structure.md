# Database structuur 

In een database verzamel je gegevens. de database is alleen voor de maker toegankelijk via een computer. Je kan gegevens toevoegen, aanpassen of verwijderen. Een voorbeeld hiervan is een account aanmaken voor Instagram. De gegevens van je account en ook die van andere staan allemaal opgeslagen in een database. Dit klinkt eng omdat er allemaal persoonlijke gegevens staan en dat is het ook wel een beetje maar het is goed beveiligd. Niet iedereen kan er zo maar bij. 

Voor mijn app heb ik natuurlijk ook een database nodig en ik heb gekozen om te werken met [mongoDB](https://www.mongodb.com/). In mijn database sla ik gegevens op en haal ik ze eruit. Verzenden en ophalen. 

### Verzenden
Iemand maakt een profiel aan en deze komt in de database te staan. 

### Ophalen
Als je een profiel hebt aangemaakt en hebt verzonden naar de database krijg je een lijst met andere profielen die dezelfde gegevens als jij hebben ingevuld. 

<img width="400" alt="Schermafbeelding 2022-03-14 om 22 29 45" src="https://user-images.githubusercontent.com/94309218/158264602-e85dc44f-8dab-42bb-a19a-b9120467266b.png">


Ik zei eerder dat ik gebruik maak van mongodb, oftwel MongoDB Compass. Dit is de app die je via mongoDB installeert. Via hier voeg ik data toe. MongoDB en MongoDB Compass werken samen. om gebruik te kunnen maken van MongoDB Compass moet je namelijk regelmatig whitelisten (een nieuwe/ huidige ip adress aangeven). 

### Hoe werkt dit: 
- Maak een mongoDB account aan
- Maak een organization aan
- Maak een cluster aan
- Maak een database aan
- Creeër een dbUser en voeg jouw ip adres toe
-installeer compass en connect met jouw database

In mijn database heb ik een collectie aangemaakt genaamd 'profielen' waarin ik een aantal profielen heb staan, Elke keer als iemand een account aanmaakt en dus registeerd komen deze ook in de database te staan bij de collectie profielen. Op basis van je ingevulde gegevens (duur, bestemming en hobby's) krijg je profielen te zien die dit overeen hebben. In een collectie kan je een .json bestand toevoegen wat ik heb gedaan en deze code zag er als volgt uit. 

<img width="550" alt="Schermafbeelding 2022-03-14 om 23 03 55" src="https://user-images.githubusercontent.com/94309218/158268819-6b920fee-9b2a-46b1-8701-a743ce44af00.png">


