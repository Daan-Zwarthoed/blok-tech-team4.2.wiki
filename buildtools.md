# Build tools

## Wat is SCSS?
SCSS is een preprocessor van CSS. 
Stylesheets kunnen groter, complexer en moeilijker te onderhouden zijn; daarom kan een CSS pre-processor bij helpen. Het is een uitgebreidere versie van de reguliere CSS styling. Alleen kan je veel meer dingen mee zoals variabelen, nesting en mix-ins(herbruikbare compponenten). In CSS zelf kan je ook variabelen gebruiken maar die beperkt tot één bestand. Met SCSS kan je verschillende bestanden van verschillende webpagina's laten importeren naar één bestand zodat het samen een geheel vormt. SCSS formatteert content voor webpagina's.

Alle bestanden behalve de het hoofd .scss bestand bevatten een "_" zodat Sass weet dat het bestand niet bij CSS gegenereerd wordt.

### Sass
Sass is ook een preprocessor scripting language die wordt 'compiled' naar CSS. Het heeft zijn eigen originele manier van schrijven. 

```scss
@charset "UTF-8";

/* Imports */
@import 
    "chat/_chatList.scss", 
    "chat/_chatSelf.scss", 
    "profiles/_profile.scss", 
    "home/_form.scss",
    "home/_onboarding.scss",
    "global/_variables.scss",
    "global/_global.scss",
    "global/_fonts.scss",
    "like/_like.scss",
    "filter/_filter.scss",
    "partials/_header.scss",
    "partials/_footer.scss";
```

## Less VS Sass?

|          | **LESS** | **Sass** |
| :--- | :--- | :--- |
| **Basic verschillen**| Helpt efficiënter CSS styling schrijven | Is een dynamische taal die wordt geschreven in Javascript |
| **Features** | Stabiel, krachtig en makkelijk met CSS te combineren, lijkt op CSS, herbruikbaar | Een clean en georganiseerde Javascript code die ook her te gebruiken is |
| **Errors** | Sass kan errors in de syntax detecteren | Less heeft uitgebreidere errormeldingen die laat zien waar en waarom de error heeft plaats gevonden |
| **Functions** | User kan eigen functies maken en benoemen met behulp van parameters | User gebruikt Javascript om waardes en HTML elementen te manipuleren, heeft meerdere functies m.b.t. kleur |

### Conclusie
Sass kan gemakkelijk en toegankelijk zijn voor gebruikers omdat ze hun eigen syntaxes kunnen kiezen. Less heeft weer als voordeel dat je als user met functions en mixins kan spelen in verschillende situaties. Beide hebben hun voordelen en nadelen dus kan de user zelf bepalen welke voor hem/haar het best is. 


## Sass VS Scss
Het grootste verschil zit in de soort sytax die deze pre-processors gebruiken. Sass gebruikt geen curly braces({}) en semi-colons(;). Scss doet dit weer wel en lijkt daarom ook sprekend op css. Zo is deze ook niet iets toegankelijker. Ook hier kan de user zelf bepalen welke manier het beste is voor zichzelf.

## Build & Watch Sass
Build: Wanneer we iets bouwen, compiled het van een scss bestand naar een css bestand.

Watch: Hier scant het naar elke kleine verandering in de code en slaat deze dan weer op. 


## Bronnen

SCSS File Extension - What is an .scss file and how do I open it? (2021, 11 januari). Fileinfo.Com. https://fileinfo.com/extension/scss

GeeksforGeeks. (2021, 25 januari). What is the difference between SCSS and SASS ? https://www.geeksforgeeks.org/what-is-the-difference-between-scss-and-sass/

Pedamkar, P. (2021, 18 maart). SASS vs LESS. EDUCBA. https://www.educba.com/sass-vs-less/

Olawanle, J. (2021, 11 januari). Sass vs Scss. DEV Community. https://dev.to/olawanle_joel/sass-vs-scss-odf

Pedamkar, P. (2021b, maart 19). SASS vs SCSS. EDUCBA. https://www.educba.com/sass-vs-scss/

