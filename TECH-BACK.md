# Wiki Backend

**Framework :** SpringBoot 3.4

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
├── 📄 swagger-capuches-opale.yml                               # Documentation des endpoints de L'API
```