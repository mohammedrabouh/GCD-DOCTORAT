# DOCTORIA — Plateforme de Gestion du Cycle Doctoral

DOCTORIA est une application web destinée à accompagner les différentes étapes du cycle doctoral : consultation des sujets, candidatures, suivi des dossiers, avis des encadrants, décisions des structures et administration de la plateforme.

L'application distingue quatre profils authentifiés, avec des espaces et des droits adaptés à leurs responsabilités.

## Profils et fonctionnalités

### 1. Candidat au doctorat — `CANDIDAT`
- Créer un compte candidat et accéder à son espace personnel.
- Consulter le catalogue public des sujets de thèse et les campagnes doctorales.
- Préparer, enregistrer en brouillon et soumettre une candidature.
- Joindre et consulter les pièces justificatives.
- Suivre le statut du dossier et les notifications.
- Répondre aux demandes de correction.
- Déposer les documents nécessaires à l'inscription après admission.
- Soumettre une demande de réinscription lorsque les conditions sont remplies.
- Consulter et mettre à jour son profil.

### 2. Directeur de thèse — `DIRECTEUR_THESE`
- Proposer et gérer des sujets de thèse.
- Consulter les candidatures qui lui sont affectées.
- Examiner les dossiers et les documents justificatifs.
- Émettre un avis favorable ou défavorable, ou demander des corrections.
- Suivre les doctorants encadrés.
- Examiner les rapports d'activités et donner un avis sur les demandes de réinscription.

### 3. Directeur de structure — `DIRECTEUR_STRUCTURE`
- Consulter les sujets proposés et effectuer leur validation selon le circuit prévu.
- Examiner les candidatures rattachées à sa structure.
- Enregistrer les décisions relevant de la structure.
- Examiner les demandes de réinscription et les avis associés.
- Suivre les délais, les dossiers concernés et la liste d'attente.
- Traiter les promotions depuis la liste d'attente lorsque les conditions le permettent.

### 4. Administrateur — `ADMINISTRATEUR`
- Consulter le tableau de bord général.
- Créer et gérer les comptes professionnels.
- Configurer les campagnes doctorales, leurs dates et leurs limites.
- Gérer les établissements et les laboratoires.
- Consulter les journaux d'audit.
- Contrôler les documents et les traitements OCR.

## Diagrammes d'activité

Les quatre diagrammes d'activité Mermaid sont regroupés dans le document suivant :

**[Consulter les diagrammes d'activité des quatre profils](docs/diagrammes-activite.md)**

Les diagrammes couvrent les profils Candidat, Directeur de thèse, Directeur de structure et Administrateur. GitHub affiche directement les diagrammes Mermaid dans le fichier.

## Technologies

- **Interface :** React 19, TypeScript et Vite.
- **Style :** Tailwind CSS.
- **Serveur :** Node.js et Express.
- **Documents :** PDF.js et Tesseract.js pour la consultation et l'OCR.
- **Icônes et animations :** Lucide React et Motion.
- **Persistance applicative :** services de stockage définis dans `src/services/`.

## Prérequis

- Node.js et npm (ou Bun).
- Un navigateur web récent.

## Installation

1. Cloner le dépôt :

   ```bash
   git clone https://github.com/mohammedrabouh/GCD-DOCTORAT.git
   cd GCD-DOCTORAT
   ```

2. Installer les dépendances :

   ```bash
   npm install
   ```

3. Créer le fichier d'environnement local à partir du modèle :

   ```bash
   cp .env.example .env
   ```

4. Lancer l'application en mode développement :

   ```bash
   npm run dev
   ```

Le serveur utilise le port configuré dans `server.ts` (la variable `PORT` peut être définie dans l'environnement).

## Scripts disponibles

| Commande | Description |
| --- | --- |
| `npm run dev` | Lance le serveur et l'application en développement. |
| `npm run build` | Construit les fichiers frontend pour la production. |
| `npm run start` | Démarre le serveur en mode production. |
| `npm run preview` | Prévisualise le build Vite. |
| `npm run lint` | Vérifie les types TypeScript avec `tsc --noEmit`. |
| `npm run clean` | Supprime les artefacts de build indiqués dans le script. |

## Organisation du code

```text
.
├── server.ts
├── src/
│   ├── components/       # Composants réutilisables
│   ├── constants/        # Constantes et fonctions partagées
│   ├── context/          # Authentification et contexte utilisateur
│   ├── data/             # Données de référence
│   ├── layouts/          # Interfaces publique et tableau de bord
│   ├── pages/
│   │   ├── candidate/    # Espace Candidat
│   │   ├── supervisor/   # Espace Directeur de thèse
│   │   ├── structure/    # Espace Directeur de structure
│   │   └── admin/        # Espace Administrateur
│   ├── services/         # Stockage, base de données et OCR
│   └── types/            # Types TypeScript
├── docs/
│   └── diagrammes-activite.md
├── index.html
├── package.json
└── vite.config.ts
```

## Authentification et contrôle d'accès

L'application détermine l'espace accessible à partir du rôle associé au compte connecté. Les comptes qui ne sont pas actifs ne peuvent pas accéder aux espaces authentifiés. Les contrôles de rôle sont centralisés dans le contexte d'authentification et le routeur principal.

Ne publiez jamais de mots de passe, clés API, jetons ou données personnelles dans le dépôt. Conservez les paramètres sensibles dans des variables d'environnement locales ou dans le gestionnaire de secrets du service de déploiement.

## Documentation

- [Diagrammes d'activité — quatre profils](docs/diagrammes-activite.md)
