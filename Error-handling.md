## Error handling
Error handling houdt in dat je in je app/website duidelijk aangeeft wanneer en _waarom_ er iets fout gaat. Soms gebeuren deze errors omdat de gebruiker iets fout heeft gedaan, soms omdat er iets fout gaat in het systeem.  
Als gebruiker hebben errors een grote invloed op hoe jij een app ervaart. Als er meerdere errors plaatsvinden en de gebruiker weet niet hoe hij deze op moet lossen, dan haakt hij al snel af. Daarom is het belangrijk om een goede error handling te hebben binnen je app. Daarbij help error handling ook om je app veiliger te maken.

# Error handling in Node
In Node.js werkt error handling via uitzonderingen. Om te beginnen heb je een error object:

```js
throw new Error(message, fileName, lineNumber)
```

In een error object kun je in de `message` aangeven wat er misgaat, bijv. `Database failed to connect`.  
Bij de `fileName` kun je aangeven in welk bestand deze error object is aangemaakt, `server.js`.  
En bij de `lineNumber` kun je aangeven op welke regel de error object is aangemaakt, `[14,5]`
Voor dit error object staat `throw`. Als het script een `throw` tegenkomt, dan stopt het script met lopen en gaat hij terug in de callstack tot hij een `catch` tegenkomt. Vervolgens voert hij de code in de catch-statement uit.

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
In deze code wordt de derde functie als eerste geactiveerd, die de eerste functie aanroept, vervolgens roept de eerste functie de tweede functie aan die een error gooit. Hier stopt het script en gaat Javascript omhoog zoeken naar een catch statement. Deze vindt hij in de derde functie, of de eerst aangeroepen functie in de callstack. Deze catch statement heeft een console log met "Uh oh!" die dan wordt geactiveerd.

De callstack is het pad van het script. In het voorbeeld hierboven staan drie functies. Deze drie functies worden echter niet aangeroepen in de volgorde waarop ze gedeclareerd zijn. De volgorde van het pad dat het script volgt is 3 - 1 - 2, omdat de derde functie als eerste is aangeroepen. Deze roept de eerste functie aan en de eerste functie roept vervolgens de tweede functie aan. Dit is dus de volgorde waarop het in de callstack staat.


### Error handling in GameMatch
In GameMatch had ik eerst moeite met het toevoegen van error handling in de backend, omdat ik geen uitleg kon vinden over try/catch, error objects, etc. die ik begreep. Ik begrijp het nu, maar ik heb er alsnog voor gekozen om het zonder te doen. Mijn uitgewerkte feature in GameMatch is filteren, waar ik een form voor heb gebruikt. De error handling die ik heb toegevoegd zorgt ervoor dat een gebruiker de form niet kan submitten zonder iets in te vullen. Toen ik opzocht hoe ik dit moest doen zag ik dat er een package is van express, namelijk express-validator, die een form kan checken op lege inputs.  
Deze heb ik geïnstalleerd en gebruikt om de radiobuttons op mijn filter pagina te checken.  
Om te beginnnen heb ik dit stuk code toegevoegd aan likeRoutes.js:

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
Voor tekst inputs zou je in plaats van `.exists()` `.isLength({ min: 1 })` gebruiken om te checken of er iets in de input staat. Zo zijn er nog een hoop andere voorwaarden die je kunt gebruiken of combineren om te checken of de waarde in de input geldig is.

Vervolgens heb ik het getSimilarUsers object


# Bronnen
* Bichard, L. (2021, 30 maart). Node.js Error Handling Best Practices: Ship With Confidence. Geraadpleegd op 24 juni 2021, van https://stackify.com/node-js-error-handling/
* Babich, N. (2019, 2 september). Best practices in mobile UX design: Creating error messages! Geraadpleegd op 24 juni 2021, van https://usersnap.com/blog/error-messages-best-practices/
* Error handling in node.js. (z.d.). Geraadpleegd op 24 juni 2021, van https://nodejs.dev/learn/error-handling-in-nodejs