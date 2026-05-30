# Docker
 
<img width="300" height="68" alt="docker-logo-blue" src="https://github.com/user-attachments/assets/9992f5a8-8598-4dd3-b799-4ee9dbc2cd20" />

## Inhoudsopgave
- [Inleiding](#inleiding)
- [Installatie](#installatie)
- [Basiscommando's](#basiscommandos)
- [Dockerfile](#dockerfile)
- [Docker Compose](#docker-compose)
---
## Inleiding

### Wat is Docker?

Docker is een platform waarmee je applicaties kan verpakken in zogenaamde **containers**. Een container bevat alles wat een applicatie nodig heeft om te draaien: de code, de dependencies, de configuratie, enzovoort. Het grote voordeel hiervan is dat de applicatie overal op dezelfde manier werkt, ongeacht op welke machine je hem draait.

Containers zijn ook sneller en lichter dan virtuele machines, je hebt dus geen volledig besturingssysteem nodig om ze te draaien.

> **Samengevat:** Docker zorgt ervoor dat een applicatie altijd op dezelfde manier draait, ongeacht de omgeving.

### Waarom Docker?

Vroeger had je vaak het probleem van "het werkt op mijn machine, maar niet op de server". Docker lost dit op door de omgeving mee te verpakken in de container. Je kan een container op jouw laptop bouwen en exact dezelfde container deployen op een server.

### Historische context

Docker werd gelanceerd in **2013** door Solomon Hykes. Het was oorspronkelijk een intern project bij dotCloud. Sindsdien is het uitgegroeid tot één van de meest gebruikte tools in de softwareontwikkeling, vooral in combinatie met microservices en DevOps.

### Huidige toepassingen

Vandaag de dag wordt Docker gebruikt in bijna elke professionele softwareomgeving:

- Hosten van webapplicaties
- Opzetten van databases
- Automatiseren van builds
- Uitrollen van applicaties via CI/CD pipelines

---

## Installatie

### Stap 1: Docker Desktop downloaden

Ga naar [https://www.docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop) en download de versie voor jouw besturingssysteem. In mijn geval is dat Windows.

### Stap 2: Installer uitvoeren

Voer de gedownloade installer uit en volg de stappen in de installatiewizard. Daarna zal je pc automatisch vragen om opnieuw op te starten.

<img width="2005" height="700" alt="Docker installatie" src="https://github.com/user-attachments/assets/214b1e23-f1e7-4c29-8c73-69d62b908fce" />

### Stap 3: Docker Desktop opstarten

Na de installatie start je Docker Desktop op. Je ziet een icoontje verschijnen in de taakbalk.

### Stap 4: Installatie controleren

Open een terminal en voer de volgende commando's uit om te controleren of alles correct geïnstalleerd is:

```bash
docker --version
docker run hello-world
```

<img width="900" height="500" alt="Docker versie check" src="https://github.com/user-attachments/assets/13f9e5f7-000d-487d-a857-68a471e25eee" />

Als je de melding `Hello from Docker!` ziet, werkt alles correct.

---

## Basiscommando's

### `docker run`

Met `docker run` start je een nieuwe container op basis van een image.

```bash
docker run [opties] IMAGE
```

Veelgebruikte opties:

| Optie | Beschrijving |
|-------|-------------|
| `-d` | Draai de container op de achtergrond (detached) |
| `-p 8080:80` | Koppel poort 8080 van de host aan poort 80 van de container |
| `--name mijn-container` | Geef de container een naam |
| `-it` | Start de container in interactieve modus |
| `--rm` | Verwijder de container automatisch als hij stopt |

**Voorbeeld met een eigen naam:**
```bash
docker run -d -p 8080:80 --name mijn-nginx nginx
```

**Voorbeeld uit de tutorial. Docker geeft zelf een willekeurige naam:**
```bash
docker run -d -p 80:80 docker/getting-started
```

---

### `docker ps`

Toont alle actieve containers. Met de `-a` vlag zie je ook gestopte containers.

```bash
docker ps        # actieve containers
docker ps -a     # alle containers inclusief gestopte
```

<img width="1500" height="400" alt="docker ps voorbeeld" src="https://github.com/user-attachments/assets/75dc1c40-fd88-480d-8119-82890fbcac6d"/>

In de screenshot hierboven zie je:
1. Een nieuwe container aanmaken op basis van een image
2. Alle actieve containers tonen en er zijn er op dat moment 2
3. Alle containers tonen inclusief gestopte, met extra info zoals container ID, status en poorten

---

### `docker stop` en `docker start`

Stop of herstart een container op basis van naam of ID.

```bash
docker stop mijn-container
docker start mijn-container
```

Uit de tutorial, met de willekeurige naam die Docker gegenereerd had:
```bash
docker stop charming_brattain
docker start charming_brattain
```

Je kan dit ook doen via Docker Desktop door op de play- of stopknop te klikken.

<img width="1578" height="107" alt="Docker Desktop stop start" src="https://github.com/user-attachments/assets/12e5fee8-f3ce-41ef-8f2d-a7db44a96d35" />

---

### `docker rm`

Verwijder een gestopte container. Met `-f` forceer je de verwijdering ook als hij nog actief is.

```bash
docker rm mijn-container
docker rm -f mijn-container
```

Uit de tutorial:
```bash
docker rm charming_brattain
docker rm -f charming_brattain
```

---

### `docker images`

Toont alle lokaal opgeslagen images met hun tag, image ID, aanmaakdatum en grootte.

```bash
docker images
```

<img width="1401" height="567" alt="docker images" src="https://github.com/user-attachments/assets/3ce2b410-cbba-48b6-b925-cfb7cd997d5f" />

---

### `docker pull`

Download een image van Docker Hub zonder meteen een container te starten.

```bash
docker pull ubuntu:22.04
docker pull nginx
```
<img width="1142" height="180" alt="Screenshot 2026-05-30 143804" src="https://github.com/user-attachments/assets/259bb2d8-7a85-40db-8685-d499b91f2c49" />

Hier kunnen we zien dat we de image van Docker Hub pullen.

<img width="1065" height="167" alt="image" src="https://github.com/user-attachments/assets/83c36fa9-8d79-4e13-a0ab-dae281f10363" />

Hier hetzelfde maar de image bestond al dus hebben we de latest gepulled. 

---

### `docker rmi`

Verwijder een lokaal opgeslagen image. Dit werkt alleen als er geen container meer is die de image gebruikt.

```bash
docker rmi nginx
docker rmi -f nginx    # forceer verwijdering
```
<img width="1830" height="124" alt="image" src="https://github.com/user-attachments/assets/f164e263-7e0f-4357-9030-c20d15948e11" />

---

### `docker logs`

Bekijk de output (logs) van een container. Handig om te debuggen als iets niet werkt.

```bash
docker logs mijn-container
docker logs -f mijn-container    # volg de logs live
```

---

### `docker build`

Bouw een image op basis van een Dockerfile. De `.` aan het einde verwijst naar de huidige map waar de Dockerfile staat.

```bash
docker build -t mijn-app .
docker build -t mijn-app:1.0 .    # met versietag
```

---

### `docker tag`

Geef een bestaande image een nieuwe naam of tag. Dit werd in de tutorial gebruikt om de image klaar te maken voor Docker Hub.

```bash
docker tag mijn-app gebruikersnaam/mijn-app
```

---

### `docker push`

Push een image naar Docker Hub zodat anderen hem kunnen downloaden. In de tutorial werd dit gebruikt bij *Sharing our App*.

```bash
docker push gebruikersnaam/mijn-app
```

---

### `docker volume`

Volumes worden gebruikt om data buiten de container op te slaan, zodat die bewaard blijft als de container verwijderd wordt. Dit werd in de tutorial besproken bij *Persisting our DB*.

```bash
docker volume create mijn-volume        # maak een volume aan
docker volume ls                        # toon alle volumes
docker volume inspect mijn-volume       # details bekijken
docker volume rm mijn-volume            # verwijder een volume
```

Een volume koppelen bij `docker run`:
```bash
docker run -d -v mijn-volume:/etc/todos getting-started
```

---

### `docker network`

Containers in hetzelfde netwerk kunnen met elkaar communiceren via hun naam. Dit werd in de tutorial gebruikt bij *Multi-Container Apps*.

```bash
docker network create mijn-netwerk           # maak een netwerk aan
docker network ls                            # toon alle netwerken
docker network inspect mijn-netwerk          # details bekijken
```

Een container aan een netwerk koppelen:
```bash
docker run -d --network mijn-netwerk --name mysql mysql:8.0
```

---

## Dockerfile

### Wat is een Dockerfile?

Een Dockerfile is een tekstbestand met instructies om een Docker image te bouwen. Je beschrijft er stap voor stap in hoe de image eruit moet zien: welke basisimage je gebruikt, welke bestanden erin moeten, welke commando's er uitgevoerd worden en hoe de container opstart.

Elke instructie in het bestand voegt een laag toe aan de image.

### Voorbeeld

Dit is een Dockerfile voor een eenvoudige Node.js applicatie:

```dockerfile
# Gebruik een officiële Node.js image als basis
FROM node:18-alpine

# Stel de werkdirectory in de container in
WORKDIR /app

# Kopieer package.json naar de werkdirectory
COPY package.json .

# Installeer de dependencies
RUN npm install

# Kopieer de rest van de broncode
COPY . .

# De applicatie luistert op poort 3000
EXPOSE 3000

# Startcommando wanneer de container opstart
CMD ["node", "src/index.js"]
```

### Uitleg per instructie

| Instructie | Uitleg |
|------------|--------|
| `FROM` | Bepaalt de basisimage waarop je verder bouwt. Hier gebruiken we een lichte Node.js image. |
| `WORKDIR` | Stelt de werkdirectory in voor alle volgende stappen. Als de map niet bestaat, wordt hij aangemaakt. |
| `COPY` | Kopieert bestanden van jouw machine naar de container. |
| `RUN` | Voert een commando uit tijdens het bouwen van de image, zoals het installeren van packages. |
| `EXPOSE` | Geeft aan op welke poort de applicatie luistert. Dit is puur documentatie, het opent de poort niet zelf. |
| `CMD` | Het commando dat uitgevoerd wordt wanneer de container opstart. Er mag maar één `CMD` zijn per Dockerfile. |

> `RUN` wordt uitgevoerd tijdens het **bouwen** van de image. `CMD` wordt uitgevoerd wanneer de **container start**.

---

## Docker Compose

### Wat is Docker Compose?

Docker Compose is een tool waarmee je meerdere containers tegelijk kan beheren via één configuratiebestand: `docker-compose.yml`. In plaats van elke container apart op te starten met lange `docker run` commando's, beschrijf je alles in dat ene bestand en start je alles met één commando.

Dit is vooral handig wanneer je applicatie uit meerdere onderdelen bestaat, zoals een webapplicatie én een database. In de tutorial werd dit gebruikt bij *Multi-Container Apps* en *Using Docker Compose*.

### Voorbeeld

Dit voorbeeld zet een Node.js applicatie op samen met een MySQL database:

```yaml
version: '3.8'

services:
  app:
    image: node:18-alpine
    working_dir: /app
    ports:
      - "3000:3000"
    volumes:
      - ./:/app
    command: sh -c "yarn install && yarn run dev"
    depends_on:
      - mysql

  mysql:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: geheim123
      MYSQL_DATABASE: mijndb
      MYSQL_USER: gebruiker
      MYSQL_PASSWORD: wachtwoord
    volumes:
      - mysql-data:/var/lib/mysql

volumes:
  mysql-data:
```

### Uitleg van het bestand

| Onderdeel | Uitleg |
|-----------|--------|
| `services` | Hier definieer je alle containers die opgestart worden. |
| `app` | De Node.js applicatie, bereikbaar op poort 3000. |
| `working_dir` | De werkdirectory binnen de container. |
| `ports` | Koppelt een poort van de host aan een poort van de container. |
| `volumes` | Koppelt een lokale map of een named volume aan de container. |
| `command` | Het commando dat uitgevoerd wordt wanneer de container opstart. |
| `depends_on` | Zorgt ervoor dat MySQL eerst opstart voor de app. |
| `mysql` | Een MySQL database container met omgevingsvariabelen voor de configuratie. |
| `environment` | Omgevingsvariabelen die doorgegeven worden aan de container. |

### Basiscommando's

```bash
docker compose up           # Start alle services
docker compose up -d        # Start op de achtergrond
docker compose down         # Stop en verwijder alle containers
docker compose logs         # Bekijk de logs van alle services
docker compose ps           # Status van alle services
```