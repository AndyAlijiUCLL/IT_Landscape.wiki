
## Inhoudsopgave
- [Inleiding tot mijn gekozen CMS](#inleiding)
- [Opstart-instructies via Docker](#opstart-instructies)
- [CV-pagina](#mijn-cv-pagina)
---
 
## Inleiding

### Welk CMS heb ik gekozen?
 
Ik heb gekozen voor **Drupal**. Drupal is een krachtig en flexibel open-source CMS dat veel gebruikt wordt voor complexere websites. In vergelijking met WordPress geeft Drupal je meer controle over de structuur van je content via het systeem van content types en modules.

   <img width="492" height="376" alt="image" src="https://github.com/user-attachments/assets/da22934e-50be-4f48-a643-ec9eb1b3eafa" />


### Wat is een CMS?
 
Een CMS (Content Management System) is een systeem waarmee je een website kan beheren zonder dat je telkens zelf code moet schrijven. Je beheert de inhoud via een dashboard en het CMS zorgt voor de rest.

### Belangrijkste concepten van Drupal

- **Content types**: Drupal werkt met content types zoals *Basic page* en *Article*. Je kan ook eigen content types aanmaken met eigen velden.
- **Modules**: Vergelijkbaar met plugins in WordPress. Ze voegen extra functionaliteit toe. Drupal heeft een grote bibliotheek aan gratis modules op [drupal.org](https://www.drupal.org/project/project_module).
- **Thema's**: Bepalen het uiterlijk van de website. Je installeert een thema via de beheerinterface.

### Bekende websites die Drupal gebruiken
 
- NASA
- De Europese Commissie
- Warner Music Group
- University of Oxford
---

### Vereisten
 
- Docker Desktop geïnstalleerd en actief (zie [Docker](Docker))

# Opstart-instructies

1 - **Docker Desktop installeren** 

Zorg dat **Docker Desktop** geïnstalleerd is op je computer. Je kan het downloaden via https://www.docker.com/products/docker-desktop

2 - **Open een Terminal**

Command Prompt of Powershell

3 - **Download en start Drupal**

Voer dit commando uit in je **terminal**:

`
docker run --name cv-drupal -p 8080:80 -d drupal
`

<img width="1032" height="603" alt="Screenshot 2026-05-31 143857" src="https://github.com/user-attachments/assets/9ecbf78c-413a-4be2-8ac6-0256f61465cc" />

4 - **Open Drupal in je browser**

Ga naar http://localhost:8080/ in je browser. Je ziet nu de Drupal installatiewizard

<img width="1000" height="500" alt="Screenshot 2026-05-31 143829" src="https://github.com/user-attachments/assets/a313fe9b-7040-453b-8c5c-faf622d62666"/>

5 - **Kies een taal**

Selecteer je gewenste taal en klik op **"Save and continue"**

<img width="900" height="400" alt="Screenshot 2026-05-31 143937" src="https://github.com/user-attachments/assets/507f3eda-f3b6-4b34-ae6d-e6d52c5d72ea" />

6 - **Kies een installatieprofiel**

Kies **"Standard"** en klik op **"Save and continue"**.

<img width="1000" height="700" alt="Screenshot 2026-05-31 143937" src="https://github.com/user-attachments/assets/403bc503-5a1b-45c7-a669-f8dede6f4a78"/>

7 - **Kies een Database**

Hier gaan we SQLite gebruiken, hier heb je geen extra container nodig, dit is de eenvoudigste optie voor lokaal werken.

<img width="1169" height="728" alt="Screenshot 2026-05-31 143950" src="https://github.com/user-attachments/assets/28e20d57-f675-4152-9880-dfacd7541ea8"/>

8 - **Installatie afronden**

Drupal installeert zich automatisch. Daarna vul je in:

* **Sitenaam** - de naam van je website
* **Gebruikersnaam** - je beheerdersaccount
* **Wachtwoord** - kies een wachtwoord

<img width="581" height="706" alt="Screenshot 2026-05-31 144323" src="https://github.com/user-attachments/assets/13a1ecdd-2113-4e22-8b78-06faf644daca" />




Klik op **"Save and continue"** en je Drupal website is klaar!

<img width="1752" height="960" alt="Screenshot 2026-05-31 144400" src="https://github.com/user-attachments/assets/5170b143-30c8-4cb8-97ac-be340315df10" />

***


## Mijn CV-pagina

## Stappenplan


1 - **Ga naar Content**

Klik in het bovenste menu op **"Snelkoppeling" **en dan op **"Add content"**.

<img width="483" height="197" alt="Screenshot 2026-05-31 144539" src="https://github.com/user-attachments/assets/40065acd-350c-467a-bfaa-759a04ca1323" />

2 - **Kies een content type**

Kies **"Eenvoudige pagina"** als **content type** voor je CV pagina.

<img width="826" height="485" alt="Screenshot 2026-05-31 144610" src="https://github.com/user-attachments/assets/a7829467-9cb5-4cd3-ac5e-3dc2dce8e96a" />

3 - **Vul je CV in**

Zet de nodige informatie op in je pagina.

<img width="1158" height="650" alt="image" src="https://github.com/user-attachments/assets/422cbf09-d7f5-4c81-941e-1941e8ba0a07" />

4 - **Opslaan en pagina publiceren**

Klik onderaan op "Save" om de pagina op te slaan en vinkje op publiceren.

<img width="399" height="139" alt="image" src="https://github.com/user-attachments/assets/58899767-7eff-4505-befe-5810dc835bea" />

5 - **Eindresultaat**

Je CV pagina is nu zichtbaar op je Drupal website.

<img width="997" height="840" alt="Screenshot 2026-05-31 150151" src="https://github.com/user-attachments/assets/098ea044-d169-4ccb-a99e-43a2f4b64870" />

<img width="926" height="564" alt="Screenshot 2026-05-31 150201" src="https://github.com/user-attachments/assets/dc192b33-b453-4ef5-845a-30701306e339" />
