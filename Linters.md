# Linters

Linters kunnen erg handig zijn bij het gebruiken van schrijven van code. Het helpt je met het voorkomen van bugs en errors. Er bestaan genoeg verschillende soorten linters, zo zijn ze er voor bij het schijven van bijvoorbeeld html maar ook zijn er linters die je helpen schijven bij css. Linters gaan goed samen met formatters. hierbij gaat het er om dat de code mooi geschreven staat. 

Zelf wilde ik gaan werken met [eslint](https://eslint.org/). Op deze manier heb ik het geprobeerd te installeren

<img width="683" alt="Schermafbeelding 2022-03-14 om 16 23 32" src="https://user-images.githubusercontent.com/94309218/158204491-0e7455aa-489e-4f63-bc01-28a9a4626387.png">


Ook heb ik gekeken naar een linter voor css deze heet [stylelint](https://stylelint.io). Je kan er css bestand mee schrijven zonder errors 
en enforce conventions denk hierbij aan hoe consequent je selector namen en costum properties. Deze linter heb ik al volg geprobeerd te installeren. 

Installer styline via de terminal: 
`npm install --save-dev stylelint stylelint-config-standard`

Maak vervolgens een .stylelintrc.json bestand aan en zet daar de volgende code in 
`{
  "extends": "stylelint-config-standard"
}`

Als dat is gelukt run je stylint in de terminal `npx stylelint "**/*.css"`

Als je alle stappen hebt voldaan krijg je een overzicht van wat waar fout is gegaan bij het schrijven van je css.

<img width="938" alt="Schermafbeelding 2022-03-14 om 19 55 43" src="https://user-images.githubusercontent.com/94309218/158241668-f7ad3374-8726-4204-ab45-3c4f313e4135.png">

Ik heb een [grafiek](https://www.npmtrends.com/eslint-vs-stylelint) gevonden waar in je kan zien hoe populair de 2 gekozen linters van mij zijn. Er is duidelijk te zien dat eslint toch echt meer wordt gebruikt dan stylint. Eslint heeft in januari wel een dipje gehad maar is nu weer een beetje aan het stijgen. 

<img width="800" alt="Schermafbeelding 2022-03-14 om 20 18 07" src="https://user-images.githubusercontent.com/94309218/158245632-1ebb046a-a4d6-444b-8e01-48251dd356b8.png">


