# Wiki Frontend

![capotopale](https://github.com/user-attachments/assets/c93bab06-748e-4347-bc6f-ead35d6db8de)

**Framework** : React + TS

## Dépendances

- Fetch : Gestion des appels API
- ShadCN : Librairie de web components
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
│   │   ├── 📂 ui
│   │   │   ├── 📄 AdventurerCard.tsx
│   │   │   ├── 📄 Button.tsx
│   │   │   └── 📄 Input.tsx
│   │   ├── 📂 layout
│   │   │   ├── 📄 Navbar.tsx
│   │   │   ├── 📄 Footer.tsx
│   │   │   └── 📄 Sidebar.tsx
│   │   └── 📂 pages
│   │       ├── 📄 Home.tsx
│   │       ├── 📄 Dashboard.tsx
│   │       ├── 📄 Profile.tsx
│   │       └── 📄 NotFound.tsx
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

