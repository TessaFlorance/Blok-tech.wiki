# Packages 

Voor dit project hebt ik verschillende packages moeten installen sommige packages zijn Dependencies en sommige devDependencies. Bij het installeren van een package komt deze automatisch in je package.json bestand te staan. 

### Dependencies

<img width="222" alt="Schermafbeelding 2022-03-15 om 01 00 28" src="https://user-images.githubusercontent.com/94309218/158280209-dbdc65ee-f02a-488c-9ac4-999c3d396f2f.png">

In de afbeelding hierboven zie je de door mij geïnstalleerde packages. Om een package te installeren moet je in je terminal in de juiste folder het volgende command typen `npm install ...` daarna kom de package er automatisch bij te staan 

### devDependencies

<img width="318" alt="Schermafbeelding 2022-03-15 om 01 02 41" src="https://user-images.githubusercontent.com/94309218/158280337-2a30aa33-9746-4d01-87af-450d70644d65.png">


In de afbeelding hierboven zie je de door mij geinstaleerde devDependencies packages. Deze installeer je op een iets andere manier namelijk `npm install .... --save-dev`

### Multer
Ik heb een beetje onderzoek gedaan naar verschillende packages zo heb ik gebruik gemaakt van [multer](https://github.com/expressjs/multer). Dit zorgt ervoor dat ik een foto kan toevoegen bij het registeren van een account en deze ook doorgestuurd kan worden naar de database en worden opgehaald. Daar heb ik de volgende code voor gebruikt in mijn server.js 

`const multer  = require('multer');` 

`const { MongoClient } = require("mongodb");`

`const { ObjectId } = require("mongodb"); `

In de code ziet dat er als volgt uit: 

<img width="416" alt="Schermafbeelding 2022-03-15 om 01 13 56" src="https://user-images.githubusercontent.com/94309218/158281320-caec648b-962a-4b86-8d70-d26e2a199e7d.png">

### Slug 
een slug zorgt voor een mooie url. Het zorgt er bijvoorbeeld voor dat als een gebruiker een gebruikersnaam intypt met spaties er geen gekke url komt te staan met rare tekens zoals tessa%florance$#welling maar de url wordt veranderd naar tessa-florance-welling. om slug te kunnen gebruiken heb ik de volgende code in mijn server.js gezet  

`const slug = require('slug');`

Op deze manier kan je het aanspreken in de code 

<img width="652" alt="Schermafbeelding 2022-03-15 om 01 22 17" src="https://user-images.githubusercontent.com/94309218/158282156-ec18c450-2c7c-4d0a-a6f6-5812c7d6cdd0.png">

### Camelcase 
dit gebruik je voor "Correctly handles Unicode strings". Volgens mij heb ik dit nog niet in mijn code gebruikt alleen moesten wij het voor 1 van de lessen van backend installeren. 

### Body-parser

"Node.js body parsing middleware" dit is de beschrijving die op de website [npm ](https://www.npmjs.com/package/body-parser) staat. Dit heb ik gebruik op de volgende manier in mijn code. 

`const bodyParser = require('body-parser');`

<img width="665" alt="Schermafbeelding 2022-03-15 om 01 28 28" src="https://user-images.githubusercontent.com/94309218/158282656-06ae2a37-a5e8-43b3-a46b-bfa23e1b4db4.png">

Misschien vraag je je af waar ik body-parser heb gebruikt in dit voorbeeld maar zonder body-parser kan je niet propertys aanroepen namelijk `req.body.property..` in mijn app speelt dit dus een grote rol, want met deze code zorg ik er uiteindelijk voor dat er gegevens naar mijn database worden gestuurd en worden opgehaald. Erg belangrijk dus!
