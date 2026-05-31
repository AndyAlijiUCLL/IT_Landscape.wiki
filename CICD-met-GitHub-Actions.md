# CI/CD met GitHub Actions
 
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
 
## Voordelen
 
- **Snelle feedback**: Je weet meteen na een push of de build werkt, zonder manueel te testen
- **Minder menselijke fouten**: Alles is geautomatiseerd, je vergeet geen stap
- **Consistente builds**: Elke build verloopt op exact dezelfde manier
- **Tijdsbesparing**: Je hoeft niet elke keer handmatig een image te bouwen en te pushen
---