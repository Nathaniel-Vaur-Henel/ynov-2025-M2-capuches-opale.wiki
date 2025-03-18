# Wiki Backend

**Framework :** SpringBoot 3.4

## Documentation API et génération OpenAPI

- [Swagger](http://localhost:8080/swagger-ui/index.html)

Afin de concevoir une documentation sur l'API, nous utilisons OpenAPI. Cela permet de rédiger et de proposer aux consommateurs de l'API un contrat d'interface qui liste les endpoints disponibles, les requêtes et les réponses attendues, etc... 

Le CI permet également de générer du code pour simplifier et accélérer l'implémentation des différents endpoints. Cela concerne la configuration autour des endpoints ou l'implémentation des DTOs par exemple.

Règles sur l'intégrité des données:
  -Request:
     1.  Titre: min 10 | max 30
     2.  Description : min 100
     3.  Bounty : > 0
     4.  status : required
     5.  Due date : > aujourd'hui + temps de mission
     6.  Temps de mission : > 0 (en jours)

  -Adventurer:
    Name : min 5 | max 100
    Archetype : required
    Experience : > 1
    InitialDailyRate : > 1 --> warning si la valeur est trop haute

  -Implémentation de la logique métier:
    Il faut ajouter les contraintes des données dans le contrat d'interface (openapi)
    Renommer AdventurerDTO en AdventurerResponseDTO

  -Gestion de la persistance:
    Vérifier la cohérence avec les champs en base

  -Tests et Documentation:
    Documenter l’API (schémas, exemples de requêtes/réponses) pour faciliter l’intégration côté front.

## Architecture
```md 
back/
│
├── 📁 src/
│   ├── 📁 main/
│   │   ├── 📁 java/
│   │   │   └── 📁 com/
│   │   │       └── 📁 ynov.capuches/
│   │   │           └── 📁 opales/
│   │   │               ├── 📄 Application.java  # Point d’entrée de l’application
│   │   │               │
│   │   │               ├── 📁 config/                         
│   │   │               │   └── **A VENIR**
│   │   │               │
│   │   │               ├── 📁 controllers/                     # Contrôleurs REST
│   │   │               │   └── **A VENIR**
│   │   │               │
│   │   │               ├── 📁 services/                        # Logique métier
│   │   │               │   └── **A VENIR**
│   │   │               │
│   │   │               ├── 📁 repositories/                     # Accès aux données (DAO)
│   │   │               │   └── **A VENIR**
│   │   │               │
│   │   │               ├── 📁 entities/                          # Modèles de données (Entities)
│   │   │                   └── **A VENIR**
│   │   │             
│   │   │
│   │   ├── 📁 resources/
│   │   │   ├── 📄 application.properties                      # Configuration de l’application
|   |   |   ├── 📄 swagger-capuches-opale.yml                  # Documentation des endpoints de L'API
│   │
│   ├── 📁 test/                                                # Tests unitaires et d’intégration
│   │   └── 📁 java/
│   │       └── 📁 com/
│   │           └── 📁 ynov.capuches/
│   │               └── 📁 opales/
│   │                   └── 📄 ApplicationTests.java
│
├── 📄 pom.xml                                                  # Fichier de configuration Maven
├── 📄 README.md                                                # Documentation du projet backend
```