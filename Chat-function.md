## Wat is de chat functie?
Nadat de gebruiker is gematched met een andere gebruiker komt hij op het chat scherm. Daar staan dan alle matches van die gebruiker. Hij kan er dan op eentje klikken en een berichtje sturen zoals in whatsapp. 

## Socket.io
Voordat ik kan uitleggen wat ik heb uitgewerkt moet ik het eerst even hebben over [socket.io](https://socket.io/). Dit is een package die client-side javascript laat communiceren met de server-side javascript en weer terug. Hierdoor kan je dus van een client-side naar een andere client-side berichten sturen. Dit is dus de basis van een goed werkende chat functie.

## Hoe heb ik de chat functie gemaakt?
### Chat list
#### Wat is de chat list pagina?
De chat list pagina is de pagina met een lijst van alle gebruikers waar jij een match mee hebt. Bij die gebruikers staat dan de profielfoto en de naam.

#### Backend
Die lijst met matches vind ik door eerst de gebruiker zelf op te zoeken met de id in de url. En dan die naar de database sturen en opvragen wie daar een 
match mee heeft.

#### Frontend
De lijst met geladen users hebben een profielfoto. Als die foto niet bestaat of er geen foto is opgegeven wordt er een default foto neergezet.

![chat list pagina](https://docs.google.com/drawings/d/e/2PACX-1vT0VFWAQi6NFwAmU64vDV0RV6wE3L6-xdoExv2b-LKDwqd-vA_dxET03EVwCar6MRKL6QGgqTI7sd8N/pub?w=302&h=536)

### Chat self
#### Wat is de chat self pagina?
De chat self pagina is vrij simpel, het is de chat tussen 2 gebruikers. Waarin je berichten naar elkaar kan sturen.

#### Backend
Zodra je op de chat self pagina komt kijkt de backend naar de gebruiker zelf (haalt hij weer uit de url) en de andere user. Hij kijkt dan in de database of er al een gesprek tussen hun 2 bestaat en als dat niet zo is maakt hij er een aan. Als dat wel zo is haalt hij de messages van dat gesprek op die in de database zijn opgeslagen. Dan renderd hij de pagina.

#### Frontend
Zodra je naar de chatself pagina gaat join je een socket.io room. De key daarvan is de naam van beide users in alfabetische volgorde. Bij een bericht sturen wordt duidelijk waarom dit belangrijk is.

![chat self pagina](https://docs.google.com/drawings/d/e/2PACX-1vQJ2SKEGq-6kIgHUzVDzr_FQNuEb9tJQkhXR5S97Bxx2HQ2ZeCw2xvZmuLeSzNJodt2CHzGeKc7MuU_/pub?w=303&h=532)

### Chat bericht sturen
#### Wat is chat bericht sturen?
Chat bericht sturen is bij mij het lastigste op mijn pagina aangezien het met en zonder javascript net anders gaat zoals je hier verder kan lezen.

#### Backend
Als je javascript uit staat stuurt hij je naar de chat/chatMessageReceived/user.id pagina. Die stuurt dan een functie naar de socket.io om het bericht aan de database toe te voegen en het bericht naar de client-side te sturen in de room die je je eerder aan had toegevoegd. Hierdoor hoeft de andere gebruiker niet te herladen om het bericht te zien. Daarna wordt je weer teruggestuurd naar de chat self pagina.

#### Frontend
De client-side javascript zorgt ervoor dat de hele omweg naar de chatmessagereceived pagina wordt overgeslagen. Hij prevent dat en activeert gewoon meteen de functie in socket.io waar ik het net over had. Hierdoor wordt de pagina niet gerefreshed. Hieronder heb ik geprobeerd dat zo duidelijk mogelijk neer te zetten.

![Uitleg bericht sturen met en zonder javascript](https://docs.google.com/drawings/d/e/2PACX-1vR7kniPyLymDKZVCjpRPdoqi0J9wp8RjSQQmyITcJPIiu8ycGg0Q6aKFeI2z3wBP1swgRLv7kjOMmSJ/pub?w=984&h=1076)

## Moeilijkheden?
De grootste moeilijkheid die ik had was het progressive enhancment deel. Ik had namelijk nog nooit met socket.io gewerkt en een bericht sturen van de client-side en dan naar de server-side en weer naar een andere client-side was verrasend makkelijk. Alleen toen kwam het probleem, wat als iemand zijn javascript heeft uitstaan?

Zoals je hierboven kan zien moet ik dan van de server-side iets naar de client-side sturen. Daarover is op het internet echt bijna niks te lezen, dus hier moest ik zelf wat op bedenken. Ik ben toen op de oplossing gekomen dat ik een kopie aanmaak van het io object in de backend als iemand met javascript iets met socket.io doet. (Het io object kan je onder andere de emit functie op callen om een bericht te versturen). Zodra de gebruiker zonder javascript dan een bericht verstuurt call ik een functie die de kopie van dat io object gebruikt om het bericht te versturen. 

Dit werkte en zorgde ervoor dat als jij je javascript uitzet de andere gebruiker daar niks van merkt. Het enige verschil als je je javascript uit hebt staan is dat jij zelf elke keer moet refreshen om te kijken of je een bericht hebt binnengekregen. Als er geen copy van het io object bestaat wordt het bericht gewoon aan de database toegevoegd.

## Wat heb ik niet gemaakt, maar had ik kunnen doen met meer tijd/skills?
* Encryption<br>
Het eerste is dat de berichten die de user stuurt niet geyncript zijn. Het letterlijke bericht wordt gewoon in de database opgeslagen. Dit is natuurlijk voor een echte app totaal niet acceptabel, maar ik heb geen idee hoe dit moest dus dat had teveel tijd gekost voor dit project.
* Betere gespreks key<br>
Ik heb nu voor een gesprek een key met allebei de namen in alfabetische volgorde. Dat is voor nu wel goed, maar als er 20.000 mensen op je app zitten is dat lang niet secure genoeg.


