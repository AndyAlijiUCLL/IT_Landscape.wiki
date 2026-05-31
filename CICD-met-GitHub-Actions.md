 ## Inhoudsopgave
- [Wat is CI/CD?](#wat-is-cicd)
- [Voordelen van CI/CD](#voordelen)
- [Mijn CI/CD pipeline](#mijn-cicd-pipeline)
---
 
## Wat is CI/CD?
 
CI/CD staat voor **Continuous Integration** en **Continuous Delivery/Deployment**. Het is een manier van werken waarbij code-aanpassingen automatisch gebouwd, getest en uitgerold worden in plaats van dat je dit telkens manueel moet doen.
 
### Continuous Integration (CI)
 
Bij CI wordt elke keer dat je code pusht naar een repository automatisch een build uitgevoerd. Zo weet je meteen of jouw wijziging iets kapot gemaakt heeft.
 
### Continuous Delivery / Deployment (CD)
 
CD gaat een stap verder: na een succesvolle build wordt de applicatie automatisch klaargezet of uitgerold. In ons geval wordt er automatisch een Docker image gebouwd en gepubliceerd naar GitHub Packages.
 
---

<img width="311" height="162" alt="image" src="https://github.com/user-attachments/assets/f95e1049-e4a9-4c13-a42d-092b5149fbb6" />

 
## Voordelen
 
- **Snelle feedback**: Je weet meteen na een push of de build werkt, zonder manueel te testen
- **Minder menselijke fouten**: Alles is geautomatiseerd, je vergeet geen stap
- **Consistente builds**: Elke build verloopt op exact dezelfde manier
- **Tijdsbesparing**: Je hoeft niet elke keer handmatig een image te bouwen en te pushen
---

## Deel 1: Pipeline opzetten
 
### Stap 1: Applicatie in GitHub repository zetten
 
Ik heb gebruik gemaakt van de voorbeeldapplicatie uit de Docker tutorial. De code staat in mijn GitHub repository.
De structuur van het project ziet er zo uit:

<img width="1000" height="500" alt="Screenshot 2026-05-31 033040" src="https://github.com/user-attachments/assets/1bee29d3-cd31-4a53-ac16-e55c2fb136d0" />

### Stap 2: Dockerfile controleren
 
De applicatie heeft een Dockerfile nodig om een image te kunnen bouwen. Die ziet er zo uit:
 
```dockerfile
# Gebruik een officiële Node.js image als basis
FROM node:18-alpine
 
# Stel de werkdirectory in
WORKDIR /app
 
# Kopieer package.json
COPY package.json .
 
# Installeer dependencies
RUN yarn install --production
 
# Kopieer de rest van de code
COPY . .
 
# Startcommando
CMD ["node", "src/index.js"]
```
 ### Stap 3: GitHub Actions workflow aanmaken
 
In de repository maak ik het bestand `.github/workflows/docker-publish.yml` aan. Deze workflow wordt automatisch getriggerd bij elke push naar de `main` branch.
 
```yaml
name: Docker Image publiceren
 
on:
  push:
    branches: [ "main" ]
 
env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}
 
jobs:
  build-and-push:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
 
    steps:
      - name: Repository uitchecken
        uses: actions/checkout@v4
 
      - name: Aanmelden bij GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
 
      - name: Metadata ophalen
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
 
      - name: Docker image bouwen en pushen
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
```
 ### Stap 4: Workflow uitvoeren
 
Nadat ik het workflow-bestand gepusht had naar GitHub, startte de action automatisch op. Via het tabblad **Actions** in de repository kan je de voortgang en het resultaat bekijken.
 
<img width="1000" height="500" alt="Screenshot 2026-05-31 032923" src="https://github.com/user-attachments/assets/47a8607f-3a4e-41c6-8c79-2d4569cd674d" />

<img width="1000" height="500" alt="Screenshot 2026-05-31 032916" src="https://github.com/user-attachments/assets/01df3e3f-b2f6-4270-abd3-4728235d1e69" />

### Stap 5: Gepubliceerde image bekijken
 
Na een succesvolle run is de Docker image zichtbaar onder **Packages** op mijn GitHub profiel.
<img width="1607" height="844" alt="Screenshot 2026-05-31 033601" src="https://github.com/user-attachments/assets/39b9a106-cd90-42c6-ba43-ec9202a9fc62" />

## Deel 2: Pipeline testen
 
Om te bevestigen dat de pipeline correct triggert bij elke aanpassing, heb ik een kleine wijziging gedaan in de repository en die gepusht.
### Stap 1: Bestand aanpassen
 
Ik heb een kleine aanpassing gedaan in de `README.md` en die gepusht:
 
```bash
git add .
git commit -m "test: pipeline triggeren"
git push

```

<img width="1000" height="500" alt="Screenshot 2026-05-31 034616" src="https://github.com/user-attachments/assets/835d0a70-25b2-4830-b095-3b5ec3529518" />

### Stap 2: Nieuwe workflow run controleren
 
In de **Actions** tab zag ik onmiddellijk een nieuwe workflow run starten.

<img width="1000" height="500" alt="Screenshot 2026-05-31 034212" src="https://github.com/user-attachments/assets/40c7818a-6b64-4887-bd52-10c05c5cb413" />
 

### Stap 3: Nieuw package controleren
 
Na afloop verscheen er een nieuw package in GitHub Packages.