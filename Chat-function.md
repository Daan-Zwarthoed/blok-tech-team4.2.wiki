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
Zodra je naar de chatself pagina gaat join je een socket.io room. De key daarvan is de naam van beide users in alfabetische volgorde. Ik kon zelf geen betere manier bedenken in de korte tijd, maar als ik meer tijd had was dit iets wat ik had geprobeerd te veranderen. Bij een bericht sturen wordt duidelijk waarom dit belangrijk is.

### Chat bericht sturen
#### Backend
Als je javascript uit staat stuurt hij je naar de chat/chatMessageReceived/user.id pagina. Die stuurt dan een functie naar de socket.io om het bericht aan de database toe te voegen en het bericht naar de client-side te sturen in de room die je hierboven joinde. Hierdoor hoeft de andere gebruiker niet te refreshen om het bericht te zien. Daarna wordt je weer teruggestuurd naar de chatself pagina.

#### Frontend
De client-side javascript zorgt ervoor dat de hele omweg naar de chatmessagereceived pagina wordt overgeslagen. Hij prevent dat en activeert gewoon meteen de functie in socket.io waar ik het net over had. Hierdoor wordt de pagina niet gerefreshed.

## Moeilijkheden?
De grootste moeilijkheid die ik had was het progressive enhancment deel. Ik had namelijk nog nooit met socket.io gewerkt en een bericht sturen van de client-side en dan naar de server-side en weer terug naar de client-side was verrasend makkelijk. Alleen toen kwam het probleem, wat als iemand zijn javascript heeft uitstaan. Dan moet het bericht van de server-side naar de server-side naar de client-side gaan. Hier had ik erg veel moeite mee, omdat er online niet echt een oplossing voor was dus ik moest hier zelf wat op bedenken. Uiteindelijk is dat wel gelukt. Als user 1 zijn javascript uit heeft staan zal user 2 daar niks van merken. Het enige verschil als je je javascript uit hebt staan voor de user is dat je elke keer moet refreshen als je wilt checken of je een bericht hebt binnen gekregen.

## Wat heb ik niet gemaakt, maar had ik kunnen doen met meer tijd/skills?
* Encryption<br>
Het eerste is dat de berichten die de user stuurt niet geyncript zijn. Het letterlijke bericht wordt gewoon in de database opgeslagen.
* Betere gespreks key<br>
Ik heb nu voor een gesprek een key met allebei de namen in alfabetische volgorde. Dat is voor nu wel goed, maar als er 2000 mensen op je app zitten is dat lang niet secure genoeg.


