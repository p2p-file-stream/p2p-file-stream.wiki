# Analyse Document 📔

# Inleiding

Als Killerapp in het derde semester maak ik “Stream a File”, een file sharing applicatie zonder persistente opslag op een centrale server. Dit is een real-time, gedistribueerde applicatie, zoals vereist voor de Live Performance/Killerapp/Big Idea.
 
[Opdracht](https://portal.fhict.nl/Studentenplein/LMC/_layouts/15/WopiFrame.aspx?sourcedoc=/Studentenplein/LMC/1718vj/Software%20engineering/Kernfase/S3%20Distributed%20Software%20Engineering/SE3/liveperformance/S3_LivePerformance.docx&action=default)

# Planning

Het project begon 18 april 2018 (week 10).

| **Iteratie**     | **Einddatum**     | **Producten** |
| ---------------- | ----------------- | ------------- |
| 1 - Documentatie | 9 mei (week 12)   |               |
| 2 - Realiseren   | 30 mei (week 15)  |               |
| 3 - Afronden     | 20 juni (week 18) |               |
| Repareren        |                   |               |

Week 10 : Start Big Idea en sprint 1.

Week 13 : Start Sprint 2 Applicatie

Week 16 : Start Sprint 3 Afronding

Week 18 : Oplevering en assement

Week 19 : Herkansing/Reparatie


# Acties
| **ID** | **Omschrijving**                                                                                                                                          | **Belang** | **Use Case** |
| ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | ------------ |
| F1     | Een gebruiker kan inloggen met email/nickname en wachtwoord.                                                                                              | Should     |              |
| F2     | Een gebruiker kan inloggen met een Google account.                                                                                                        | Should     |              |
| F3     | Twee gebruikers kunnen een chat met elkaar openen.                                                                                                        | Must       | 1            |
| F4     | Meer dan twee gebruikers kunnen zich aansluiten bij een chat.                                                                                             | Wouldn’t   |              |
| F5     | In een chat kunnen bestanden worden gedeeld. Het bestand wordt gedownload bij de ontvanger.                                                               | Must       | 2            |
| F6     | De progress van het downloaden wordt weergeven.                                                                                                           | Should     |              |
| F7     | In een chat kunnen text-berichten worden verstuurd.                                                                                                       | Should     | 3            |
| F8     | Van een afbeelding wordt een preview gegeven.                                                                                                             | Could      |              |
| F9     | Een chat kan minimaal 2 deelnemers hebben. Als er iemand uitgaat, kunnen er geen berichten meer worden gestuurd. Text-berichten zijn nog wel te kopiëren. | Could      |              |
| F10    | Een gebruiker kan meerdere actieve chats hebben.                                                                                                          | Should     |              |
| F11    | Een ingelogde gebruiker heeft één gereserveerde nickname per apparaat.                                                                                    | Should     |              |
| F12    | Ingelogde client kunnen snel een chat openen met een andere client die als hetzelfde account is ingelogd.                                                 | Could      |              |
| F13    | Een android client kan een verbinding opzetten door een QR-code te scannen.                                                                               | Wouldn’t   |              |
| F14    | Een client kan een QR-code genereren en weergeven om een verbinding te accepteren.                                                                        | Wouldn’t   |              |
| F15    | De verbinding maakt gebruik van end-to-end encryption.                                                                                                    | Could      |              |
| F16    | Clients binnen dezelfde LAN kunnen snel een chat openen met elkaar.                                                                                       | Could      |              |
| F17    | Als een chat wordt opgezet via een nickname, wordt een chatverzoek verzonden. Dit verzoek moet door de andere gebruiker worden geaccepteerd.              | Should     | 1            |
| F18    | Een gebruiker kan een chat openen door de nickname van een andere gebruiker in te voeren.                                                                 | Must       | 1            |
| F19    | Bestanden kunnen parallel worden gedownload.                                                                                                              | Should     |              |
| F20    | De download-map kan worden aangepast per chat.                                                                                                            | Should     |              |
| F21    | Een nickname is aan te passen                                                                                                                             | Could      |              |
| F22    | Verify email                                                                                                                                              | Could      |              |
| F23    | Profile picture                                                                                                                                           | Could      |              |
| F24    | Chat history wordt lokaal opgeslagen in een database                                                                                                      | Could      |              |
| F25    | De applicatie geeft suggesties voor een nickname                                                                                                          | Should     |              |
| F26    | Bij het accepteren van een chatverzoek, kan je het account vertrouwen, zodat de volgende verzoeken automatisch worden geaccepteerd.                       | Could      |              |
| F27    | De chatgeschiedenis met een bepaalde nickname wordt in dezelfde view getoond.                                                                             | Could      |              |
| F28    | Gebruikers zien de voorgang van hun verzoek (ontvangen, gelezen)                                                                                          | Could      |              |

# Regels
| **ID** | **Omschrijving**                                       | **Belang** |
| ------ | ------------------------------------------------------ | ---------- |
| R1     | Nicknames zijn uniek voor elk apparaat                 | Must       |
| R2     | Text-berichten hebben een limiet van 10.000 characters | Should     |
| R3     | Bestanden hebben een limiet van 100 GB                 | Should     |
| R4     | Een nickname mag tussen de 3 en 25 tekens bevatten     | Should     |
| R5     | Bestanden mogen elke extensie hebben                   | Should     |

# Kwaliteitsattributen
| **Categorie**   | **Omschrijving**                                                                                                                  |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Performance     | De snelheid van het delen van bestanden moet sneller zijn dan het uploaden naar Google Drive en downloaden op een ander apparaat. |
| Beveiliging     | Wachtwoorden worden gehashed opgeslagen (met salt).                                                                               |
| Beveiliging     | Alle verbindingen over het internet moeten encrypted zijn. Bijvoorbeeld HTTPS en WebSocket over TLS.                              |
| Beveiliging     | De chat gebruikt end-to-end-encyption (E2EE).                                                                                     |
| Compatibaliteit | Windows 10 wordt ondersteund.                                                                                                     |
| Compatibaliteit | Ubuntu wordt ondersteund.                                                                                                         |
| Compatibaliteit | Google Chrome, Firefox en Microsoft Edge worden ondersteund.                                                                      |

# Schermopbouw

De schermopbouw lijkt op andere chat-apps zoals WhatsApp of Discord. Dus links een lijst met openstaande chats en aanbevolen contacten. Rechts de chatberichten onder elkaar, met de oudste onderaan. Berichten van de ander links uitgelijnd, en eigen berichten rechts. Onderaan de rechterkolom kan een nieuw bericht worden opgesteld. Hier is een tekstvak om tekst te typen of te plakken, een knop om bestanden te uploaden, en een verzendknop. Het moet mogelijk zijn om een bestand, afbeelding of tekst te slepen naar het chatvenster, of Ctrl-V te gebruiken.

![Eerste schets](https://www.dropbox.com/s/hpetcnoabug58w8/2018-05-08%2014.49.54.png?raw=1)

# Use Cases
## UC1 - Verbinden met Nicknames
| **Samenvatting** | Een gebruiker kan een verbinding opzetten met een andere online gebruiker door zijn nickname in te voeren.                                                                                                                                                                                                                                                                     |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Actoren**      | Ingelogde gebruiker “Henk”
Ingelogde gebruiker “Piet”                                                                                                                                                                                                                                                                                                                          |
| **Aannamen**     | 1. Henk heeft de nickname “Henk123”.
2. Piet weet de nickname van Henk.                                                                                                                                                                                                                                                                                                        |
| **Beschrijving** | 1. Piet klikt “Chat with nickname”.
2. Piet typt de nickname “Henk123” [1].
3. Henk ontvangt een chatverzoek van Piet [2].
4. Henk accepteert het chatverzoek [3,4].                                                                                                                                                                                                           |
| **Uitzondering** | 1. Henk is offline: Piet krijgt een melding “Nickname not found or offline”
2. Piet gaat offline voordat het chatverzoek is geaccepteerd: Het chatverzoek verdwijnt bij Henk.
3. Henk weigert het chatverzoek: Piet krijgt een melding “Chat request declined”
4. Henk gaat offline voordat hij het chatverzoek beantwoord: Piet krijgt een melding “Henk123 has disconnected” |
| **Resultaat**    | Piet en Henk hebben een werkende chat                                                                                                                                                                                                                                                                                                                                          |

## UC2 - Een bestand delen
| **Samenvatting** | In een chat kan een bestand worden gedeeld                                                                                                                                                                                                                               |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Actoren**      | Ingelogde gebruiker “Henk”
Ingelogde gebruiker “Piet”                                                                                                                                                                                                                    |
| **Aannamen**     | 1. Henk en Piet hebben een openstaande chat.                                                                                                                                                                                                                             |
| **Beschrijving** | 1. Piet klikt “Upload file” en kiest een bestand [1].
2. Piet klikt verzenden [2].
3. Piet en Henk zien een nieuw bericht in de chat verschijnen met een bestandsnaam en grootte.
4. Het bestand wordt gestreamd van Piet naar Henk [2].
5. Henk kan het bestand openen. |
| **Uitzondering** | 1. IO error bij uitlezen van bestand: Foutmelding
2. Network error: Foutmelding en chat wordt gestopt                                                                                                                                                                    |
| **Resultaat**    | Piet heeft een bestand naar Henk verzonden                                                                                                                                                                                                                               |

## UC3 - Tekstbericht verzenden
| **Samenvatting** | In een chat kan een bestand worden gedeeld                                                                                                                                                                                                                          |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Actoren**      | Ingelogde gebruiker “Henk”
Ingelogde gebruiker “Piet”                                                                                                                                                                                                               |
| **Aannamen**     | 1. Henk en Piet hebben een openstaande chat.                                                                                                                                                                                                                        |
| **Beschrijving** | 1. Piet kopieert een stuk tekst uit Firefox.
2. Piet plakt de tekst in de app.
3. Piet klikt verzenden [1].
4. Piet en Henk zien een nieuw bericht in de chat verschijnen met de geplakte tekst.
5. Henk kan de tekst kopiëren en plakken in een andere applicatie. |
| **Uitzondering** | 1. Network error: Foutmelding en chat wordt gestopt                                                                                                                                                                                                                 |
| **Resultaat**    | Piet heeft een bestand naar Henk verzonden                                                                                                                                                                                                                          |



# Domeinmodel

Zie SAD

# Termenlijst
| **Term**    | **Definitie**                                                |
| ----------- | ------------------------------------------------------------ |
| Online zijn | De app open hebben staan met een werkende internetverbinding |


