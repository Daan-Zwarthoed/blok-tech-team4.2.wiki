# Coding standards and folder structure
**Author: Milan**

Een van mijn topics (voor backend) is: *“#1 - Build and structure your node.js application (MVC Model)”*. Daarom leek het mij handig om degene te zijn die verantwoordelijk was voor de coding standards (en natuurlijk de folder structure). Een “deep diving” in het MVC model bevind zich [hier](https://github.com/Daan-Zwarthoed/blok-tech-team4.2/wiki/mvc).

## Coding standards

> Anyone can write code that a computer can understand. Good programmers write code that humans can understand.
> [_Fowler (2018)_](https://twitter.com/martinfowler/status/1067179181140844544)

Omdat we in teamverband werken, is het noodzakelijk dat iedereen elkaars code begrijpt. Soms kan het zelfs zo zijn features of components afhankelijk van andermans werk. Daarom hebben we een aantal coding standards opgesteld. Zo blijft code van iemand anders toch wel vertrouwd.

1. We gebruiken ES6 syntax.
2. We volgen allemaal dezelfde file opbouw: variabelen > functies > exports.
3. We commenten wat een functies doet/inhoud.
4. We verwijderen onze console.logs wanneer ze niet meer van pas komen.
5. We verwijderen dead code.
6. We gebruiken zo min mogelijk var.
7. We formatteren altijd onze code.
8. We gebruiken in onze javascript single quotation marks en in onze template engine double quotation marks.
9. Controllers en Models beginnen met een hoofdletter. Verder gebruiken we de camelCase methode voor het benoemen van variabelen.

Mocht één van deze standards niet gebruikt worden, dan proberen we dit te corrigeren door middel van het reviewen (van bijv. een pr) en laten we dit weten. We hebben ook een linter geïnstalleerd. Daar kan je [hier](https://github.com/Daan-Zwarthoed/blok-tech-team4.2/wiki/linter) meer over te weten komen.

## Folder structure

Voor onze folder structure heb ik een soort template opgezet. Met deze template kunnen we makkelijk de server-side en client-side van elkaar onderscheiden. En worden de meeste files niet groter dan 200 regels. Zo wordt alles een stuk overzichtelijker en werkt iedereen volgens dezelfde methode (MVC).

```bash
├── node_modules
├── src
│   ├── config
│   ├── controllers
│   ├── models
│   ├── routes
│   ├── tools
│   └── views
├── static/public
│   ├── css
│   ├── fonts
│   ├── images
│   ├── js
│   ├── scss
│   └── uploads
├── .env
├── .env_sample
├── .eslintrc
├── .gitignore
├── LICENSE
├── package-lock.json
├── package.json
├── README.md
└── server.js
```

### Src
In de src folder hebben we zes subfolders:
1. Config - voor het opzetten van bepaalde modules
2. Controllers - voor de controllers (logica) van het project
3. Models - voor schema's van de database modellen
4. Routes - voor de routes
5. Tools - voor reusable components
6. Views - voor de views (templating engine)

### Public
In de public folder hebben we ook een aantal subfolders:
1. Css - de gecompilede css
2. Fonts - voor typografie die we in onze app gebruiken
3. Images - voor statische afbeeldingen die we gebruiken
4. Js - voor client-side javascript
5. Scss - voor alle sass-bestanden (voor meer info: bekijk de [build tools](https://github.com/Daan-Zwarthoed/blok-tech-team4.2/wiki/buildtools)).

### Bronnen
Martin Fowler. (2018). Twitter. https://twitter.com/martinfowler/status/1067179181140844544
