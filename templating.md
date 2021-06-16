# Templating Engine
**Author: Milan**

> Een templating engine is software ontworpen om templates te combineren met een datamodel. Om zo pagina's te creëeren die door en door de website hetzelfde er uitzien [_Holligan (2019)_](https://teamtreehouse.com/library/what-is-a-template-engine).

## Wat heeft iedereen gebruikt?
| Teamlid | Templating Engine |
| ------- |------------------ |
| Akshay  | Nunjucks          |
| Daan    | Pug               |
| Maylinn | EJS               |
| Milan   | Nunjucks          |

### Wat vonden we ervan?
| Teamlid | Comment |
| ------- |:------------------ |
| Akshay  | Wel toegangkelijk, makkelijk te leren, niet al te complex, omdat het veel op HTML lijkt. Als je het eenmaal door hebt gaat het best wel vloeiend — “het balletje begint dan wel te rollen”.          |
| Daan    | Pug is een vrij aparte templating engine. De syntax is vrij verwarrend en niet makkelijk om te gebruiken.               |
| Maylinn | EJS was best makkelijk om te leren. Het lijkt op een combinatie van HTML en Javascript. Het komt daardoor best vertrouwd over.               |
| Milan   | Nunjucks was super simpel om te gebruiken. De syntax leek erg op HTML. Er was veel documentatie geschreven door de developers: Mozilla.          |


## Vergelijking
Er is wat onderzoek gedaan naar verschillende templating engines. Hier hebben we vooral gekeken naar de **syntax** en **documentatie**. Dit komt, omdat we niet opgescheept wille zitten met een probleem waarvan we niet weten of we het wel kunnen oplossen. Of dat de documentatie niet in orde is en dat we daarom onze features niet kunnen maken. We hebben uiteindelijk vier templating engines vergeleken namelijk:

### EJS
**Voordelen**
- EJS is een van de populairste templating engines met 8.334.185 wekelijkse downloads.
- EJS is zowel makkelijk te installeren als gebruiken. De syntax is bijna HTML + plain + Javascript.
- Voor EJS is er veel op het internet te vinden.
- EJS ondersteund caching, custom file loading en client-side support.

**Nadelen**
- Hoewel er veel op het internet over te vinden is, zijn de EJS docs vrij mager.
- EJS heeft geen block inheritance.

### Nunjucks
**Voordelen**
- Nunjucks' syntax is vrij eenvoudig te begrijpen.
- Nunjucks is makkelijk te installeren. 
- De documentatie van Nunjucks is erg uitgebreid.
- Nunjucks ondersteund block inheritance, asynchronous control en macros.

**Nadelen**
- Nunjucks is een van de minder populaire templating engines met 364.279 wekelijkse downloads.

### Handlebars
**Voordelen**
- Handlebars is een van de populairste templating engines met 8.064.955 wekelijkse downloads.
- Doordat Handlebars zo populair is, is er veel op het internet over te vinden.

**Nadelen**
- Het installeren van handlebars kan soms nog wel lastig zijn.
- De documentatie was (voor mij) erg vaag te navigeren.

### Pug
**Voordelen**
- Wanneer je Pug goed begrijpt, kan het erg tijdbesparend zijn om te gebruiken.
- Pug heeft een uitgebreide documentatie.
- Pug is makkelijk te installeren.

**Nadelen**
- De syntax is anders dan traditionele templating engines.
- Nunjucks is een van de minder populaire templating engines met 1.189.534 wekelijkse downloads.

### Keuze
Hoewel Nunjucks de minst populaire templating engine was, hebben we er toch voor gekozen, want we vonden de syntax ontzettend fijn en logisch. Het leek erg veel op gewone HTML, waardoor het ook wel vertrouwd aan voelt. Wat een stuk minder was bij pug, maar ook bij EJS want daar was het declareren de variabelen niet helemaal duidelijk voor ons. Verder had Nunjucks het meeste (eigen) documentatie van de templating engines en was het ontzettend makkelijk om op te zetten. En twee teamleden gebruikte al Nunjucks, dus de helft van ons team was al bekend hiermee.

### Nunjucks syntax
Om een beeld te krijgen van de syntax van Nunjucks hebben we hier een voorbeeld van een lijstje met aanbevolen gebruikers. Het gebruikt een ```if``` en ```for``` loopje.
```html
<!-- Recommended users -->
  {% if recommendedUsers.length > 0 %}
    <section class='show-users'>
      <h1>Aanbevolen voor jou</h1>
      <ul class='user-list'>
        {% for recommendedUser in recommendedUsers %}
          <!-- User Card -->
          <li>
            <a href='/profiles/{{recommendedUser._id}}'>
              <img src={{recommendedUser.avatar.path}}>
              <h3>{{recommendedUser.name}}</h3>
              <p>{{recommendedUser.description}}</p>
              <!-- Category -->
              <ul>
                <li>{{recommendedUser.category}}</li>
              </ul>
            </a>
          </li>
        {% endfor %}
      </ul>
    </section>
  {% endif %}
```

### Bronnen
Holligan, A. (2019, 12 januari). What is a Template Engine? Team Treehouse. https://teamtreehouse.com/library/what-is-a-template-engine