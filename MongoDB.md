 MongoDB
 
## Inhoudsopgave
- [Inleiding tot MongoDB](#inleiding)
- [Installatie via Docker Compose](#installatie)
- [Beheerssoftware](#beheerssoftware)
- [Beheer van MongoDB](#beheer)
---
 
## Inleiding
 
### Wat is MongoDB?
 
MongoDB is een NoSQL database die gegevens opslaat in documenten in plaats van in tabellen. Die documenten lijken sterk op JSON-objecten, wat het voor ontwikkelaars intuïtief maakt om mee te werken.
 
In tegenstelling tot een relationele database zoals MySQL hoef je bij MongoDB geen vast schema te definiëren. Je kan gewoon documenten met verschillende structuren in dezelfde collection steken.
 
### Voordelen van een NoSQL database
 
- **Flexibel schema**: Je bent niet gebonden aan vaste kolommen. Elk document kan een andere structuur hebben.
- **Schaalbaarheid**: MongoDB is gebouwd om horizontaal te schalen, wat betekent dat je makkelijk extra servers kan toevoegen wanneer de hoeveelheid data groeit.
- **Goede performantie**: Voor bepaalde types queries, zoals het ophalen van één document op basis van een ID, is MongoDB erg snel.
- **Eenvoudig te gebruiken**: De query-syntax is JSON-gebaseerd en voelt natuurlijk aan voor iedereen die al met JavaScript of een moderne API heeft gewerkt.
### Praktische toepassingen
 
MongoDB wordt veel gebruikt voor applicaties waar de datastructuur regelmatig verandert, zoals:
 
- Realtime applicaties (chats, notificaties)
- Productcatalogi in webshops
- Content management systemen
- IoT-toepassingen waarbij sensordata wordt opgeslagen
---
 
## Installatie