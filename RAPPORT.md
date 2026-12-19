# Rapport — Crowdfunding App

**Auteur :** Chawki Eljaddi  
**Dépôt :** [CHAWKI444/crowndfunding-app](https://github.com/CHAWKI444/crowndfunding-app)  
**Type :** application web de financement participatif + chaîne DevOps  
**Périmètre :** frontend React, conteneurisation, CI/CD, qualité de code, déploiement Kubernetes

---

## 1. Objectif du projet

Le projet vise à mettre en place une plateforme de **crowdfunding** (financement participatif) et à l’industrialiser avec des outils DevOps.

Côté métier, l’application permet de :

- présenter des campagnes de financement ;
- laisser un visiteur consulter, filtrer et soutenir un projet ;
- permettre à un utilisateur inscrit de créer une campagne ;
- donner à un administrateur un espace de gestion.

Côté technique, le dépôt illustre un cycle complet :

1. développement d’une interface web ;
2. analyse de la qualité du code ;
3. construction d’une image Docker ;
4. publication de l’image ;
5. déploiement sur Kubernetes via Argo CD.

---

## 2. Comment le projet fonctionne

### 2.1 Architecture générale

L’application est un **frontend SPA** (Single Page Application). Le navigateur charge `index.html`, puis React prend le relais. Il n’y a **pas d’API backend** dans ce dépôt.

```text
Navigateur
    │
    ▼
React (Vite)  ──►  React Router  ──►  Pages
    │                                  │
    ├── AuthContext (localStorage)     ├── données campagnes (fichier TS)
    ├── composants UI (shadcn/ui)      └── formulaires / toasts
    └── Tailwind CSS
```

En production, le build Vite (`dist/`) est copié dans une image **Nginx**, qui sert les fichiers statiques sur le port 80.

### 2.2 Démarrage de l’application

1. `src/main.tsx` monte le composant `App` dans `#root`.
2. `src/App.tsx` enveloppe l’application avec :
   - `QueryClientProvider` (TanStack Query) ;
   - `AuthProvider` (session utilisateur) ;
   - `TooltipProvider` et les systèmes de notifications (`Toaster`, `Sonner`) ;
   - `BrowserRouter` pour la navigation.
3. Chaque page utilise `Layout`, qui affiche la barre de navigation et le pied de page.

### 2.3 Navigation et pages

| Route | Rôle |
| --- | --- |
| `/` | Page d’accueil, campagnes les plus financées |
| `/campaigns` | Catalogue : recherche, catégorie, tri |
| `/campaigns/:slug` | Fiche campagne, progression, contribution simulée |
| `/create` | Formulaire de création (utilisateur connecté) |
| `/signin` / `/signup` | Connexion et inscription |
| `/admin` | Gestion des campagnes et des utilisateurs |
| `/about`, `/faq`, `/contact` | Pages d’information |
| `*` | Page 404 |

### 2.4 Données des campagnes

Les campagnes sont définies dans `src/data/campaignsData.ts`. Chaque campagne contient notamment :

- titre, slug, descriptions courte et longue ;
- catégorie (Éducation, Environnement, Santé, Technologies, Arts, Social, Entrepreneuriat) ;
- objectif financier, montant déjà collecté, nombre de contributeurs, jours restants ;
- créateur et image.

La page catalogue filtre ces données en mémoire :

- recherche dans le titre et la description ;
- filtre par catégorie ;
- tri par date, montant collecté, nombre de contributeurs ou échéance.

La page détail simule un chargement, calcule le pourcentage de progression (`raised / goal`) et affiche un toast lors d’une contribution. Aucun paiement réel n’est effectué.

### 2.5 Authentification

L’authentification est gérée par `src/contexts/AuthContext.tsx`.

- Deux comptes de démo sont fournis au premier lancement.
- Les utilisateurs sont enregistrés dans `localStorage` (`users`).
- La session courante est enregistrée dans `localStorage` (`currentUser`).
- L’inscription crée un compte avec le rôle `Utilisateur`.
- Le rôle `Administrateur` donne accès à `/admin`.

Protections en place :

- `/create` redirige vers `/signin` si l’utilisateur n’est pas connecté ;
- `/admin` affiche un formulaire de connexion, puis refuse l’accès si le rôle n’est pas administrateur.

Cette authentification est **côté client uniquement**. Elle convient à une démo, pas à un environnement de production.

### 2.6 Création de campagne

Le formulaire (`CampaignForm`) valide les champs (titre, descriptions, catégorie, objectif, image). Un message indique explicitement que la création est simulée : aucune donnée n’est persistée côté serveur.

### 2.7 Administration

Le panneau admin permet de :

- lister et supprimer des campagnes (état local de la page) ;
- ajouter, modifier et supprimer des utilisateurs dans `localStorage`.

### 2.8 Parcours utilisateur typique

```text
Visiteur
  → consulte l’accueil et les campagnes
  → ouvre une fiche et simule une contribution

Utilisateur
  → s’inscrit ou se connecte
  → crée une campagne (simulation)

Administrateur
  → se connecte avec un compte admin
  → gère utilisateurs et campagnes
```

---

## 3. Outils du projet

### 3.1 Développement frontend

| Outil | Rôle dans le projet |
| --- | --- |
| **React 18** | Bibliothèque d’interface utilisateur |
| **TypeScript** | Typage du code source |
| **Vite** | Serveur de développement et bundler (port 8080) |
| **SWC** (`@vitejs/plugin-react-swc`) | Compilation rapide de React |
| **React Router** | Navigation entre les pages |
| **Tailwind CSS** | Styles utilitaires et thème sombre |
| **shadcn/ui + Radix UI** | Composants d’interface accessibles |
| **TanStack Query** | Fournisseur de cache côté client |
| **React Hook Form + Zod** | Présents dans les dépendances pour les formulaires |
| **Lucide React** | Icônes |
| **ESLint** | Qualité et conventions du code |
| **Lovable / GPT Engineer** | Traces d’un générateur d’interface (`lovable-tagger`, scripts dans `index.html`) |

Le projet npm s’appelle `fundrise-dark-front`. L’alias `@` pointe vers `src/`.

### 3.2 Conteneurisation

| Outil | Rôle |
| --- | --- |
| **Docker** | Construction de l’image de l’application |
| **Node.js 18 Alpine** | Étape de build (`npm install` puis `npm run build`) |
| **Nginx 1.25 Alpine** | Service des fichiers statiques en production |
| **Docker Compose** | Lancement de SonarQube, PostgreSQL et ngrok |

Le `Dockerfile` est multi-étapes :

1. builder Node : installation des dépendances et build Vite ;
2. image Nginx : copie de `dist/` vers `/usr/share/nginx/html`.

### 3.3 Intégration et déploiement continus

| Outil | Rôle |
| --- | --- |
| **GitHub** | Hébergement du code (`CHAWKI444/crowndfunding-app`) |
| **GitHub Actions** | Pipeline défini dans `.github/workflows/ci.yml` |
| **Docker Hub** | Publication de l’image (`chawkieljaddi/crownfunding-app`) |
| **Docker Buildx / QEMU** | Build d’image dans le workflow |

Déclencheurs du workflow : `push` et `pull_request` sur `main`.

Étapes prévues :

1. checkout du dépôt ;
2. installation de Node.js 18 ;
3. `npm install` et `npm run build` ;
4. vérification du dossier `dist` ;
5. analyse SonarCloud ;
6. connexion à Docker Hub ;
7. build et push de l’image taguée `1.0.<run_number>` ;
8. mise à jour prévue des manifestes GitOps.

### 3.4 Qualité de code

| Outil | Rôle |
| --- | --- |
| **SonarCloud** | Analyse dans GitHub Actions (`SONAR_TOKEN`, `SONAR_HOST_URL`) |
| **SonarQube** | Instance locale via `sonar-docker-compose.yml` (port 9000) |
| **PostgreSQL 13** | Base utilisée par SonarQube |
| **ngrok** | Exposition éventuelle de SonarQube hors du réseau local |
| **sonar-project.properties** | Clé de projet Sonar (`devops`) |

### 3.5 Orchestration et GitOps

| Outil | Rôle |
| --- | --- |
| **Kubernetes** | Déploiement du frontend (`kebernet/`) |
| **Deployment** | 1 replica, limites CPU / mémoire, port 80 |
| **Service LoadBalancer** | Exposition du service `crowdfunding-service` |
| **Argo CD** | Synchronisation automatique depuis GitHub vers le cluster |
| **Docker Hub** | Image référencée dans le Deployment (`chawkieljaddi/crownfunding-app:latest`) |

L’application Argo CD :

- lit le dépôt `https://github.com/CHAWKI444/crowndfunding-app` ;
- suit la branche `main` ;
- applique le dossier `kebernet` ;
- active `prune` et `selfHeal`.

### 3.6 Schéma de la chaîne DevOps

```text
Développeur
    │  git push
    ▼
GitHub (main)
    │
    ▼
GitHub Actions
    ├── npm build
    ├── SonarCloud
    ├── Docker build & push
    └── mise à jour GitOps (prévue)
            │
            ▼
     Docker Hub / registre d’images
            │
            ▼
         Argo CD
            │  sync kebernet/
            ▼
       Kubernetes
            │
            ▼
     Service LoadBalancer :80
            │
            ▼
        Utilisateur
```

---

## 4. Organisation des fichiers

| Chemin | Contenu |
| --- | --- |
| `src/pages/` | Pages de l’application |
| `src/components/` | Navbar, Footer, cartes, formulaire, UI |
| `src/contexts/AuthContext.tsx` | Connexion, inscription, session |
| `src/data/campaignsData.ts` | Jeu de données de démonstration |
| `Dockerfile` | Image de production |
| `.github/workflows/ci.yml` | Pipeline CI/CD |
| `kebernet/` | Deployment et Service Kubernetes |
| `argocd/` | Définition de l’application Argo CD |
| `sonar-docker-compose.yml` | Stack SonarQube locale |
| `ngrok.yml` | Tunnel vers SonarQube |

---

## 5. Limites observées

Ces points décrivent l’état actuel du dépôt, utile pour la suite du projet :

1. **Pas de backend** : campagnes, contributions et création restent simulées.
2. **Authentification locale** : mots de passe stockés dans le navigateur, sans hachage ni serveur.
3. **Images Docker incohérentes** : le workflow, le Deployment et les registres ne pointent pas tous vers le même nom d’image.
4. **Workflow GitOps incomplet** : le job met à jour un fichier, mais le commit n’est pas poussé, et certains chemins ne correspondent pas à l’arborescence réelle.
5. **Configuration Sonar locale** : URL JDBC incorrecte (`poetgresql`), volumes incomplets, jeton ngrok présent dans des fichiers versionnés.
6. **Nginx** : une SPA React Router nécessite en général une règle `try_files` pour éviter les 404 au rechargement d’une route.

---

## 6. Conclusion

Le projet combine une **interface de crowdfunding** en React et une **chaîne DevOps** : build, analyse qualité, image Docker, CI GitHub Actions, Kubernetes et Argo CD.

Le fonctionnement applicatif repose sur des données statiques et le `localStorage`. Le fonctionnement opérationnel repose sur la conteneurisation Nginx et un déploiement déclaratif Kubernetes synchronisé par Argo CD.

Le README associé décrit l’installation, les commandes et la structure du dépôt.
