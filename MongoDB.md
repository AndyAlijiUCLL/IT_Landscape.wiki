
## Inhoudsopgave
- [Inleiding](#inleiding)
- [Installatie](#installatie)
- [Docker commando's voor beheer](#docker-commandos-voor-beheer)
- [Beheerssoftware — Mongo Express](#beheerssoftware)
- [Beheer](#beheer)
---
 
<img width="225" height="225" alt="image" src="https://github.com/user-attachments/assets/26e7a763-3dd1-4ea2-9f86-a23013e1d551" /> 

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
 
### Stap 1: Map aanmaken en docker-compose.yml aanmaken
 
Maak een nieuwe map aan `mongodb-docker` en maak daarin een `docker-compose.yml` aan:
 
```
services:
  mongodb:
    image: mongodb/mongodb-community-server:8.0-ubi8
    container_name: mongodb
    ports:
      - "27017:27017"
    environment:
      - MONGO_INITDB_ROOT_USERNAME=user
      - MONGO_INITDB_ROOT_PASSWORD=pass
    volumes:
      - ./data:/data/db

  mongo-express:
    image: mongo-express:latest
    container_name: mongo-express
    ports:
      - "8081:8081"
    environment:
      ME_CONFIG_MONGODB_ADMINUSERNAME: user
      ME_CONFIG_MONGODB_ADMINPASSWORD: pass
      ME_CONFIG_MONGODB_URL: mongodb://user:pass@mongodb:27017/
      ME_CONFIG_BASICAUTH: "false"
    depends_on:
      - mongodb
    restart: always
```
 
### Stap 2: Map structuur
 
De map ziet er zo uit na het aanmaken van de `data` map en het `docker-compose.yml` bestand:
 
 
<img width="609" height="106" alt="Screenshot 2026-05-31 024622" src="https://github.com/user-attachments/assets/1e2562c8-3195-46f1-86a2-49a86cfd9083" />

### Stap 3: Containers opstarten
 
```
docker compose up -d
docker ps
```

  
<img width="1702" height="224" alt="Screenshot 2026-05-31 191436" src="https://github.com/user-attachments/assets/948629e6-a589-435f-bf28-ee9770c23164"/>


Hier zien we dat beide containers succesvol opgestart zijn:
- `mongodb` draait op poort `27017`
- `mongo-express` draait op poort `8081`
Je kan ook in Docker Desktop zien dat beide containers actief zijn:
 
 
<img width="1146" height="146" alt="Screenshot 2026-05-31 185913" src="https://github.com/user-attachments/assets/faf52b27-62d5-4c58-ae1a-fe4ac23eca30"/>


### Stap 4: Verbinding testen via mongosh
 
```
docker exec -it mongodb mongosh mongodb://user:pass@localhost:27017
```
 
<img width="1322" height="379" alt="Screenshot 2026-05-31 191417" src="https://github.com/user-attachments/assets/dc45cdb9-503f-40fc-b2fd-5d98ddcf3836" />

 
De warnings over `sysfsFile` en `swappiness` zijn normaal in een Docker omgeving op Windows en veroorzaken geen problemen.
 
---
 
## Docker commando's voor beheer
 
### Container starten en stoppen
 
```bash
docker stop mongodb           # stop de container
docker start mongodb          # start de container opnieuw
docker restart mongodb        # herstart de container
```
 
### Logs bekijken
 
```
docker logs mongodb
docker logs -f mongodb        # volg de logs live
```
 
### In de container gaan
 
```
docker exec -it mongodb bash
```
 
### MongoDB shell openen en data beheren
 
```
docker exec -it mongodb mongosh mongodb://user:pass@localhost:27017
```
 
Eens in de shell kan je deze commando's uitvoeren:
 
```
show dbs                      // toon alle databases
use mijndb                    // wissel naar een database
db.users.insertOne({ naam: "Andy", leeftijd: 21, opleiding: "IT" })
db.users.find()               // toon alle documenten
```

<img width="275" height="137" alt="Screenshot 2026-05-31 193708" src="https://github.com/user-attachments/assets/360fa416-c751-47b9-914b-7c574e858802" />

---


<img width="793" height="301" alt="Screenshot 2026-05-31 193736" src="https://github.com/user-attachments/assets/7c8d984a-92ee-4987-8e87-f54094357a8b" />


Na het aanmaken van `mijndb` verschijnt die ook in de lijst bij `show dbs`.

 
<img width="258" height="112" alt="Screenshot 2026-05-31 191403" src="https://github.com/user-attachments/assets/2734746a-0fd2-4a62-a3ee-3add3fbfc863" />


---
 
## Beheerssoftware — Mongo Express
 
### Wat is Mongo Express?
 
Mongo Express is een webinterface waarmee je MongoDB visueel kan beheren. Je kan er databases, collections en documenten in aanmaken, bekijken, bewerken en verwijderen — allemaal via de browser zonder commando's te typen. Het draait als een aparte Docker container en staat al in onze `docker-compose.yml`.
 
### Mongo Express openen
 
Open je browser en ga naar [http://localhost:8081](http://localhost:8081)
 
 
<img width="1915" height="1014" alt="Screenshot 2026-05-31 190847" src="https://github.com/user-attachments/assets/4f505870-7b9e-4212-b646-92a329ac5dd7" />

Hier zie je een overzicht van alle databases (`admin`, `config`, `local`, `mijndb` die we net aangemaakt hebben) en de serverstatus van MongoDB versie 8.0.23.
 
### Database aanmaken
 
Typ een naam in het veld **"Database Name"** en klik op **"+ Create Database"**.

<img width="1541" height="603" alt="image" src="https://github.com/user-attachments/assets/d5f520b1-c691-4fc5-b5d4-2751fc3857f5" />
<img width="1548" height="701" alt="image" src="https://github.com/user-attachments/assets/07ebc73c-1c3c-4bd4-b861-d607ea02b3ef" />

 
### Collection en documenten beheren
 
Klik op een database om erin te gaan. Van daaruit kan je collections aanmaken en documenten toevoegen, bewerken of verwijderen.
 
<img width="761" height="659" alt="image" src="https://github.com/user-attachments/assets/2be24cf8-f8b9-4181-bd8b-4682264b1669" />

---

## Bronnen

https://www.mongodb.com/resources/products/compatibilities/docker

https://stackoverflow.com/questions/68083050/problem-with-connecting-mongo-express-service-in-docker