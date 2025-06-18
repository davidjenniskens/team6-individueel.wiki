# Introductie
Ter voorbereiding van mijn herkansing heb ik een lijst gemaakt van alle punten die ik wil verbeteren/toevoegen, zo was mijn feedback dat er niet genoeg diepgang in JavaScript was en ik nog punten kon scoren op Vakkundig Ontwerpen.

***


## Dingen die ik wil aanpassen/doen:
### Vakkundig ontwerpen:
- Gebruik maken van linter om code te valideren, is al wel geïnstalleerd. **Doen** en **Aantonen dat ik dit heb gedaan**.
- Contrast ratio checker op alle elementen checken, **Aantonen dat ik dit heb gedaan**. 
- Kleurvariablen aanmaken voor het project. **Doen** en **Aantonen dat ik dit heb gedaan**. 
- Security: 


  * Node is de nieuwste versie. 
  * Staat al een hash/bcrypt in voor wachtwoord. 
  * xss wordt ook al gebruikt. 
  * Validator.js gebruiken **Doen**
- Onderzoeken hoe de performance van de website omhoog kan, door bijv. minify-en van CSS **Doen**

### Javascript skills:
- “Wachtwoord vergeten” functie toevoegen - bcrypt library. —> Verstuurd mail. **Doen**
- Wachtwoord moet voldoen aan zoveel tekens, kleine letter en grote letters**Doen**
- Validator.js gebruiken. **Doen**

### Extra’s:
- Animaties met een JS Library (Anime Js, Three JS of ScrollReveal) **Extra**
- Wellicht met keyframe animaties werken (waar op de website is hier nog plek voor/Javascript library gebruiken voor Animatie (Three JS, Anime JS). 
- Als wachtwoord nu niet overeen komt, res.send("Wachtwoord komt niet overeen”), hier een res.render(pages/pagina) van maken en ontwerpen. 
- Cursor veranderen in een zwart bolletje, verandert van kleur als hij over tekst of buttons heen gaat. Inspiratie opgedaan bij [studiovibe.nl](https://studiovibe.nl).


# Vakkundig Ontwerpen
## Gebruik maken van *ESlint*
Een deel van vakkundig ontwerpen is het schrijven van nette code. Ter voorbereiding van mijn herkansing heb ik namelijk eerst gekeken naar alle errors die ESlint opgeeft. Zo kan ik aan een schone lei beginnen en heb ik ook geen foute code die mij later in de weg gaat zitten. 
ESlint was al geïnstalleerd, zo stond de eslint module (eslint.config.mjs) al in de hoofdmap en zo ingesteld dat de JavaScript wordt gecontroleerd op inhoudelijke fouten en in de browser draait en de `.eslintrc.*` stond in al in de .gitignore. 

Zo kwam Eslint met de volgende foutmeldingen bij command _npx eslint ._ in de Terminal: 
 
<img width="800" alt="Screenshot van eslint errors" src="https://github.com/user-attachments/assets/b1bc30fb-eed9-47a1-99cf-f15a6790da1d" />

Zoals je ziet zijn veel variabelen niet _defined_. **_Als ik kijk naar de JavaScript file waar ik aan heb gewerkt is dit er maar 1 gelukkig._** 

Mijn eerste poging om van deze errors af te komen was door command _npx eslint --fix_ te gebruiken, aangezien dit command tussen de commandlijst stond die [ESLint.org](esling.org) vrij heeft gegeven. Dit bleek alleen niet te werken, aangezien dit geen "x is not defined" errors oplost. Ter voorbereiding van het oplossen heb ik eerst [Handling Undefined Variable Errors in Javascript - Codedamn](https://codedamn.com/news/javascript/javascript-undefined-variable-error#) doorgelezen. Uiteindelijk heb ik gekeken naar de errors en zag dat bij het merendeel van de code _'process' is not defined_ stond. Process is een _global object_ in Node.js.

<img width="800" alt="Screenshot 2025-04-08 at 10 49 59" src="https://github.com/user-attachments/assets/4052aa40-afb1-41eb-9fe7-84f179d4b93c" />
Deze code heb ik opgevraagd bij CoPilot waarin ik mij afvroeg wat ik moest doen als een 'process not defined' was. 

Uiteindelijk merkte ik dat deze code niet helemaal klopt, dus heb ik, op aanraden van Maks, ESlint opnieuw geïnstalleerd aan de hand van [Manually Start up ESlint](https://eslint.org/docs/latest/use/getting-started#manual-set-up).  

Nu moest ik de ESLint.config.js opnieuw schrijven, maar gebruik ik het oude bestand van het project als hulpmiddel. 

## Contrast ratio checker
Dit doe ik pas op het einde en tussendoor. 

## Kleurvariabelen aanmaken
Ik heb de volgende variabelen toegevoegd en geïmplementeerd in mijn CSS. Deze CSS ga ik op het einde nog minifyen. 
<img width="700" alt="Screenshot 2025-04-08 at 14 08 22" src="https://github.com/user-attachments/assets/299a17a9-f8b4-4dec-ae24-29bd5b9b6873" />

## Performance check
Onze LCP is goed, en dat betekent dat het grootste element op onze pagina, nu een grote afbeelding, snel zichtbaar is voor de gebruiker. Dit betekent dat de site snel laadt en dit goed is voor de SEO. Ik heb dit gecheckt op alle pagina's en op de Opgeslagen Artiesten pagina is de LCP het hoogst. Deze mag tot onder 2.5 seconden zijn en anders is het handig om maatregelen te nemen. 
Opgeslagen artiesten:

<img width="400" alt="Screenshot 2025-06-18 at 20 35 41" src="https://github.com/user-attachments/assets/3d893c34-924d-4e4f-98aa-caf1b157e7f2" />

Tuneder pagina:

<img width="400" alt="Screenshot 2025-06-18 at 20 51 51" src="https://github.com/user-attachments/assets/301b5fe7-0b94-48e3-a111-0d976d73effe" />

Als je INP onder de 200 milliseconden zit betekent dat je pagina een goede "reactietijd" heeft als er een interactie is geweest. Als deze boven de 200ms komt, betekent dit dat je website verbetering nodig heeft. Dit kan door een lazy-load toe te voegen of onnodige JavaScript te verwijderen.  

## Minify CSS
Met behulp van [Toptal](https://www.toptal.com/developers/cssminifier) heb ik mijn CSS gemakkelijk kunnen minifyen. Dit heeft alle witruimte en opmerkingen verwijderd voor zo'n hoog mogelijke Performance. 
<img width="500" alt="Screenshot 2025-06-18 at 21 44 06" src="https://github.com/user-attachments/assets/3fe79ff2-50a4-4be7-b256-81646b0cc8d8" />

Ik heb overigens wel een extra CSS file aangemaakt die niet is gelinkt aan een pagina, maar als ik later nog veranderingen zou willen maken dat dit makkelijk kan. 

# JavaScript skills
## Validator.js toevoegen voor mailadres
Eerste stap om validator.js te gebruiken is om deze toe te voegen. Dit door command _npm i validator_, het installeren van de validator heb ik met behulp van de [NPM website](https://www.npmjs.com/package/validator) gedaan. Verder heb ik de onderstaande code toegevoegd aan de server.js, maar heb ik alleen de _var_ veranderd naar een _const_. 
<img width="700" alt="Screenshot 2025-04-08 at 14 45 16" src="https://github.com/user-attachments/assets/41805b89-fea9-486b-8a85-295d9d55e439" />

De tweede stap was om urlencoded toe te voegen, deze stond al in de server.js. Deze hoefde ik dus ook niet toe te voegen.  
<img width="300" alt="Screenshot 2025-04-08 at 15 03 55" src="https://github.com/user-attachments/assets/1046d418-f132-4bc1-a1dd-35c2c6d60037" />

Via [NPM website](https://www.npmjs.com/package/validator) stond er ook een lijst met alle mogelijke validators. Aangezien ik de email wil valideren kan ik de volgende validator gebruiken, **isEmail**. Terwijl ik al bezig was met verdere stappen kwam ik ook normalizeEmail(email [, options]) tegen tussen de lijst. Deze maakt o.a. van DAVIDJENNISKENS@GMAIL.COM -> davidjenniskens@gmail.com. Hij kan nog meer dan alleen dit. Zo heb ik aan CoPilot gevraagd of hij een voorbeeldcode voor mij zou kunnen schrijven met isEmail, zodat ik deze zelf nog kon aanpassen naar onze eigen code. 

<img width="700" alt="Screenshot 2025-04-08 at 15 43 17" src="https://github.com/user-attachments/assets/3511f747-fcac-4fbc-94e6-20ffdb1635d6" />

Validator.js is eigenlijk een dubbele check. Toen ik bezig was met het coderen, had ik de hele tijd in mijn hoofd dat Sabrina had gezegd dat er ook wordt gecheckt of het een email is. Aangezien ik daar geen code van in zag in de server.js, keek ik naar de html van de aanmeld- en inlogpagina. Toen zag ik `<input name="email" type="email" required>` staan, toen heb ik dit opgezocht en bleek dat dit inderdaad al een check vanuit de browser is naar een juiste emailadresformaat. Gelukkig is mijn werk niet voor niks, aangezien de gebruiker `<input name="email" type="email" required>` kan uitschakelen via Inspecteren, de gebruiker kan niet de validator.isEmail uitschakelen. Dit zorgt ervoor dat er dus geen onjuiste emailadressen in de database komen te staan. Ook is het een stukje veiligheid wat je in de server brengt, dit past dus weer in de competentie Vakkundig Ontwerpen, aangezien dit onder een van de thema's valt. 

De code die ik had gekopieerd van [NPM website](https://www.npmjs.com/package/validator) om de validator te installeren had ik inclusief een functie gekopieerd, dit zorgde ervoor dat mijn code niet werkte. Als ik nu via Inspect Modus de `<type = "email">` verwijder en probeer aan te melden met "blabla" of een ander ongeldig emailadresformaat, dan komt het volgende scherm:

<img width="700" alt="Screenshot 2025-04-09 at 12 34 43" src="https://github.com/user-attachments/assets/4b1dede9-01f0-4ead-a814-8e2ceaa99e3f" />

Het werkt!✅

Ik vond dit best een leuk onderdeel, aangezien ik zelf ook dingen herkende in de code die niet klopte. Zoals bijv. de functie die in de code stond, waardoor het niet werkte. Ook kon ik mijzelf eigenlijk heel goed wegwijs maken door de code in de server.js, zonder dat ik het had geschreven. Zo had ik bij het project alleen wat routes geschreven in de server.js, maar dat was een makkelijk onderdeel. De combinatie van weten wat de code betekent en de opmerkingen van Maja en Sabrina erbij waren voor mij genoeg om goed te weten waar ik mijn eigen code kon toevoegen. 

## Sterk wachtwoord toevoegen
Momenteel als ik via de Inspect Modus de form aanpas zodat ik zonder wachtwoord een account kan aanmaken, lukt dit. Dit wil ik bij dit onderdeel verplicht maken en ervoor zorgen dat gebruikers een sterk wachtwoord gebruiken. Via de validator.js library ([NPM website](https://www.npmjs.com/package/validator)) vond ik de isStrongPassword validator. Deze kan je zelf nog naar eigen wensen aanpassen, maar hij controleert standaard op:
- Minimaal 8 tekens
- Minimaal 1 hoofdletter
- Minimaal 1 kleine letter
- Minimaal 1 cijfer
- Minimaal 1 speciaal teken

Op basis van de code die ik eerder met isEmail heb geschreven, heb ik zelf geprobeerd de code te schrijven. 

Op het begin begon ik met 'const password = validator.isStrongPassword{' , hier haalde ik nog twee stukken code door elkaar. Gelukkig had ik deze fout zelf door, doordat ik zelf al doorhad dat ik zo niet door kon. Uiteindelijk heb ik de volgende code helemaal zelf geschreven zonder hulp van een format die CoPilot heeft gemaakt:

<img width="800" alt="Screenshot 2025-04-09 at 13 37 24" src="https://github.com/user-attachments/assets/ba253136-4f19-4b6c-98d9-1215d17e750b" />

Deze heb ik onder de code van het valideren en opschonen van de email gedaan, aangezien dit de volgende stap is bij het aanmelden.

Dit ging mij eigenlijk redelijk makkelijk af en duurde een stuk minder lang. Vooral omdat ik nu wist hoe ik de code moest formatten en hoe het werkt om een validator/deel van een library toe te voegen. Dus ondanks dat ik de code zelf heb geschreven en een foutje had gemaakt op het begin, ging dit mij een stuk makkelijker af.

Nog even testen: 

<img width="800" alt="Screenshot 2025-04-09 at 16 17 22" src="https://github.com/user-attachments/assets/456737b8-59e3-43a6-97e4-c5895fbe3b48" />

Het werkt!✅

Ook zal ik nog een stuk UX erbij moeten voegen, om mensen al feed forward te geven dat hun wachtwoord aan bepaalde voorwaarden moet voldoen. Idealiter geef ik live feedback als mensen hun wachtwoord aan het typen zijn, dus dat de tekst donker wordt als ze bijvoorbeeld 8 tekens hebben getypt. Voor nu geef ik het alleen vooraf aan. 

Zo heb ik een vraagteken naast het input field gezet en een omschrijving waar een wachtwoord aan moet voldoen. Dit heb ik met een hover: state gedaan waar ik het tekstveld op `opacity: 0` en `opacity: 1` zet. Dit is voor mij een makkelijke manier om een soort pop-up melding te laten zien. 

<img width="800" alt="Screenshot 2025-04-09 at 17 54 27" src="https://github.com/user-attachments/assets/38eff25e-2785-43d1-afbf-435eb21df250" />

### Verbetering van vorige hoofdstuk 

Hierboven zeg ik dat het werkt, maar eigenlijk stuur ik de gebruikers naar een externe website waar ze een foutmelding krijgen wat natuurlijk niet correct is. Het beste en logische is als ik mensen de foutmelding op de aanmeldpagina geef natuurlijk. Daarom heb ik gekeken naar code die al in de server.js stond als er een foutmelding werd gegeven, als er bijvoorbeeld geen match is gevonden. Dit was op de volgende manier geformatteerd:

<img width="500" alt="Screenshot 2025-06-02 at 22 19 15" src="https://github.com/user-attachments/assets/4cccdb4c-9718-44e9-a7ba-a127e22cdd09" />

Nu wet ik dat ik met **return res.render** de aanmeldpagina kan terugsturen i.p.v. met **return res.status(400).send("Foutmelding")**. Hier moet hier dus alleen nog een bericht (errorMessage) bij die aangeeft wat de fout is. Dit heb ik uiteindelijk met ChatGPT moeten opzoeken, maar was na de eerste keer makkelijk toe te passen op de andere regels. Zo had ik uiteindelijk de volgende code:


<img width="800" alt="Screenshot 2025-06-02 at 22 26 05" src="https://github.com/user-attachments/assets/14e97497-b8a7-45bb-ba8c-d86844cd9368" />

Hij gaaf nu alleen nog de foutmelding dat errorMessage nog niet gedefineerd was in de EJS, waardoor de pagina niet kon laden. Omdat ik nog niet helemaal wist hoe errorMessage werkte, heb ik dit ook even met ChatGPT opgezocht. Deze gaf mij toen de gemakkelijke code met app.get en een route die ik eigenlijk ook wel zelf had kunnen bedenken. De errorMessage is gedefineerd als "null", wat prima is aangezien er nog geen fout e-mailadres is ingevoerd als de aanmeldpagina wordt opgehaald. De errorMessage heb ik uiteindelijk nog wat styling meegegeven om het nog even extra op te laten vallen. Zie screenshot hieronder. 

<img width="500" alt="Screenshot 2025-06-02 at 22 44 42" src="https://github.com/user-attachments/assets/fff35231-4a80-4ea3-8ec7-bf4c1317cc30" /> 

Met behulp van [ChatGPT](https://chatgpt.com/share/683e0d81-491c-8000-877a-3a003790061d)

Resultaat:

<img width="400" alt="Screenshot 2025-06-02 at 22 55 05" src="https://github.com/user-attachments/assets/a788f4dd-419f-49e9-9f32-dc70cd3be902" />



## Loading state toevoegen
Terwijl ik bezig was met de code van DLO over _API met loading state en foutafhandeling_ te kopiëren en in mijn eigen code te verwerken, zag ik dat wij al een loading state hadden op onze pagina. Dit gebeurt namelijk tijdens het zoeken naar artiesten in de Spotify API. Maar ik wilde een loading state toevoegen bij de **Opgeslagen Artiesten** pagina. 

Ik heb eerst de code overgenomen van DLO. Bij het zoeken naar de url in `const response = await fetch(...) ` in de server.js kwam er achter dat er een link was naar de Spotify API. Zie onderstaande link:

<img width="400" alt="Screenshot 2025-06-16 at 22 27 35" src="https://github.com/user-attachments/assets/57a14c58-5a27-466d-a470-3c9c0f1fc604" />

Deze haalt alleen maar 1 artiest op en niet de opgeslagen artiesten. Hier kwam ik later achter m.b.v. ChatGPT dat de opgeslagen artiesten uit de back-end komen. Je haalt dus de ArtistsID op bij de Get/opgeslagen-artiesten route, deze wordt dus samen met de pagina opgehaald. Hier heb je dus ook geen loading state voor nodig. Daarom ga ik het _faken_ om een gevoel te geven aan de gebruiker dat er iets is gebeurt.