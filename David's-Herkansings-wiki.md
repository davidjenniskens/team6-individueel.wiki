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
- Onderzoeken hoe de performance van de website omhoog kan, door bijv. minify-en van CSS en frontend JS code, gebruik Lazyload. **Doen**

### Javascript skills:
- “Wachtwoord vergeten” functie toevoegen - bcrypt library. —> Verstuurd mail. **Doen**
- Wachtwoord moet voldoen aan zoveel tekens, kleine letter en grote letters, live feedback tijdens het typen. **Doen**
- Validator.js gebruiken. **Doen**
- Animaties met een JS Library (Anime Js, Three JS of ScrollReveal) **Extra**

### Extra’s:
- Wellicht met keyframe animaties werken (waar op de website is hier nog plek voor/Javascript library gebruiken voor Animatie (Thee JS, Anime JS). 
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

<img width="700" alt="Screenshot 2025-04-08 at 14 08 22" src="https://github.com/user-attachments/assets/299a17a9-f8b4-4dec-ae24-29bd5b9b6873" />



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

Het werkt✅

Ik vond dit best een leuk onderdeel, aangezien ik zelf ook dingen herkende in de code die niet klopte. Zoals bijv. de functie die in de code stond, waardoor het niet werkte. Ook kon ik mijzelf eigenlijk heel goed wegwijs maken door de code in de server.js, zonder dat ik het had geschreven. Zo had ik bij het project alleen wat routes geschreven, maar dat was dan weer een redelijk makkelijk onderdeel. De combinatie van weten wat de code betekent en de opmerkingen van Maja en Sabrina erbij waren voor mij genoeg om goed te weten waar ik mijn eigen code kon toevoegen. 

## Wachtwoord Vergeten functie toevoegen


