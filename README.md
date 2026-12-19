# Crowdfunding App

**Auteur :** Chawki Eljaddi

Plateforme web de **financement participatif**. Les visiteurs peuvent découvrir des campagnes, les porteurs de projets peuvent en créer, et un administrateur peut gérer les utilisateurs et les campagnes.

Le dépôt contient le **frontend** (React + Vite) et la chaîne **DevOps** associée : Docker, GitHub Actions, analyse de qualité (SonarQube / SonarCloud), Kubernetes et Argo CD.

- Dépôt : [https://github.com/CHAWKI444/crowndfunding-app](https://github.com/CHAWKI444/crowndfunding-app)
- Rapport détaillé : [RAPPORT.md](./RAPPORT.md)

## Fonctionnalités

- Accueil avec campagnes mises en avant
- Liste des campagnes avec recherche, filtre par catégorie et tri
- Détail d’une campagne et simulation de contribution
- Inscription et connexion (données stockées dans le navigateur)
- Création de campagne (réservée aux utilisateurs connectés)
- Panneau d’administration (rôle `Administrateur`)
- Pages À propos, FAQ et Contact

L’application est une **démonstration frontend** : il n’y a pas de backend ni de base de données serveur. Les campagnes viennent de `src/data/campaignsData.ts`. Les comptes et la session sont gérés dans `localStorage`.

## Prérequis

- Node.js 18 ou plus
- npm
- Docker (optionnel, pour l’image de production)
- Docker Compose (optionnel, pour SonarQube local)

## Installation et lancement

```bash
npm install
npm run dev
```

L’application est servie sur [http://localhost:8080](http://localhost:8080).

### Autres commandes

| Commande | Description |
| --- | --- |
| `npm run dev` | Serveur de développement Vite |
| `npm run build` | Build de production dans `dist/` |
| `npm run preview` | Prévisualisation du build |
| `npm run lint` | Analyse ESLint |

## Comptes de démonstration

| Rôle | Email | Mot de passe |
| --- | --- | --- |
| Utilisateur | `user@example.com` | `password` |
| Administrateur | `admin@example.com` | `admin123` |

Ces identifiants sont uniquement destinés à la démo locale.

## Routes principales

| Route | Page |
| --- | --- |
| `/` | Accueil |
| `/campaigns` | Liste des campagnes |
| `/campaigns/:slug` | Détail d’une campagne |
| `/create` | Créer une campagne (connecté) |
| `/signin` | Connexion |
| `/signup` | Inscription |
| `/admin` | Administration |
| `/about` | À propos |
| `/faq` | FAQ |
| `/contact` | Contact |

## Structure du projet

```text
.
├── src/                  # Code source React
│   ├── components/       # Composants UI et métier
│   ├── contexts/         # Authentification
│   ├── data/             # Données de démonstration
│   ├── pages/            # Pages de l’application
│   └── App.tsx           # Routage
├── public/               # Fichiers statiques
├── kebernet/             # Manifestes Kubernetes
├── argocd/               # Application Argo CD
├── .github/workflows/    # Pipeline CI/CD
├── Dockerfile            # Image Docker multi-étapes
├── sonar-docker-compose.yml
├── sonar-project.properties
└── package.json
```

## Docker

```bash
docker build -t crowdfunding-app .
docker run -p 8080:80 crowdfunding-app
```

L’image est construite en deux étapes : build Node.js, puis service des fichiers statiques avec Nginx.

## Qualité de code (SonarQube local)

```bash
docker compose -f sonar-docker-compose.yml up -d
```

SonarQube est exposé sur le port `9000`. Un tunnel ngrok peut être configuré via `ngrok.yml` (jeton à fournir localement, sans le committer).

## Déploiement Kubernetes / Argo CD

- Manifestes : `kebernet/deployment.yaml` et `kebernet/service.yaml`
- Application Argo CD : `argocd/argocd/applications/argocd-application.yml`

Argo CD synchronise le dossier `kebernet` de la branche `main` vers le cluster.

## Stack technique

- **Frontend :** React 18, TypeScript, Vite, React Router, Tailwind CSS, shadcn/ui (Radix UI)
- **Qualité :** ESLint, SonarCloud / SonarQube
- **Conteneurs :** Docker, Nginx
- **CI/CD :** GitHub Actions, Docker Hub
- **Orchestration :** Kubernetes, Argo CD

## Licence

Projet de Chawki Eljaddi — démonstration DevOps.
