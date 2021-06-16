# MVC model
**Author: Milan**

> #1 - Build and structure your node.js application (MVC Model)
> Work on the 'architecture' of your application. In node.js applications we often use the MVC model (model, view, controller). You can for example split up your route logic into seperate modules.

Tijdens de mondelingen voor project tech en backend development kreeg ik al wat positieve feedback op het gebruiken van een router. Dit kon zelfs nog uitgebreider door het MVC model op te zetten. Dit leek mij een leuke uitdaging — en was toevallig ook één van de topics voor backend.

## MVC explained
MVC (Model-view-controller) is een architectonisch software ontwerppatroon wat een applicatie opsplitst in drie stukken:

1. **Model**: De data die overgedraagd kan worden tussen de view en controller. Dit kan bijvoorbeeld een User object zijn, waar in de controller de data gemanipuleerd en geupdate wordt — of in de view, waar de user gepresenteerd wordt.
2. **View**: De view wordt gebruikt voor het tonen van de User Interface van een applicatie.
3. **Controller**: De controller zorgt voor de logica in de applicatie. Het kan data manipuleren, inkomende verzoeken en alle bedrijfslogica verwerken.
<p align="center">
<img src="images/MVC.png" width="50%"/>
</p>
<br>

[_Tutorialspoint 2021_](https://www.tutorialspoint.com/mvc_framework/mvc_framework_introduction.htm)

## Eigen implementatie
Voor het implementeren van het MVC model heb ik de folder structuur opgezet. Deze ziet er zo uit (alleen backend):

```bash
├── src
    ├── config
    ├── controllers
    ├── models
    ├── routes
    ├── tools
    └── views
```

### Src
In de src folder hebben we zes subfolders:
1. Config - voor het opzetten van bepaalde modules
2. Controllers - voor de controllers (logica) van het project
3. Models - voor schema's van de database modellen
4. Routes - voor de routes
5. Tools - voor reusable components
6. Views - voor de views (templating engine)

### File structure
```bash
└── src
    ├── controllers
    │   ├── ChatController.js
    │   └── ProfileController.js
    ├── models
    │   ├── Conversation.js
    │   └── User.js
    ├── routes
    │   ├── chatRoutes.js
    │   └── profileRoutes.js
    └── views
        └── pages
            ├── chat.njk
            └── profile.njk
```

Zoals we in de file structure kunnen zien, gebruiken we voor elke feature een nieuwe controller, route, view, etc. Zo kan iedereen makkelijk aan zijn eigen component werken, terwijl alles wel mooi in een geheel vormt uiteindelijk.

### Models
Voor de models maak ik gebruik van mongoose. Mongoose laat me een schema creëeren. Zo definiëren we hoe een bepaald object er in de database uit moet zien. Een voorbeeld:

```Javascript
// User Schema
const mongoose = require('mongoose');

const UserSchema = mongoose.Schema({
    // User properties go here
});

const User = mongoose.model('User', UserSchema);

module.exports = User;
```

We zien hier dat een UserSchema aanmaken. Deze koppelen we aan een model en exporteren deze. Het is van belang dat we de User met een hoofdletter schrijven, want zo weet mongoose dat dit model bij de users collectie hoort.

### Views / Routes
De views zijn de nunjucks bestanden deze worden gerendered in de controllers. Deze koppelen we aan een controller in de routes. De routes zorgen ervoor dat de juiste content wordt geladen wanneer een gebruiker naar een bepaald stukje van de webite gaat.

```Javascript
/**
 * Login Route
 */

const router = require('express').Router();
const LoginController = require('../controllers/LoginController');

router.get('/login', auth.isLoggedOut, LoginController.getLogin);

module.exports = router;
```
Hier zien we een voorbeeld van de login route. Wanneer de gebruiker naar /login gaat, dan wordt de LoginController.getLogin functie opgeroepen. Deze routes kunnen we dan in de server definiëren.

```Javascript

/**
* Server.js
*/
const express = require('express');
const app = express();

const homeRoutes = require('./src/routes/homeRoutes.js');

app.use('/', homeRoutes);

```

### Controllers
In de controller gebeurd alle logica. Hier kunnen we bijvoorbeeld zien wat er gebeurd wanneer de gebruiker uitlogt, wanneer de gebruiker naar login gaat en wanneer de gebruiker succesvol is ingelogt.

```Javascript
// Login Controller
const passport = require('passport');

const getLogin = (req, res) => {
    res.render('pages/home/login.njk');
};

const getLogout = (req, res) => {
    req.logout();
    res.redirect('/');
};

const loginUser = passport.authenticate('local', {
    successRedirect: '/',
    failureRedirect: '/login?error=true',
});

module.exports = { getLogin, getLogout, loginUser };
```

## Conclusie
Het MVC is een erg krachtig model. Het helpt niet alleen om een goede structuur in je project te krijgen, maar ook zorgt het voor leesbare code en bestanden die vaak niet langer dan 200 regels zijn. Zo heb je ook de mogelijkheid om makkelijker te debuggen. Dit is heel handig voor in een teamproject, wanneer je soms wel is afhankelijk bent van andermans code.

### Bronnen
MVC Framework - Introduction - Tutorialspoint. (z.d.). Tutorialspoint. Geraadpleegd op 16 juni 2021, van https://www.tutorialspoint.com/mvc_framework/mvc_framework_introduction.htm
MVC model. (z.d.). [Illustratie]. Wikipedia. https://upload.wikimedia.org/wikipedia/commons/thumb/a/a0/MVC-Process.svg/1200px-MVC-Process.svg.png