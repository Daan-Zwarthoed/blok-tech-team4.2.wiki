# Error handling
Error handling houdt in dat je in je app/website duidelijk aangeeft wanneer en _waarom_ er iets fout gaat. Soms gebeuren deze errors omdat de gebruiker iets fout heeft gedaan, soms omdat er iets fout gaat in het systeem.  
Als gebruiker hebben errors een grote invloed op hoe jij een app ervaart. Als er meerdere errors plaatsvinden en de gebruiker weet niet hoe hij deze op moet lossen, dan haakt hij al snel af. Daarom is het belangrijk om een goede error handling te hebben binnen je app. Daarbij help error handling ook om je app veiliger te maken.

## Error handling in Node
In Node.js werkt error handling via uitzonderingen. Om te beginnen heb je een error object:

```js
throw new Error(message, fileName, lineNumber)
```

In een error object kun je in de `message` aangeven wat er misgaat, bijv. `Database failed to connect`.  
Bij de `fileName` kun je aangeven in welk bestand deze error object is aangemaakt, `server.js`.  
En bij de `lineNumber` kun je aangeven op welke regel de error object is aangemaakt, `[14,5]`  
Voor dit error object staat `throw`. Als het script een `throw` tegenkomt, dan stopt het script met lopen en gaat hij terug in het script tot hij een `catch` tegenkomt. Vervolgens voert hij de code in de catch-statement uit.

```js
function doAthing() {
    byDoingSomethingElse();
}

function byDoingSomethingElse() {
    throw new Error('Uh oh!');
}

function init() {
    try {
        doAthing();
    } catch(e) {
        console.log(e);
        // [Error: Uh oh!]
    }
}

init();
```
In deze code wordt de derde functie als eerste geactiveerd, die de eerste functie aanroept, vervolgens roept de eerste functie de tweede functie aan die een error gooit. Hier stopt het script en zoekt Javascript omhoog naar een catch statement. Deze vindt hij in de derde functie, deze catch statement heeft een console log met "Uh oh!" die dan wordt geactiveerd.

## Error handling in GameMatch
In GameMatch had ik eerst moeite met het toevoegen van error handling in de backend, omdat ik geen uitleg kon vinden over try/catch, error objects, etc. die ik begreep. Ik begrijp het nu, maar ik heb er alsnog voor gekozen om het zonder te doen. Mijn uitgewerkte feature in GameMatch is filteren, waar ik een form voor heb gebruikt. De error handling die ik heb toegevoegd zorgt ervoor dat een gebruiker de form niet kan submitten zonder iets in te vullen. Toen ik opzocht hoe ik dit moest doen zag ik dat er een package is van express, namelijk express-validator, die een form kan checken op lege inputs.
De reden dat ik hier geen try/catch voor heb gebruikt is omdat er een if-statement gebruikt moet worden om te checken of de package lege inputs heeft gevonden. Daarbij wordt er geen error gegeven als er inderdaad lege inputs zijn, deze worden alleen opgeslagen in een array.

Om te beginnen met het valideren van het formulier heb ik de const { body } en body().exists() toegevoegd aan de likeRoutes.js.

```js
const { body } = require('express-validator');

router.post(
    '/',
    auth.isLoggedIn,
    body('playstyle', 'Enter a playstyle').exists(),
    body('playtime', 'Enter a playtime').exists(),
    LikeController.getSimilarUsers
);
```
Voor tekst inputs zou je in plaats van `.exists()` `.isLength({ min: 1 })` kunnen gebruiken om te checken of er iets in de input staat. Zo zijn er nog een hoop andere voorwaarden die je kunt gebruiken of combineren om te checken of de waarde in de input geldig is. De playstyle/playtime selecteren de radio button inputs op naam en de 'Enter a playstyle/playtime' is het error bericht dat getoond wordt als ze niet zijn ingevuld

Vervolgens heb ik de code in het getSimilarUsers object in een else-statement gezet met een voorafgaande if-statement die code bevat voor als er geen radio buttons zijn aangevinkt

```js
const { validationResult } = require('express-validator');

const getSimilarUsers = (req, res) => {
    const errors = validationResult(req);
    if (!errors.isEmpty()) {
        User.findById(req.user._id, (err, user) => {
            if (err) throw err;
            const alert = errors.array();
            res.render('pages/filter/filter.njk', {
                title: 'Filter',
                chosenGame: 'fortnite',
                user,
                alert,
            });
        });
    } else {
       // Code voor als form wel is ingevuld
    }
```

Eerst wordt de const validationResult aangemaakt die de express-validator package required. Vervolgens wordt er een const errors gemaakt die als waarde validationResult(req) heeft. Deze code activeert de twee regels uit de likeRoutes die checken of de radio buttons ingevuld zijn of niet. Zo niet, dan worden ze toegevoegd aan errors, met het error bericht.  
Daarna krijg je de if-statement die geactiveerd wordt als het errors object niét leeg is. De const alert zet het errors object om naar een array met alleen de input waarden en het error bericht. Vervolgens wordt dezelfde filterpagina opnieuw gerenderd en wordt het alert object meegegeven waar dan de error berichten uitgehaald kunnen worden.

## Hoe had ik de error handling beter kunnen coderen?
Ik heb ongeveer een hele dag besteed alleen aan het leren hoe try catch error handling werkt en ik ben veel in de war geraakt tussen de verschillen tussen if-statements en try catch. De voorbeelden van error handling met Express-Validator werken allemaal met if-statements, maar ik denk dat het mogelijk zou zijn om dezelfde error handeling toe te passen in try catch in plaats van in if-statements. Misschien door de if-statement in de try{} te zetten met de res.render van dezelfde filter pagina in de catch{}, maar i.v.m. tijd heb ik hier niet genoeg mee kunnen experimenteren om dit uit te werken.  
De reden dat ik denk dat dit een verbetering zou zijn is omdat ik heb gelezen dat if-statements gebruikt moeten worden als je weet dat er meerdere verschillende resultaten zijn in de happy flow. Dit resultaat is echter niet deel van de happy flow, dus zou het beter zijn om dit in een try catch te zetten.

# Bronnen
* Bichard, L. (2021, 30 maart). Node.js Error Handling Best Practices: Ship With Confidence. Geraadpleegd op 24 juni 2021, van https://stackify.com/node-js-error-handling/
* Babich, N. (2019, 2 september). Best practices in mobile UX design: Creating error messages! Geraadpleegd op 24 juni 2021, van https://usersnap.com/blog/error-messages-best-practices/
* Error handling in node.js. (z.d.). Geraadpleegd op 24 juni 2021, van https://nodejs.dev/learn/error-handling-in-nodejs
* Error - JavaScript | MDN. (2021, 26 mei). Geraadpleegd op 24 juni 2021, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error
* What is the advantage of using try {} catch {} versus if {} else {}. (2009, 16 maart). Geraadpleegd op 24 juni 2021, van https://stackoverflow.com/questions/651619/what-is-the-advantage-of-using-try-catch-versus-if-else
* freeCodeCamp.org. (2017, 2 juni). Try, catch, finally, throw - error handling in JavaScript [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=cFTFtuEQ-10
* Statements after the catch block still got executed after an exception occured. Is that normal? (2014, 24 maart). Geraadpleegd op 24 juni 2021, van https://salesforce.stackexchange.com/questions/30794/statements-after-the-catch-block-still-got-executed-after-an-exception-occured