# Wiki Frontend

**Framework** : React + TS

## Dépendances

- Fetch : Gestion des appels API
- Material UI: Librairie de web components
- ReactIcons : librairie d'icones
- Tailwind : Gestion du style
- React Query (TanStack) : Package qui fournit des crochets pour récupérer, mettre en cache et synchroniser des données asynchrones et distantes dans React
- Zod + React HookForm : Validation données côté client

## Architecture

```md
📦 capuche-opale-frontend
├── 📂 public
│   ├── 📄 index.html
│   ├── 📄 manifest.json
│   ├── 📄 favicon.ico
│   └── 📄 robots.txt
│
├── 📂 src
│   ├── 📂 components
│   │   ├── 📂 forms
│   │   │   ├── 📄 CreateAdventurerForm.tsx
│   │   │   └── 📄 AddRequestForm.tsx
│   │   ├── 📂 ui
│   │   │   ├── 📄 AdventurerCard.tsx
│   │   │   ├── 📄 Button.tsx
│   │   │   └── 📄 Input.tsx
│   │   └── 📂 layout
│   │       ├── 📄 Navbar.tsx
│   │       ├── 📄 Footer.tsx
│   │       └── 📄 Sidebar.tsx
│   │
│   ├── 📂 hooks
│   │   ├── 📄 useAuth.ts
│   │   ├── 📄 useFetch.ts
│   │   └── 📄 useTheme.ts
│   │
│   ├── 📂 context
│   │   ├── 📄 AuthContext.tsx
│   │   ├── 📄 ThemeContext.tsx
│   │   └── 📄 GuildContext.tsx
│   │
│   ├── 📂 services
│   │   ├── 📄 api.ts
│   │   ├── 📄 authService.ts
│   │   ├── 📄 guildService.ts
│   │   └── 📄 questService.ts
│   │
│   ├── 📂 utils
│   │   ├── 📄 helpers.ts
│   │   ├── 📄 constants.ts
│   │   ├── 📄 validation.ts
│   │   └── 📄 format.ts
│   │
│   ├── 📂 assets
│   │   ├── 📂 images
│   │   ├── 📂 icons
│   │   └── 📂 styles
│   │       ├── 📄 tailwind.css
│   │       ├── 📄 globals.css
│   │       └── 📄 typography.css
│   │
│   ├── 📂 pages
│   │   ├── 📄 Home.tsx
│   │   ├── 📄 Dashboard.tsx
│   │   ├── 📄 Profile.tsx
│   │   └── 📄 NotFound.tsx
│   │
│   ├── 📄 App.tsx
│   ├── 📄 index.tsx
│   ├── 📄 main.tsx
│   ├── 📄 routes.tsx
│   ├── 📄 vite-env.d.ts
│   ├── 📄 tailwind.config.js
│   └── 📄 postcss.config.js
│
├── 📄 .gitignore
├── 📄 package.json
├── 📄 tsconfig.json
├── 📄 vite.config.ts
├── 📄 README.md
└── 📄 yarn.lock / package-lock.json
```


## Dictonnaire 

Aventurier = Adventurer
- id
- nom = name 
- spécialité = archetype
- expérience = experience
- taux journalié = daily_rate 

Requête = request 
- titre = title
- commentaire = comment 
- prime = bonus
- date d'échéance = due date 
- commanditaire = bounty
````
| Français         | Anglais     |
|-----------------|------------|
| Aventurier      | Adventurer |
| id             | id         |
| nom           | name       |
| spécialité     | archetype  |
| expérience     | experience |
| taux journalier | daily_rate |
| Requête        | request    |
| titre         | title      |
| commentaire    | comment    |
| prime         | bonus      |
| date d'échéance | due date   |
| commanditaire | bounty     |
```

