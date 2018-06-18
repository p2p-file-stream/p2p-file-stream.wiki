# Software Architecture Document 😞

# Inleiding

Zie het “Analyse Document” voor een beschrijving van de requirements. 

# Systeem Context (C1)
![System Context diagram](https://d2mxuefqeaa7sj.cloudfront.net/s_8E79F4362DB17756CED7AD26B7FD7415A656C9F889FC826F3E98DC59C0B53290_1525776505655_C1.jpg)


De gebruiker kan met de app bestanden versturen tussen twee apparaten. Ook kan hij een stuk tekst verzenden. Het andere apparaat kan van hemzelf zijn, of van een andere gebruiker.

Voor authenticatie worden externe OAuth2 providers gebruikt.

# Containers en technologiekeuzes (C2)
## Container diagram
![Container diagram](https://d2mxuefqeaa7sj.cloudfront.net/s_8E79F4362DB17756CED7AD26B7FD7415A656C9F889FC826F3E98DC59C0B53290_1525876127326_c21.jpg)


De **Accountserver** slaat accounts op in een *database*. Via een REST-api kan er worden ingelogd, een nickname worden gekozen, en een gebruiker kan worden gevonden op nickname. Wanneer er een nickname wordt aangevraagd, wordt er een Json Web Token (JWT) teruggestuurd, die nodig is om te verbinden met de *Rendezvous-server*.

De **Account Store** maakt gebruik van een database, en draait op dezelfde machine als de *Accountserver*. Hierin worden accounts opgeslagen en devices die een nickname hebben aangevraagd.

De **Rendezvous-server** zorgt dat peers een connectie met elkaar kunnen opzetten. Deze server stuurt de twee clients elkaars locale en publieke IP-adressen en poortnummer. Zo kunnen ze met *hole punching* een peer-to-peer verbinding opzetten over de kortste route. Als de pogingen voor een P2P verbinding falen, bied deze server een *fallback* waarbij de sockets geforwarded worden (relay server).

De **Rendezvous-server** houd ook alle open sessies bij. Het chatverzoek wordt door deze server verwerkt. Deze WebSocket-interface heet *sessionServer*, en wordt gebruikt door de *Native Apps* en de *Webapp*.

De **Native Apps** zijn clients voor platformen zoals Microsoft Windows, macOS, Linux en Android. Ze maken gebruik van de *Accountserver* en *Rendezvous-server* om in te loggen en een verbinding met elkaar op te zetten. Als dit is gelukt, is er een end to end encrypted P2P verbinding tussen de twee clients.

Een andere gebruikersinterface is de **Webapp**. Omdat een browser geen P2P verbinding kan maken, wordt die taak gedelegeerd aan de **Webserver**. Er is geen centrale webserver, maar de webserver moet zelf gehost worden door gebruikers. De native clients hebben een embedded webserver, maar de webserver is ook standalone te gebruiken.

De *Webapp* en *Native Apps* hebben een **LocalStore** waar ze de JWT, de keys voor E2EE en chatgeschiedenis opslaan. In het geval van de *Webapp* wordt hiervoor de localStorage van de browser gebruikt. De *Native Apps* gebruiken een database.


## Technologiekeuzes

De *Accountserver* en *Rendezvous-server* draaien op Linux machines.

| **Container**  | **Programming language** | **Frameworks**                                                                   |
| -------------- | ------------------------ | -------------------------------------------------------------------------------- |
| Account Server | Kotlin                   | [Spring boot](https://spring.io/)                                                |
| Webapp         | Typescript               | [Angular](https://angular.io/), [Angular Material](https://material.angular.io/) |
| Web Server     | Kotlin                   | [Spring boot](https://spring.io/)                                                |
| Desktop app    | Kotlin/Java              | JavaFX, [TornadoFX](https://github.com/edvin/tornadofx)                          |
| Android app    | Kotlin                   | Android API                                                                      |

# Componenten (C3)
![Component diagram](https://d2mxuefqeaa7sj.cloudfront.net/s_8E79F4362DB17756CED7AD26B7FD7415A656C9F889FC826F3E98DC59C0B53290_1525865175312_c3.jpg)

# Klassendiagrammen en sequence diagrammen (C4)
## Domeinmodel
![Domeinmodel](https://d2mxuefqeaa7sj.cloudfront.net/s_8E79F4362DB17756CED7AD26B7FD7415A656C9F889FC826F3E98DC59C0B53290_1525865396606_Domeinmodel.jpg)


Voor een GoogleLogin moet een token geverifieerd worden ([https://developers.google.com/identity/sign-in/web/backend-auth](https://developers.google.com/identity/sign-in/web/backend-auth)).

BinaryMessage bevat niet het volledige bestand, maar wordt in veel kleine berichten gestreamd. De applicatie moet bestanden ondersteunen die groter zijn dan het RAM geheugen.

## Sequence diagram: Init connection
![](https://www.dropbox.com/s/3hof2c50bcmk6t0/2018-05-15%2009.14.34.png?raw=1)

# Specificatie van interfaces
## AccountServer
| **URL & Description**           | **Request**                       | **Response**                                                |
| ------------------------------- | --------------------------------- | ----------------------------------------------------------- |
| POST /password
Sign up          | account: Account
password: String | success: Boolean
error: String (enum)                       |
| DELETE /password
Remove account | JWT                               | success: Boolean
error: String (enum)                       |
| POST /password/login
Login      | username
password                 | success: Boolean
token: Json Web Token
error: String (enum) |

## DeviceServer

Beheert devices. Elke device heeft een unieke nickname.

| **URL & Description**               | **Request**                                                          | **Response**                                              |
| ----------------------------------- | -------------------------------------------------------------------- | --------------------------------------------------------- |
| POST /nickname
Registratie nickname | device: Device
public-key: String
Account JWT if account is not null | success: Boolean
error: String (enum)
token: Nickname JWT |
| GET /certificate                    | Nickname JWT                                                         | certificate: Signed certificate

- public-key
- nickname  |

## SessionServer

In de WebSocket handshake moet een geldige JWT worden meegestuurd als header.

| **Description**                      | **Method** | **Parameters**                    |
| ------------------------------------ | ---------- | --------------------------------- |
| Verzend verzoek                      | request    | nickname: String                  |
| Beantwoord verzoek (confirm/decline) | response   | nickname: String
confirm: Boolean |

## SessionClient
| **Description**                            | **Method**    | **Parameters**                                                                                         |
| ------------------------------------------ | ------------- | ------------------------------------------------------------------------------------------------------ |
| Ontvang verzoek                            | request       | device: Device                                                                                         |
| Resultaat verzoek succes                   | response      | device: Device                                                                                         |
| Resultaat verzoek error                    | responseError | error: String (enum)

- Nickname not found or offline
- Request declined
- {nickname} has disconnected |
| Verwijder verzoek wanneer ander disconnect | deleteRequest | nickname: String
reason: String                                                                        |

## ChatProtocol

Hier moet de E2EE handshake plaatsvinden.
Om parallelle downloads te ondersteunen moeten grote berichten opgesplitst worden in kleinere pakketten. Het eerste pakket bevat een gecodeerd “Message” object met bestandsnaam en grootte. De inhoud wordt verstuurd per kilobyte.

| **Description**                                                                                                                                    | **Type** | **Body**                          |
| -------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | --------------------------------- |
| Send a text-message                                                                                                                                | text     | TextMessage                       |
| Send a binary file (only file-name and size)
After this message, a number of chunks are send.
Finally, the file must either be closed or canceled. | binary   | BinaryMessage                     |
| Chunk of a binary                                                                                                                                  | chunk    | message-index
BinaryMessageChunk  |
| Ends a file-stream, so the file can be closed                                                                                                      | close    | messageIndex: Int
cancel: Boolean |
| Start or resume sending chunks                                                                                                                     | start    | messageIndex: Int                 |
| Pause sending chunks because of full buffer (backpressure).                                                                                        | pause    | messageIndex: Int                 |
| Cancel the upload                                                                                                                                  | cancel   | cancel: Boolean                   |


