## Wat is de chat functie?
Nadat de gebruiker is gematched met een andere gebruiker komt hij op het chat scherm. Daar staan dan alle matches van die gebruiker. Hij kan er dan op eentje klikken en een berichtje sturen zoals in whatsapp. 

## Socket.io
Voordat ik kan uitleggen wat ik heb uitgewerkt moet ik het eerst even hebben over [socket.io](https://socket.io/). Dit is een package die client-side javascript laat communiceren met de server-side javascript en weer terug. Hierdoor kan je dus van een client-side naar een andere bijvoorbeeld berichten sturen. Dit is dus de basis van een goed werkende chat functie.

## Hoe heb ik de chat functie gemaakt?
### Chat list
#### Backend
Het eerste is de chat list. Dit is dus de lijst met mensen waar jij een match mee hebt. Die lijst vind ik door eerst de gebruiker zelf op te zoeken met de id in de url. En dan die naar de backend sturen en opvragen wie daar een match mee heeft.
 Die lijst staat dan in een formulier en elke user is dan een button met een value van hun naam. Als je er op een klikt wordt je naar de chat self gestuurd

#### Frontend
De lijst met geladen users hebben een profielfoto. Als die foto niet bestaat of er geen foto is opgegeven wordt er een default foto neergezet.

### Chat self
#### Backend
Wat de chat self doet zodra je daarop land is kijkt naar de gebruiker zelf (haalt hij weer uit de url) en de andere user. Hij kijkt dan in de backend of er al een gesprek tussen hun 2 bestaat en als dat niet zo is maakt hij een object daarvoor aan. Als dat wel zo is haalt hij de messages van dat gesprek op die in de backend zijn opgeslagen. Dan renderd hij de pagina.

#### Frontend
Zodra je naar de chatself pagina gaat join je een room. De key daarvan is de naam van beide users in alfabetische volgorde. Ik kon zelf geen betere manier bedenken in de korte tijd, maar als ik meer tijd had was dit iets wat ik had geprobeerd te veranderen. Bij een bericht sturen wordt duidelijk waarom dit belangrijk is.

### Chat bericht sturen
#### Backend
Als je javascript uit staat stuurt hij je naar de chat/chatMessageReceived/user.id pagina. Die wordt dan doorgestuurd naar een functie in de backend socket. In die backend socket functie wordt de message toegevoegd aan de messages van dat gesprek en wordt de message naar de room die we eerder hadden aangemaakt gestuurd. Hierdoor hoeft de andere gebruiker niet te refreshen om het bericht te zien. Daarna wordt je weer teruggestuurd naar de chatself pagina

#### Frontend
De client-side javascript zorgt ervoor dat de hele omweg naar chatmessagereceived wordt overgeslagen. Hij prevent dat en stuurt gewoon meteen een message met socket.io om de backend socket functie te activeren. Hierdoor wordt de pagina niet gerefreshed. Als de gebruiker ook zijn javascript heeft uitstaan moet hij elke keer refreshen als hij wil kijken of er een nieuw bericht is binnengekomen.

## Moeilijkheden?
De grootste moeilijkheid die ik had was het progressive enhancment deel. 

## Wat heb ik niet gemaakt?