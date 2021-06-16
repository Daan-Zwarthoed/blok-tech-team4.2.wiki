# Linter

**Author: Milan**

> Een linting tool helpt voor het 'scannen' op fouten in een stukje code. Dit geldt voor zowel programming errors, bugs, stylistic errors of suspicious constructs [_Guimarães (2020)_](https://sourcelevel.io/blog/what-is-a-linter-and-why-your-team-should-use-it). De linter zorgt ervoor dat je je tijd niet verdoet om 'stomme' foutjes op te lossen en regelt dat een project een coding standaard aanhoud [_Hartikainen (2015)_](https://www.sitepoint.com/comparison-javascript-linting-tools/).

## TLDR

**GIF 1: Singlequotes, whitespace and no trailing comma**
<img src="images/eslintrc-multiple.gif" width="100%"/>
<br>

**GIF 2: Prefer const**
<img src="images/eslintrc-preferconst.gif" width="100%"/>
<br>

**GIF 3: Unused variables**
<img src="images/eslintrc-unusedvariable.gif" width="100%"/>
<br>

**GIF 4: Delete unnecessary whitespace**
<img src="images/eslintrc-whitespace.gif" width="100%"/>

## Onze linter

```json
{
    "extends": [
        "wesbos"
    ],
    "rules": {
        "no-console": "off",
        "new-cap": 0,
        "eqeqeq": "off",
        "default-case": "off",
        "no-unused-vars": "off",
        "no-plusplus": [
            2,
            {
                "allowForLoopAfterthoughts": true
            }
        ],
        "prettier/prettier": [
            "error",
            {
                "trailingComma": "es5",
                "endOfLine": "auto",
                "singleQuote": true,
                "printWidth": 120,
                "tabWidth": 4
            }
        ]
    }
}
```
| Rules | Uitleg |
| ------- |------------------ |
| No-console  | Is off zodat we waardes kunnen console loggen waar nodig is. |
| Eqeqeq | Is off zodat we waardes (zoals een ObjectId) gelijk kunnen stellen aan een string.              |
| Default-case | Is off zodat we bij een switch statement niet per se een default waarde moeten meegeven.               |
| No-plusplus   | Is bij for loopjes uitgeschakeld zodat we gewoon 
```Javascript 
let i = 0; i < arr.length; i++ 
``` 
kunnen doen. |

## Vergelijking Linters

Er zijn een aantal populaire linters. Om de geschikte voor ons team te kiezen heb ik ze vergeleken.

### ESLint

**Voordelen**

- Meest flexibele linter, elke 'rule' kan aan-/uitgezet worden, plus extra.
- ES6 support.
- Heeft meer rules dan alle andere linters.

**Nadelen**

- Je moet zelf wat aanpassingen aan de configuratie maken.

### JSHint

**Voordelen**

- Support voor een heleboel libraries.
- ES6 support.
- Heeft een configuratie file.

**Nadelen**

- Het is soms lastig te weten wat een error geeft.
- Je kan geen custom rules toevoegen.

### JSLint

**Nadelen**

- Geen configuration file.
- Gelimiteerd aantal configuratie opties.
- Weinig documentatie.

### Keuze

We hebben voor ESLint gekozen. Het is in vrijwel alle aspecten de beste linter die bestaat. Met [de video van wesbos](https://www.youtube.com/watch?v=lHAeK8t94as) hebben we gemakkelijk ESLint kunnen installeren in combinatie met prettier. Hierdoor hebben we maar 1 file nodig om zowel ESLint als Prettier te initialiseren, namelijk de .eslintrc file. De configuratie van wesbos bevat al wat handige instellingen. Zelf hebben we nog een aantal aanpassingen gemaakt om het iets fijner voor onze eigen smaak te maken. Zo hebben we bijvoorbeeld de 'noconsole instelling veranderd', want we vinden het fijn om soms een waarde tijdens het testen te loggen.

### Bronnen

Guimarães, G. (2020, 4 december). What is a linter and why your team should use it? SourceLevel. https://sourcelevel.io/blog/what-is-a-linter-and-why-your-team-should-use-it

Hartikainen, J. (2015, 15 maart). A Comparison of JavaScript Linting Tools - SitePoint. Sitepoint. https://www.sitepoint.com/comparison-javascript-linting-tools/
