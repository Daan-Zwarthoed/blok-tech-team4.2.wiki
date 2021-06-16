# User authentication
**Author: Milan**

> #14 - Implement user authentication with passport.js
> Passport is authentication middleware for Node. It offers more detailed support for authentication using a username and password but also external login methods like Facebook, Twitter.

Omdat ik al tijdens mijn individuele stukje de feature profielen bekijken en aanmaken had gedaan, leek het mij logisch om voor het teamgedeelte login en registeren uit te werken. Om te bepalen wanneer een gebruiker ingelogt is (en een sessie aan te maken), kunnen we gebruik maken van van passport.

## Passport explained
Passport is een verificatie 'middleware' voor Node. Het is gebouwd voor één specifiek doeleinde: het verifiëren van verzoeken [passport](http://www.passportjs.org/). Door middel van passport kunnen we een sessie meegeven wanneer een gebruiker inlogt (```passport.serializeUser```). Passport slaat de gebruiker's Userid op in een cookie. De huidige/sessie gebruiker kan je ophalen door middel van de ```req.user``` deze roept dan de ```passport.deserializeUser``` aan.

## Eigen implementatie
Omdat we in onze applicatie gebruik maken van een formulier, gebruiken we de localStrategy. De localStrategy accepteerd een username en een password. Deze moeten dan ook in het login formulier voorkomen. Omdat ons wachtwoord gehashed is met bcrypt, moeten we hier ook nog rekening mee houden.

```Javascript
passport.use(
        new localStrategy((username, password, done) => {
            User.findOne({ username }, (err, user) => {
                if (err) return done(err);
                if (!user)
                    return done(null, false, {
                        message: 'Incorrect username.',
                    });

                bcrypt.compare(password, user.password, (err, res) => {
                    if (err) return done(err);
                    if (res === false)
                        return done(null, false, {
                            message: 'Incorrect password.',
                        });

                    return done(null, user);
                });
            });
        })
    );
```

In de login route kunnen we aan de post methode een stukje logica meegeven wanneer het inloggen is gelukt of niet gelukt is:

```Javascript
const loginUser = passport.authenticate('local', {
    successRedirect: '/',
    failureRedirect: '/login?error=true',
});

router.post('/login', LoginController.loginUser);
```

We kunnen de gebruiker ook uitloggen door middel van ```req.logout```:

```Javascript
const getLogout = (req, res) => {
    req.logout();
    res.redirect('/');
};

router.get('/logout', LoginController.getLogout);
```

### Check of gebruiker is ingelogt

Soms willen we dat een gebruiker bepaalde pagina's niet kan openen. Zo willen we niet dat een uitgelogde gebruiker profielen kan bereiken. Hetzelfde voor een ingelogde gebruiker. Die willen we niet naar login laten gaan.

```Javascript
const isLoggedIn = (req, res, next) => {
    if (req.isAuthenticated()) return next();
    res.redirect('/login');
};

const isLoggedOut = (req, res, next) => {
    if (!req.isAuthenticated()) return next();
    res.redirect('/');
};

module.exports = { isLoggedIn, isLoggedOut };
```

Met dit stukje code checken we of de gebruiker is ingelogt of uitgelogt. Dit kunnen we meegeven in onze routes:

```Javascript
router.get('/', auth.isLoggedIn, HomeController.getHome);

router.get('/login', auth.isLoggedOut, LoginController.getLogin);
```

Als iemand niet ingelogt is en home wilt bereiken, dan wordt hij teruggestuurd naar de /login page. Idem dito voor wanneer een ingelogde gebruiker /login te bereiken, hij wordt teruggestuurd naar de / route.

## Conclusie
Passport is een super handige manier om snel loginverzoeken te verifiëren en hier sessies aan te koppelen. Het is zeer flexibel, je kan zelfs met bijvoorbeeld Twitter of Facebook inloggen op een andere applicatie.

### Bronnen
Documentation - Passportjs (z.d.). Passport. Geraadpleegd op 16 juni 2021, van http://www.passportjs.org/
