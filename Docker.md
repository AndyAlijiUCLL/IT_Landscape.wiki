# Docker
 
## Inhoudsopgave
- [Inleiding](#inleiding)
- [Installatie](#installatie)
- [Basiscommando's](#basiscommandos)
- [Dockerfile](#dockerfile)
- [Docker Compose](#docker-compose)
---
 
## Inleiding
 
### Wat is Docker?
 
Docker is een platform waarmee je applicaties kan verpakken in zogenaamde **containers**. Een container bevat alles wat een applicatie nodig heeft om te draaien: de code, de dependencies, database(postgress), ... . Het grote voordeel hiervan is dat de applicatie overal op dezelfde manier werkt, ongeacht op welke machine je hem draait.
Containers is ook sneller en lichter dus heb je geen volledig bestiringssysteem nodig .
 
### Waarom Docker?
 
Vroeger had je vaak het probleem van "het werkt op mijn machine, maar niet op de server". Docker lost dit op door de omgeving mee te verpakken in de container. Je kan een container op jouw laptop bouwen en exact dezelfde container deployen op een server.
 
### Historische context
 
Docker werd gelanceerd in 2013 door Solomon Hykes. Het was oorspronkelijk een intern project bij dotCloud. Sindsdien is het uitgegroeid tot één van de meest gebruikte tools in de softwareontwikkeling, vooral in combinatie met microservices en DevOps.
 
### Huidige toepassingen
 
Vandaag de dag wordt Docker gebruikt in bijna elke professionele softwareomgeving. Denk aan het hosten van webapplicaties, het opzetten van databases, het automatiseren van builds en het uitrollen van applicaties via CI/CD pipelines.
 


## Installatie
 
### Stap 1: Docker Desktop downloaden
 
Ga naar [https://www.docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop) en download de versie voor jouw besturingssysteem in mijn geval zal het Windows zijn.

### Stap 2: Installer uitvoeren
 
Voer de gedownloade installer uit en volg de stappen in de installatiewizard.
Daarna zal je pc automatische je vragen om te opstarten. 

<img width="2005" height="700" alt="Capture d&#39;écran 2026-05-26 004328" src="https://github.com/user-attachments/assets/214b1e23-f1e7-4c29-8c73-69d62b908fce" />

 
### Stap 3: Docker Desktop opstarten
 
Na de installatie start je Docker Desktop op. Je ziet een icoontje verschijnen in de taakbalk. 
 
