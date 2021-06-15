## Hoe werkt de filter functie?
Als de gebruiker is ingelogd, dan kan hij een match zoeken om samen mee te spelen. De gebruiker kan aangeven met wat voor soort speler ze gematched willen worden door te filteren op game, playstyle en playtime. Op basis van deze filters wordt er een match opgehaald uit de database. De gebruiker kan vervolgens de match liken of disliken.

## Game kiezen
Op het eerste scherm kun je een spel kiezen waar je op gematched zult worden.

### Backend
Elk spel is een aparte route die daarna leidt naar dezelfde filter pagina. Er wordt bij het kiezen van het spel een variabele meegegeven met de naam van dat spel die later wordt opgehaald om te filteren.  
![Screenshot game kiezen](https://raw.githubusercontent.com/MaylinnK/Project-Tech/main/img/chooseGame.PNG)


## Filteren
Op het tweede scherm kun je kiezen welke playstyle en playtime de match moet hebben. Als je op submit klikt worden de filters toegepast op de gebruikers in de database. Je kunt op dit scherm niet niets invullen, anders werkt de submit knop niet.

![Screenshot filteren](https://raw.githubusercontent.com/MaylinnK/Project-Tech/main/img/filter.PNG)
 
### Backend
De link in de eerste route geeft de naam van het spel mee aan de filter pagina. Deze wordt daar vervolgens in een input gezet met een display: none waar hij de waarde uit kan halen. 
Met deze waarde filtert hij de game collectie op het juiste spel. Hieruit kan hij de username van de gebruikers ophalen die het spel geliked hebben. Vervolgens filtert hij de user collectie op deze usernames en kiest hij 1 random gebruiker uit die in beeld komt als match.

